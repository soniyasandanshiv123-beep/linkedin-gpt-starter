# LinkedIn GPT Starter Repo — Node.js (Express)

A ready-to-run starter repository that: generates LinkedIn posts using a custom GPT, creates an image (Canva or image API), uploads the image to LinkedIn, and publishes the post. All code is included below as individual files — copy them into a project folder, install dependencies, set environment variables, and run.

---

## Repo file tree

```
linkedin-gpt-starter/
├─ package.json
├─ .env.example
├─ README.md
├─ server.js
├─ src/
│  ├─ controllers/
│  │  ├─ generateController.js
│  ├─ services/
│  │  ├─ linkedinService.js
│  │  ├─ gptService.js
│  │  ├─ canvaService.js
│  ├─ utils/
│  │  ├─ fileUtils.js
│  ├─ routes.js
├─ scripts/
│  ├─ cronPublish.js
```

---

## 1) package.json

```json
{
  "name": "linkedin-gpt-starter",
  "version": "1.0.0",
  "main": "server.js",
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js",
    "cron": "node scripts/cronPublish.js"
  },
  "dependencies": {
    "axios": "^1.5.0",
    "body-parser": "^1.20.2",
    "dotenv": "^16.3.1",
    "express": "^4.18.2",
    "form-data": "^4.0.0",
    "node-fetch": "^3.4.2",
    "multer": "^1.4.5-lts.1"
  },
  "devDependencies": {
    "nodemon": "^2.0.22"
  }
}
```

---

## 2) .env.example

```
PORT=3000
# OpenAI / Custom GPT
OPENAI_API_KEY=
OPENAI_MODEL=gpt-5-thinking-mini

# LinkedIn
LINKEDIN_CLIENT_ID=
LINKEDIN_CLIENT_SECRET=
LINKEDIN_REDIRECT_URI=http://localhost:3000/auth/linkedin/callback
LINKEDIN_MEMBER_URN=urn:li:person:YOUR_MEMBER_ID_OR_URN
LINKEDIN_ACCESS_TOKEN=
LINKEDIN_REFRESH_TOKEN=

# Canva (optional)
CANVA_API_KEY=
CANVA_TEMPLATE_ID=

# Temporary image storage
IMAGE_TEMP_DIR=./tmp
```

---

## 3) server.js

```js
require('dotenv').config();
const express = require('express');
const bodyParser = require('body-parser');
const routes = require('./src/routes');
const fs = require('fs');
const path = require('path');

const app = express();
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));

// create tmp dir if missing
const tmpDir = process.env.IMAGE_TEMP_DIR || './tmp';
if (!fs.existsSync(tmpDir)) fs.mkdirSync(tmpDir, { recursive: true });

app.use('/', routes);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => console.log(`Server listening on port ${PORT}`));
```

---

## 4) src/routes.js

```js
const express = require('express');
const router = express.Router();
const generateController = require('./controllers/generateController');

// Basic route: generate + publish immediately
router.post('/generate-and-post', generateController.generateAndPost);

// OAuth callback for LinkedIn (optional if you will use manual tokens)
router.get('/auth/linkedin/callback', generateController.linkedinCallback);

module.exports = router;
```

---

## 5) src/controllers/generateController.js

```js
const gptService = require('../services/gptService');
const linkedinService = require('../services/linkedinService');
const canvaService = require('../services/canvaService');
const fs = require('fs');
const path = require('path');

async function generateAndPost(req, res) {
  try {
    const { topic = 'gut microbiome & weight loss', audience = 'clinical nutritionists' } = req.body;

    // 1) Generate post JSON from GPT
    const postJson = await gptService.generateLinkedInPost({ topic, audience });

    // 2) Generate image: prefer Canva (if configured) else use GPT image instructions or placeholder
    let imagePath;
    if (process.env.CANVA_API_KEY && process.env.CANVA_TEMPLATE_ID) {
      // create a design and download PNG
      imagePath = await canvaService.createDesignAndDownload(postJson.image_concept, postJson.headline);
    } else {
      // fallback: create a simple placeholder image file (text) or call an image API
      const placeholder = Buffer.from('Placeholder');
      const tmpFile = path.join(process.env.IMAGE_TEMP_DIR || './tmp', `placeholder-${Date.now()}.png`);
      fs.writeFileSync(tmpFile, placeholder);
      imagePath = tmpFile;
    }

    // 3) Upload image to LinkedIn and publish post
    const asset = await linkedinService.registerUploadAndUploadImage(imagePath);
    const result = await linkedinService.createUGCPost({ postJson, asset });

    // cleanup temporary file
    try { fs.unlinkSync(imagePath); } catch(e){}

    return res.json({ ok: true, result });
  } catch (err) {
    console.error(err);
    return res.status(500).json({ ok: false, error: err.message });
  }
}

async function linkedinCallback(req, res) {
  // Implement token exchange here if using OAuth flow
  res.send('LinkedIn OAuth callback received. Implement token exchange.');
}

module.exports = { generateAndPost, linkedinCallback };
```

---

## 6) src/services/gptService.js

```js
const fetch = require('node-fetch');

const SYSTEM_PROMPT = `You are Sonia's LinkedIn Content Assistant. Produce JSON only with fields: headline (max 80 chars), caption_short, caption_long, 3_variations (array), hashtags (array), image_concept, CTA. Tone: expert, warm, concise.`;

async function generateLinkedInPost({ topic, audience }) {
  const userPrompt = `Create a LinkedIn post for topic="${topic}", audience="${audience}". Output only JSON.`;

  const resp = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`
    },
    body: JSON.stringify({
      model: process.env.OPENAI_MODEL || 'gpt-5-thinking-mini',
      messages: [
        { role: 'system', content: SYSTEM_PROMPT },
        { role: 'user', content: userPrompt }
      ],
      max_tokens: 600
    })
  });

  const json = await resp.json();
  const text = json.choices?.[0]?.message?.content;
  try {
    return JSON.parse(text);
  } catch (e) {
    // last resort: try to extract JSON from text
    const match = text.match(/\{[\s\S]*\}/);
    if (match) return JSON.parse(match[0]);
    throw new Error('Failed to parse GPT output as JSON');
  }
}

module.exports = { generateLinkedInPost };
```

---

## 7) src/services/linkedinService.js

```js
const fetch = require('node-fetch');
const fs = require('fs');
const path = require('path');

async function registerUploadAndUploadImage(filePath) {
  const accessToken = process.env.LINKEDIN_ACCESS_TOKEN;
  if (!accessToken) throw new Error('LINKEDIN_ACCESS_TOKEN not set');

  const registerBody = {
    registerUploadRequest: {
      owner: process.env.LINKEDIN_MEMBER_URN, // urn:li:person:XXXX
      recipes: ['urn:li:digitalmediaRecipe:feedshare-image'],
      serviceRelationships: [ { identifier: 'urn:li:userGeneratedContent', relationshipType: 'OWNER' } ]
    }
  };

  const regResp = await fetch('https://api.linkedin.com/v2/assets?action=registerUpload', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify(registerBody)
  });
  const regJson = await regResp.json();
  const uploadUrl = regJson.value.uploadMechanism['com.linkedin.digitalmedia.uploading.MediaUploadHttpRequest'].uploadUrl;
  const asset = regJson.value.asset;

  // upload binary
  const imageBuffer = fs.readFileSync(filePath);
  const putResp = await fetch(uploadUrl, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/octet-stream' },
    body: imageBuffer
  });
  if (!putResp.ok) {
    const txt = await putResp.text();
    throw new Error('Failed to PUT image: ' + txt);
  }

  return asset; // this is the asset URN to include in the post media
}

async function createUGCPost({ postJson, asset }) {
  const accessToken = process.env.LINKEDIN_ACCESS_TOKEN;

  const payload = {
    author: process.env.LINKEDIN_MEMBER_URN,
    lifecycleState: 'PUBLISHED',
    specificContent: {
      'com.linkedin.ugc.ShareContent': {
        shareCommentary: { text: `${postJson.headline}\n\n${postJson.caption_long}\n\n${(postJson.hashtags||[]).join(' ')}` },
        shareMediaCategory: 'IMAGE',
        media: [
          {
            status: 'READY',
            description: { text: postJson.caption_short || '' },
            media: asset,
            title: { text: postJson.headline }
          }
        ]
      }
    },
    visibility: { 'com.linkedin.ugc.MemberNetworkVisibility': 'PUBLIC' }
  };

  const resp = await fetch('https://api.linkedin.com/v2/ugcPosts', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${accessToken}`,
      'Content-Type': 'application/json',
      'X-Restli-Protocol-Version': '2.0.0'
    },
    body: JSON.stringify(payload)
  });

  const json = await resp.json();
  if (!resp.ok) throw new Error('LinkedIn create post failed: ' + JSON.stringify(json));
  return json;
}

module.exports = { registerUploadAndUploadImage, createUGCPost };
```

---

## 8) src/services/canvaService.js (replaced with Image Generation API)

```js
// Generates an image using OpenAI's image generation API (DALL·E or other models)
// Saves PNG locally and returns the file path.

const fs = require('fs');
const path = require('path');
const fetch = require('node-fetch');

async function createDesignAndDownload(imageConcept, headline) {
  const prompt = `${headline}: ${imageConcept}. Clean, minimal, professional, LinkedIn style.`;

  const resp = await fetch('https://api.openai.com/v1/images/generations', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${process.env.OPENAI_API_KEY}`
    },
    body: JSON.stringify({
      model: 'gpt-image-1',
      prompt,
      size: '1024x1024'
    })
  });

  const json = await resp.json();
  const b64 = json.data?.[0]?.b64_json;
  if (!b64) throw new Error('Image generation failed');

  const buffer = Buffer.from(b64, 'base64');
  const filePath = path.join(process.env.IMAGE_TEMP_DIR || './tmp', `gen-${Date.now()}.png`);
  fs.writeFileSync(filePath, buffer);

  return filePath;
}

module.exports = { createDesignAndDownload };
```js
// Minimal stub to show where to call Canva Connect API
// Implement according to Canva Connect docs. This function should
// create a design from a template, populate text fields, export as PNG, and return local file path.

const fs = require('fs');
const path = require('path');

async function createDesignAndDownload(imageConcept, headline) {
  // This is a placeholder. Replace with real Canva Connect calls.
  const tmpFile = path.join(process.env.IMAGE_TEMP_DIR || './tmp', `canva-${Date.now()}.png`);
  fs.writeFileSync(tmpFile, Buffer.from('CANVA_PLACEHOLDER'));
  return tmpFile;
}

module.exports = { createDesignAndDownload };
```

---

## 9) src/utils/fileUtils.js

```js
const fs = require('fs');
const path = require('path');

function saveBufferToFile(buffer, filename) {
  const dest = path.join(process.env.IMAGE_TEMP_DIR || './tmp', filename);
  fs.writeFileSync(dest, buffer);
  return dest;
}

module.exports = { saveBufferToFile };
```

---

## 10) scripts/cronPublish.js (example scheduler)

```js
// Simple example that hits /generate-and-post endpoint on schedule (cron or manual run)
const fetch = require('node-fetch');

async function run() {
  try {
    const resp = await fetch('http://localhost:3000/generate-and-post', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ topic: 'gut microbiome & weight loss', audience: 'clinical nutritionists' })
    });
    const json = await resp.json();
    console.log('cron result', json);
  } catch (e) {
    console.error(e);
  }
}

run();
```

---

## README (summary & setup)

```md
# LinkedIn GPT Starter

## What this does
- Generates LinkedIn post content using an OpenAI GPT model.
- Produces an image (Canva optional) or fallback placeholder.
- Uploads the image to LinkedIn and publishes a UGC post.

## Quick start
1. Copy files into a folder.
2. Run `npm install`.
3. Create a LinkedIn app and obtain access token (or set client id/secret if doing OAuth flow). Set `LINKEDIN_ACCESS_TOKEN` and `LINKEDIN_MEMBER_URN` in your .env.
4. Set `OPENAI_API_KEY` and optionally `CANVA_API_KEY` + `CANVA_TEMPLATE_ID`.
5. Start server: `npm run dev`.
6. POST to `http://localhost:3000/generate-and-post` with JSON: `{ "topic": "...", "audience": "..." }`.

## Notes
- This is a starter example: add robust error handling, token refresh, input validation, rate limiting, and proper Canva integration.
- For production, secure secrets using a vault or environment manager and deploy behind HTTPS.
```

---

## Final notes
- The repo intentionally keeps the Canva integration as a stub — if you want, I can implement a fully working Canva Connect example (requires your Canva developer credentials) or integrate an image-generation API (DALL·E / Stable Diffusion) and include the call.

- I can also prepare a zipped GitHub-ready repository, or push this to a GitHub repo for you if you provide a name.


*End of starter repo content.*


---

## 11) src/ui/dashboard.html (New Dashboard UI)

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <title>LinkedIn GPT Dashboard</title>
  <style>
    body { font-family: Arial, sans-serif; max-width: 700px; margin: 40px auto; }
    h1 { margin-bottom: 20px; }
    label { font-weight: bold; margin-top: 15px; display: block; }
    textarea, input { width: 100%; padding: 10px; margin-top: 5px; }
    button { padding: 12px 20px; margin-top: 20px; cursor: pointer; font-size: 16px; }
    #result { margin-top: 30px; white-space: pre-wrap; background: #f5f5f5; padding: 15px; }
  </style>
</head>
<body>
  <h1>LinkedIn GPT Posting Dashboard</h1>

  <label>Topic</label>
  <input id="topic" placeholder="e.g., Gut Health & Weight Loss" />

  <label>Audience</label>
  <input id="audience" placeholder="e.g., Clinical Nutritionists" />

  <button onclick="runPost()">Generate & Publish</button>

  <div id="result"></div>

  <script>
    async function runPost() {
      const topic = document.getElementById('topic').value;
      const audience = document.getElementById('audience').value;

      const res = await fetch('/generate-and-post', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ topic, audience })
      });

      const json = await res.json();
      document.getElementById('result').textContent = JSON.stringify(json, null, 2);
    }
  </script>
</body>
</html>
```

---

## 12) Serve dashboard from Express (Update server.js)

Add this line before `app.listen(...)`:

```js
app.use('/dashboard', express.static(path.join(__dirname, 'src/ui')));
```

---

## Dashboard Usage Instructions
- Start server: `npm run dev`
- Open browser: **http://localhost:3000/dashboard/dashboard.html**
- Enter topic + audience
- Click **Generate & Publish**

Your LinkedIn post will:  
✔ Generate GPT content  
✔ Auto‑generate image  
✔ Upload to LinkedIn  
✔ Publish instantly

---

### Want me to add login protection (password) or a nicer React UI next?

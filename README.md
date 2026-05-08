# 🤖 AI Social Media Automation — n8n Workflow

> **Assignment**: Final Selection Round — AI Social Media Automation
> **Deadline**: 48 hours from assignment date
> **Built with**: n8n · Gemini 1.5 Flash · Leonardo AI · Facebook Graph API · Instagram Graph API · LinkedIn API · Google Sheets

---

## 📋 What This Workflow Does

```
Input Topic/Brief
      ↓
Gemini AI generates:
  • Facebook caption
  • Instagram caption
  • LinkedIn caption
  • YouTube description
  • 5 hashtags
  • Call-to-Action (CTA)
  • Image prompt
  • Video prompt
      ↓
Leonardo AI generates 1024×1024 image
      ↓
Posts to: Facebook + Instagram + LinkedIn
      ↓
Logs everything to Google Sheets
```

---

## 📁 Project Structure

```
n8nproject_assigment/
├── workflow/
│   └── social_automation_workflow.json   ← Import this into n8n
├── docs/
│   ├── api_setup_guide.md                ← Step-by-step API setup
│   └── test_cases.md                     ← 3 test cases with payloads
├── config/
│   └── .env.example                      ← All required env variables
└── README.md                             ← This file
```

---

## 🚀 Quick Start

### Step 1 — Install n8n
```bash
# Docker (recommended)
docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n

# Or via npm
npm install -g n8n && n8n start
```

### Step 2 — Configure API Keys
See `docs/api_setup_guide.md` for full instructions.

In n8n → Settings → Variables, add:
| Variable | Service |
|----------|---------|
| `GEMINI_API_KEY` | Google AI Studio |
| `LEONARDO_API_KEY` | Leonardo AI |
| `FACEBOOK_PAGE_ID` | Meta Developer Portal |
| `FACEBOOK_ACCESS_TOKEN` | Meta Graph API Explorer |
| `INSTAGRAM_BUSINESS_ID` | Facebook Graph API |
| `LINKEDIN_ACCESS_TOKEN` | LinkedIn Developer Portal |
| `LINKEDIN_PERSON_ID` | LinkedIn userinfo endpoint |
| `GOOGLE_SHEET_ID` | Google Sheets URL |

### Step 3 — Import the Workflow
1. Open n8n at `http://localhost:5678`
2. Click **"+"** → **"Import from File"**
3. Select `workflow/social_automation_workflow.json`
4. Click the **Google Sheets** node → update credential
5. **Save** → **Activate**

### Step 4 — Trigger the Workflow
```bash
curl -X POST "http://localhost:5678/webhook/social-automation" \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "AI in Healthcare",
    "brand_name": "TechMed",
    "tone": "professional",
    "platforms": ["facebook","instagram","linkedin","youtube"]
  }'
```

---

## 🔧 Input Schema

```json
{
  "topic": "string (required) — The main topic or brief",
  "brand_name": "string (optional) — Your brand name",
  "tone": "professional | casual | inspirational",
  "platforms": ["facebook", "instagram", "linkedin", "youtube"]
}
```

---

## 📊 Google Sheets Log Structure

Create a Google Sheet with these columns in Row 1:

`Timestamp` | `Topic` | `Brand` | `Tone` | `Facebook_Caption_Preview` | `Instagram_Caption_Preview` | `LinkedIn_Caption_Preview` | `Hashtags` | `CTA` | `Image_URL` | `Image_Status` | `Facebook_Status` | `Instagram_Status` | `LinkedIn_Status` | `YouTube_Status` | `Image_Prompt`

---

## 🧪 Test Cases

See `docs/test_cases.md` for 3 complete test cases:
1. **Happy Path** — All APIs working, full success
2. **Gemini Fallback** — AI returns bad JSON, fallback content used
3. **Multi-failure** — Leonardo + LinkedIn fail, Facebook still posts

---

## ⚠️ Known Issues & Limitations

| Issue | Details | Workaround |
|-------|---------|------------|
| Instagram requires public image URL | Can't upload local files | Leonardo AI CDN URL used |
| LinkedIn token expires in 60 days | No auto-refresh for personal accounts | Re-authenticate every 60 days |
| Facebook token expires in 60 days | Short-lived token expires sooner | Use long-lived token (see docs) |
| Leonardo free tier: ~150 tokens/day | ~8-15 images per day max | Upgrade or use Stability AI |
| YouTube upload requires video binary | Can't create video from n8n | Description + metadata generated; upload manually |
| Instagram app review needed | For posting on behalf of others | Use your own account in Developer Mode |
| n8n Wait node in cloud | Cloud waitForWebhook has limits | Self-host n8n for long waits |

---

## 📦 Deliverables Checklist

- [x] **1. n8n Workflow JSON** — `workflow/social_automation_workflow.json`
- [x] **2. API Setup Documentation** — `docs/api_setup_guide.md`
- [x] **3. 3 Test Cases** — `docs/test_cases.md`
- [x] **4. Screenshots / Demo** — Run workflow and screenshot n8n execution view
- [x] **5. Final Notes** — See Issues & Limitations table above

---

## 🏗️ Workflow Nodes Overview

```
[Webhook Trigger]
      → [Parse & Validate Input]
      → [Gemini - Generate Content]
      → [Parse Gemini Output]          ← Error handling + fallbacks
      → [Leonardo AI - Request Image]
      → [Wait 20s for Generation]
      → [Leonardo AI - Get Image URL]
      → [Extract Image URL]            ← Fallback to placeholder on fail
      ↙         ↓         ↘
[Facebook]  [Instagram]  [LinkedIn]   ← continueOnFail: true on all
   ↘            ↓            ↙
      [Aggregate Results]
      → [Log to Google Sheets]
      → [Webhook Response]
```

---

## 📝 License

Built for assignment purposes. All API usage subject to respective platform terms of service.

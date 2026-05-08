# API Setup Documentation
## n8n AI Social Media Automation Workflow

---

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [n8n Setup](#n8n-setup)
3. [Gemini API](#gemini-api)
4. [Leonardo AI API](#leonardo-ai-api)
5. [Facebook Graph API](#facebook-graph-api)
6. [Instagram Graph API](#instagram-graph-api)
7. [LinkedIn API](#linkedin-api)
8. [Google Sheets API](#google-sheets-api)
9. [n8n Environment Variables](#n8n-environment-variables)
10. [Importing the Workflow](#importing-the-workflow)

---

## Prerequisites

- n8n installed (cloud or self-hosted)
- Node.js 18+ (for self-hosted)
- Google Account
- Meta (Facebook) Business Account
- LinkedIn Account
- Leonardo AI Account

---

## n8n Setup

### Option A — n8n Cloud (Recommended for beginners)
1. Go to [app.n8n.cloud](https://app.n8n.cloud) → Sign up free
2. Create a new workflow instance

### Option B — Self-Hosted (Docker)
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```
Access at: `http://localhost:5678`

---

## Gemini API

### Step 1 — Get API Key
1. Go to [aistudio.google.com](https://aistudio.google.com)
2. Click **"Get API Key"** → **"Create API key in new project"**
3. Copy the key — starts with `AIza...`

### Step 2 — Test the Key
```bash
curl -X POST \
  "https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"Hello!"}]}]}'
```

### Pricing
- **Free tier**: 15 requests/minute, 1 million tokens/day
- No credit card required for free tier

---

## Leonardo AI API

### Step 1 — Create Account
1. Go to [app.leonardo.ai](https://app.leonardo.ai)
2. Sign up → Verify email

### Step 2 — Get API Key
1. Click your profile icon (top right) → **"API Keys"**
2. Click **"Create New API Key"**
3. Name it `n8n-automation` → Copy the key

### Step 3 — Find Model ID
- Default model used: `b24e16ff-06e3-43eb-8d33-4416c2d75876` (Leonardo Diffusion XL)
- To list available models:
```bash
curl -X GET "https://cloud.leonardo.ai/api/rest/v1/platformModels" \
  -H "Authorization: Bearer YOUR_KEY"
```

### Free Tier Limits
- 150 tokens/day (each image ≈ 10-20 tokens)
- Approximately 8-15 images per day

---

## Facebook Graph API

### Step 1 — Create Facebook Page
1. Go to [facebook.com/pages/create](https://facebook.com/pages/create)
2. Choose a page type → Complete setup

### Step 2 — Create Meta Developer App
1. Go to [developers.facebook.com](https://developers.facebook.com)
2. **My Apps** → **Create App** → Choose **"Business"**
3. Fill in app name and contact email → **Create App**

### Step 3 — Add Products
In your app dashboard:
1. Click **"Add Product"**
2. Add: **Facebook Login** + **Instagram Graph API**

### Step 4 — Generate Page Access Token
1. Go to **Tools** → **Graph API Explorer**
2. Select your app → Select your page
3. Required permissions:
   - `pages_manage_posts`
   - `pages_read_engagement`
   - `instagram_basic`
   - `instagram_content_publish`
4. Click **"Generate Access Token"** → Approve permissions
5. Copy the short-lived token

### Step 5 — Convert to Long-Lived Token (60 days)
```bash
curl -X GET \
  "https://graph.facebook.com/v19.0/oauth/access_token?grant_type=fb_exchange_token&client_id=YOUR_APP_ID&client_secret=YOUR_APP_SECRET&fb_exchange_token=SHORT_LIVED_TOKEN"
```

### Step 6 — Get Page ID
```bash
curl "https://graph.facebook.com/v19.0/me/accounts?access_token=YOUR_TOKEN"
```
Response includes `id` (Page ID) and a page-specific access token — **use the page token, not the user token**.

---

## Instagram Graph API

### Step 1 — Convert to Professional Account
1. Instagram App → **Settings** → **Account**
2. **Switch to Professional Account** → **Business**

### Step 2 — Link to Facebook Page
1. Instagram Settings → **Linked Accounts** → Facebook
2. Connect your Facebook Page

### Step 3 — Get Instagram Business Account ID
```bash
# First get your page ID from Facebook step above, then:
curl "https://graph.facebook.com/v19.0/YOUR_PAGE_ID?fields=instagram_business_account&access_token=YOUR_PAGE_TOKEN"
```
Save the `instagram_business_account.id` — this is your `INSTAGRAM_BUSINESS_ID`.

### Posting Limitations
| Limit | Value |
|-------|-------|
| Posts per 24 hours | 25 |
| Image format | JPEG only |
| Min resolution | 320 x 320px |
| Max resolution | 1440 x 1440px |
| Image must be | Publicly accessible URL |

---

## LinkedIn API

### Step 1 — Create LinkedIn App
1. Go to [linkedin.com/developers](https://linkedin.com/developers)
2. Click **"Create App"**
3. Fill in: App name, LinkedIn Page, Privacy Policy URL, Logo
4. Submit → Verify with your LinkedIn Page admin

### Step 2 — Request OAuth Products
In your app settings → **Products** tab:
- Request **"Share on LinkedIn"**
- Request **"Sign In with LinkedIn using OpenID Connect"**

### Step 3 — Get Access Token (OAuth 2.0)
#### 3a — Authorization URL
Open in browser:
```
https://www.linkedin.com/oauth/v2/authorization?response_type=code&client_id=YOUR_CLIENT_ID&redirect_uri=https://localhost&scope=openid%20profile%20w_member_social
```

#### 3b — Exchange Code for Token
```bash
curl -X POST "https://www.linkedin.com/oauth/v2/accessToken" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code&code=AUTH_CODE&redirect_uri=https://localhost&client_id=YOUR_CLIENT_ID&client_secret=YOUR_SECRET"
```

#### 3c — Get Person ID (URN)
```bash
curl -X GET "https://api.linkedin.com/v2/userinfo" \
  -H "Authorization: Bearer YOUR_TOKEN"
```
The `sub` field is your Person ID → use as `urn:li:person:PERSON_ID`

### Token Expiry
- LinkedIn tokens expire in **60 days**
- No refresh token for personal accounts (must re-auth)

---

## Google Sheets API

### Step 1 — Create Google Sheet
1. Go to [sheets.google.com](https://sheets.google.com) → **New Sheet**
2. Name it: `Social Media Automation Log`
3. Add these headers in Row 1:

| Column | Header |
|--------|--------|
| A | Timestamp |
| B | Topic |
| C | Brand |
| D | Tone |
| E | Facebook_Caption_Preview |
| F | Instagram_Caption_Preview |
| G | LinkedIn_Caption_Preview |
| H | Hashtags |
| I | CTA |
| J | Image_URL |
| K | Image_Status |
| L | Facebook_Status |
| M | Instagram_Status |
| N | LinkedIn_Status |
| O | YouTube_Status |
| P | Image_Prompt |

4. Copy the Sheet ID from the URL:
   `https://docs.google.com/spreadsheets/d/`**`THIS_IS_YOUR_SHEET_ID`**`/edit`

### Step 2 — Set Up n8n Google Sheets Credential
1. In n8n → **Credentials** → **New** → **Google Sheets OAuth2 API**
2. Follow the OAuth flow → Grant access
3. Or use **Service Account** for server environments:
   - Google Cloud Console → IAM → Service Accounts → Create
   - Download JSON key → Share your Google Sheet with the service account email

---

## n8n Environment Variables

In n8n, go to **Settings** → **Variables** and add:

| Variable Name | Value | Where to Find |
|--------------|-------|---------------|
| `GEMINI_API_KEY` | `AIza...` | Google AI Studio |
| `LEONARDO_API_KEY` | `leo...` | Leonardo AI → API Keys |
| `FACEBOOK_PAGE_ID` | `123456789` | Graph API Explorer |
| `FACEBOOK_ACCESS_TOKEN` | `EAAx...` | Graph API Explorer (Long-Lived) |
| `INSTAGRAM_BUSINESS_ID` | `987654321` | Facebook Graph API response |
| `LINKEDIN_ACCESS_TOKEN` | `AQX...` | LinkedIn OAuth response |
| `LINKEDIN_PERSON_ID` | `abCDeFg` | LinkedIn userinfo endpoint |
| `GOOGLE_SHEET_ID` | `1BxiM...` | Google Sheets URL |

### Setting Variables in n8n
1. Left sidebar → **Settings** (gear icon)
2. Click **"Variables"** (n8n v1.0+)
3. Add each key-value pair → Save

---

## Importing the Workflow

1. Open n8n dashboard
2. Click **"+"** → **"Import from File"**
3. Select `workflow/social_automation_workflow.json`
4. The workflow will appear with all nodes
5. Update the **Google Sheets** node credential to your credential
6. Click **"Save"** → **"Activate"**

### Webhook URL
After activation, the webhook URL will be:
- **n8n Cloud**: `https://your-instance.app.n8n.cloud/webhook/social-automation`
- **Self-hosted**: `http://localhost:5678/webhook/social-automation`

### Test the Webhook
```bash
curl -X POST "YOUR_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "AI in Healthcare",
    "brand_name": "TechMed",
    "tone": "professional",
    "platforms": ["facebook","instagram","linkedin","youtube"]
  }'
```

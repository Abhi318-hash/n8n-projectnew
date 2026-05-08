# Test Cases — AI Social Media Automation Workflow

---

## Test Case 1 — Happy Path (All APIs Working)

### Objective
Verify the full end-to-end flow works when all APIs respond correctly.

### Input Payload
```json
{
  "topic": "Sustainable Energy Revolution",
  "brand_name": "EcoTech Solutions",
  "tone": "inspirational",
  "platforms": ["facebook", "instagram", "linkedin", "youtube"]
}
```

### Trigger
```bash
curl -X POST "http://localhost:5678/webhook/social-automation" \
  -H "Content-Type: application/json" \
  -d '{
    "topic": "Sustainable Energy Revolution",
    "brand_name": "EcoTech Solutions",
    "tone": "inspirational",
    "platforms": ["facebook","instagram","linkedin","youtube"]
  }'
```

### Expected Behavior — Step by Step

| Step | Node | Expected Result |
|------|------|-----------------|
| 1 | Webhook Trigger | Receives POST, passes body downstream |
| 2 | Parse & Validate Input | Sets topic, brand, tone, timestamp |
| 3 | Gemini - Generate Content | Returns 200 with JSON content bundle |
| 4 | Parse Gemini Output | Extracts all 7 content fields, builds platform posts |
| 5 | Leonardo AI - Request Image | Returns `sdGenerationJob.generationId` |
| 6 | Wait 20s | Pauses execution |
| 7 | Leonardo AI - Get Image URL | Returns `generated_images[0].url` |
| 8 | Extract Image URL | Sets `image_url` and status = "success" |
| 9 | Post to Facebook | Returns `post_id` |
| 10 | Instagram - Create Container | Returns `id` (container ID) |
| 11 | Instagram - Publish Post | Returns `id` (post ID) |
| 12 | Post to LinkedIn | Returns `id` (post URN) |
| 13 | Aggregate Results | All 4 platforms show SUCCESS |
| 14 | Log to Google Sheets | New row appended |
| 15 | Webhook Response | 200 JSON with results |

### Expected Response
```json
{
  "success": true,
  "message": "Social media automation completed",
  "topic": "Sustainable Energy Revolution",
  "image_url": "https://cdn.leonardo.ai/users/.../image.jpg",
  "results": {
    "facebook": "SUCCESS (id:123456_789012)",
    "instagram": "SUCCESS (id:17890123456789)",
    "linkedin": "SUCCESS (id:urn:li:share:1234567890)",
    "youtube": "INFO: Description generated only (upload requires video file)"
  },
  "timestamp": "2026-05-07T08:00:00.000Z"
}
```

### Expected Google Sheets Row
| Timestamp | Topic | Brand | Tone | Image_Status | Facebook_Status | Instagram_Status | LinkedIn_Status |
|-----------|-------|-------|------|--------------|-----------------|------------------|-----------------|
| 2026-05-07T08:00:00Z | Sustainable Energy Revolution | EcoTech Solutions | inspirational | success | SUCCESS (id:...) | SUCCESS (id:...) | SUCCESS (id:...) |

### Pass Criteria
- ✅ Webhook returns 200
- ✅ All 4 captions are non-empty and platform-specific
- ✅ Image URL points to Leonardo CDN (not placeholder)
- ✅ Facebook and LinkedIn show SUCCESS in results
- ✅ Google Sheets row is appended
- ✅ Instagram shows SUCCESS (2-step publish completed)

---

## Test Case 2 — Gemini Fallback (Invalid JSON Response)

### Objective
Verify the workflow handles Gemini returning malformed/non-JSON text gracefully using fallback defaults.

### Input Payload
```json
{
  "topic": "Morning Coffee Culture",
  "brand_name": "BrewCo",
  "tone": "casual",
  "platforms": ["facebook", "linkedin"]
}
```

### Simulated Failure
In the **"Gemini - Generate Content"** node, temporarily replace the API key with `INVALID_KEY_TEST` to simulate a bad response. The **"Parse Gemini Output"** node has a try/catch that activates fallback content.

### Expected Behavior

| Step | Node | Expected Result |
|------|------|-----------------|
| 3 | Gemini - Generate Content | Returns 400 error OR non-JSON text |
| 4 | Parse Gemini Output | Catches error → uses fallback defaults |
| 5+ | Continues normally | Flow proceeds with fallback captions |

### Expected Fallback Content (Auto-generated)
```json
{
  "facebook_caption": "Exciting update about Morning Coffee Culture! Stay tuned for more.",
  "instagram_caption": "✨ Morning Coffee Culture - the future is now!",
  "linkedin_caption": "Sharing insights on Morning Coffee Culture. This is transforming how we work and live.",
  "hashtags": ["#innovation", "#technology", "#digital", "#future", "#trending"],
  "cta": "Follow us for more updates!",
  "image_prompt": "Professional photography of Morning Coffee Culture, modern aesthetic, vibrant colors, high contrast"
}
```

### Expected Response
```json
{
  "success": true,
  "message": "Social media automation completed",
  "topic": "Morning Coffee Culture",
  "image_url": "https://placehold.co/1024x1024/6366f1/white?text=AI+Generated",
  "results": {
    "facebook": "SUCCESS (id:...)",
    "instagram": "FAILED: ...",
    "linkedin": "SUCCESS (id:...)",
    "youtube": "INFO: Description generated only..."
  }
}
```

### Pass Criteria
- ✅ Workflow does NOT crash or stop
- ✅ Fallback captions are used (not empty)
- ✅ Posting still attempted on available platforms
- ✅ Google Sheets row appended with `image_status = fallback`
- ✅ Error details logged (not thrown to user as 500)

---

## Test Case 3 — Leonardo AI Failure + Platform Error Handling

### Objective
Verify the workflow handles Leonardo AI failure (402 Payment Required / quota exceeded) and a LinkedIn API error simultaneously, while still completing Facebook posting and logging.

### Input Payload
```json
{
  "topic": "Future of Remote Work",
  "brand_name": "WorkShift Pro",
  "tone": "professional",
  "platforms": ["facebook", "instagram", "linkedin", "youtube"]
}
```

### Simulated Failures
1. **Leonardo AI** — Temporarily replace API key with expired key → `401 Unauthorized`
2. **LinkedIn** — Use an expired/invalid `LINKEDIN_ACCESS_TOKEN` → `401 Unauthorized`

### Expected Behavior

| Step | Node | Expected Result |
|------|------|-----------------|
| 5 | Leonardo AI - Request Image | Returns 401/402 error |
| 7 | Leonardo AI - Get Image URL | Returns empty or error |
| 8 | Extract Image URL | Falls back to placeholder URL |
| 9 | Post to Facebook | SUCCESS (uses placeholder image) |
| 10-11 | Instagram Container/Publish | May fail if placeholder URL rejected |
| 12 | Post to LinkedIn | FAILED: 401 Unauthorized |
| 13 | Aggregate Results | Mixed results collected |
| 14 | Log to Google Sheets | Row appended with error details |

### Expected Response
```json
{
  "success": true,
  "message": "Social media automation completed",
  "topic": "Future of Remote Work",
  "image_url": "https://placehold.co/1024x1024/6366f1/white?text=AI+Generated",
  "results": {
    "facebook": "SUCCESS (id:...)",
    "instagram": "FAILED: Invalid image URL format",
    "linkedin": "FAILED: {\"status\": 401, \"message\": \"Unauthorized\"}",
    "youtube": "INFO: Description generated only (upload requires video file)"
  }
}
```

### Expected Google Sheets Row
| Image_Status | Facebook_Status | Instagram_Status | LinkedIn_Status |
|---|---|---|---|
| fallback | SUCCESS (id:...) | FAILED: ... | FAILED: 401 |

### Pass Criteria
- ✅ Workflow completes (does NOT halt on individual node failures)
- ✅ Placeholder image URL used when Leonardo fails
- ✅ Facebook posting succeeds independently
- ✅ Errors from Instagram and LinkedIn are captured (not thrown)
- ✅ Google Sheets row contains error details in status columns
- ✅ Final webhook response is 200 (not 500)

---

## Running All Test Cases

### Quick Test Script
```bash
#!/bin/bash
WEBHOOK_URL="http://localhost:5678/webhook/social-automation"

echo "=== Test Case 1: Happy Path ==="
curl -s -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"topic":"Sustainable Energy Revolution","brand_name":"EcoTech Solutions","tone":"inspirational","platforms":["facebook","instagram","linkedin","youtube"]}' \
  | python -m json.tool

echo ""
echo "=== Test Case 2: Casual Brand ==="
curl -s -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"topic":"Morning Coffee Culture","brand_name":"BrewCo","tone":"casual","platforms":["facebook","linkedin"]}' \
  | python -m json.tool

echo ""
echo "=== Test Case 3: Remote Work ==="
curl -s -X POST "$WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"topic":"Future of Remote Work","brand_name":"WorkShift Pro","tone":"professional","platforms":["facebook","instagram","linkedin","youtube"]}' \
  | python -m json.tool
```

### Verification Checklist After All Tests
- [ ] Google Sheets has 3 new rows
- [ ] Each row has different topic/brand
- [ ] At least 2 rows show Facebook SUCCESS
- [ ] Image URLs are populated (either real or placeholder)
- [ ] No workflow execution shows "Error" status in n8n dashboard

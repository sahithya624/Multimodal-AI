# API Key Scrutiny & Configuration Guide

To move this project from **Mock Mode** to **Production Mode**, you need to acquire valid API keys for the AI services. This guide details exactly where to get them and how to configure them in your `.env` file.

---

## 1. Google Cloud Vision API (Critical)
Used for image analysis (identifying objects, landmarks, text).

**Steps:**
1.  Go to the [Google Cloud Console](https://console.cloud.google.com/).
2.  Create a new project (e.g., "Fact-Check-AI").
3.  Navigate to **APIs & Services > Library**.
4.  Search for **"Cloud Vision API"** and click **Enable**.
5.  Go to **APIs & Services > Credentials**.
6.  Click **Create Credentials > API Key**.
7.  Copy the generated key (starts with `AIza...`).

**Add to `.env`:**
```env
GOOGLE_VISION_API_KEY=AIzaSyD...
```

---

## 2. Google Custom Search API (Critical)
Used for verifying claims against trusted news sources.

**Part A: Enable the API**
1.  Go to the [Google Cloud Console Library](https://console.cloud.google.com/apis/library).
2.  Search for **"Custom Search API"** and click **Enable**.
3.  Use the **same API Key** generated in Step 1 (or create a new one).

**Part B: Create a Search Engine**
1.  Go to [Programmable Search Engine](https://programmablesearchengine.google.com/).
2.  Click **Add**.
3.  **Name**: "Fact Check Search".
4.  **What to search**: Select "Search the entire web".
5.  Click **Create**.
6.  On the overview page, copy the **Search engine ID** (CX ID).

**Add to `.env`:**
```env
GOOGLE_SEARCH_API_KEY=AIzaSyD...  (Same as Vision Key usually)
GOOGLE_SEARCH_ENGINE_ID=0123456789...
```

---

## 3. OpenAI API (Optional)
Used as an alternative for advanced vision analysis if Google Vision is disabled.

**Steps:**
1.  Go to [OpenAI Platform](https://platform.openai.com/).
2.  Sign up/Log in and set up billing.
3.  Go to **API Keys**.
4.  Click **Create new secret key**.
5.  Copy the key (starts with `sk-...`).

**Add to `.env`:**
```env
OPENAI_API_KEY=sk-...
```

---

## 4. Final Configuration Steps

1.  Open your `.env` file in the project root.
2.  Paste your keys into the corresponding lines.
3.  **IMPORTANT:** Change `MOCK_MODE` to `false` to start using reliable real-world data.

**Example `.env` file:**
```env
# Mode Settings
MOCK_MODE=false
ENABLE_REVERSE_IMAGE_SEARCH=true
ENABLE_METADATA_EXTRACTION=true

# API Keys
GOOGLE_VISION_API_KEY=AIzaSyD...
GOOGLE_SEARCH_API_KEY=AIzaSyD...
GOOGLE_SEARCH_ENGINE_ID=0123...
OPENAI_API_KEY=sk-proj...

# Configuration
CACHE_ENABLED=true
CACHE_TTL=3600
MAX_IMAGE_SIZE_MB=10
LOG_LEVEL=INFO
UPLOAD_DIR=temp_uploads
```

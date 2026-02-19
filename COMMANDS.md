# Multimodal AI Fact-Checking - Command Reference

Complete guide for executing and managing the project on Windows.

---

## 📋 Table of Contents

1. [Quick Start](#quick-start)
2. [Setup Commands](#setup-commands)
3. [Execution Commands](#execution-commands)
4. [Testing Commands](#testing-commands)
5. [Debugging Commands](#debugging-commands)
6. [Maintenance Commands](#maintenance-commands)
7. [Troubleshooting](#troubleshooting)

---

## 🚀 Quick Start

### One-Click Execution (Easiest Method)
```bash
# Navigate to project directory
cd "c:\INTERNSHIP\PROJECTS\Multimodel AI"

# Run the application (starts backend + opens frontend)
.\run_app.bat
```

**What this does:**
- ✅ Activates virtual environment
- ✅ Starts backend server on port 8000
- ✅ Opens frontend in default browser

---

## 🔧 Setup Commands

### 1. Create Virtual Environment
```bash
# Navigate to project directory
cd "c:\INTERNSHIP\PROJECTS\Multimodel AI"

# Create virtual environment
python -m venv venv
```

### 2. Activate Virtual Environment
```bash
# Windows PowerShell
.\venv\Scripts\activate

# Windows Command Prompt
venv\Scripts\activate.bat
```

### 3. Install Dependencies
```bash
# Make sure virtual environment is activated first
pip install -r requirements.txt
```

### 4. Install Optional NLP Model (Recommended)
```bash
# Download spaCy English model for better claim extraction
python -m spacy download en_core_web_sm
```

### 5. Configure Environment Variables
```bash
# Copy example configuration
copy .env.example .env

# Edit configuration (use your preferred editor)
notepad .env
```

**Key Settings in `.env`:**
```env
MOCK_MODE=false                    # Set to true for testing without API keys
GOOGLE_VISION_API_KEY=your_key     # Google Cloud Vision API
GOOGLE_SEARCH_API_KEY=your_key     # Google Custom Search API
GOOGLE_SEARCH_ENGINE_ID=your_id    # Custom Search Engine ID
OPENAI_API_KEY=your_key            # OpenAI API (optional)
```

---

## ▶️ Execution Commands

### Method 1: One-Click Execution (Recommended)
```bash
.\run_app.bat
```

### Method 2: Manual Backend Start
```bash
# Activate virtual environment
.\venv\Scripts\activate

# Start backend server
cd backend
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

**Alternative:**
```bash
cd backend
python main.py
```

### Method 3: Custom Port
```bash
# Run on different port (e.g., 8001)
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8001 --reload
```

### Frontend Access
```bash
# Option 1: Double-click in File Explorer
# Navigate to: frontend/index.html or frontend/fact-check.html

# Option 2: Open with default browser (PowerShell)
start frontend\index.html
start frontend\fact-check.html

# Option 3: Open with specific browser
chrome.exe frontend\fact-check.html
firefox.exe frontend\fact-check.html
```

---

## 🧪 Testing Commands

### Run Full Test Suite
```bash
# Activate virtual environment first
.\venv\Scripts\activate

# Run comprehensive tests
python test_example.py
```

### Test Web Search Service
```bash
# Test web source generation
python test_web_search.py
```

### Test API Endpoints with cURL
```bash
# Health check
curl http://localhost:8000/health

# Test fact-check endpoint
curl -X POST "http://localhost:8000/api/fact-check" -F "image=@test_images/flood.jpg" -F "caption=Devastating floods in Miami, Florida - January 2024"
```

### Test with Python Requests
```python
# Create test_api.py
import requests

url = "http://localhost:8000/api/fact-check"
files = {"image": open("test_images/flood.jpg", "rb")}
data = {"caption": "Devastating floods in Miami, Florida - January 2024"}

response = requests.post(url, files=files, data=data)
print(response.json())
```

```bash
# Run the test
python test_api.py
```

---

## 🐛 Debugging Commands

### View Logs
```bash
# View all logs
Get-Content logs\fact_check_ai.log -Tail 50

# View specific service logs
Get-Content logs\web_search_service.log -Tail 30
Get-Content logs\vision_analyzer.log -Tail 30
Get-Content logs\orchestrator.log -Tail 30
Get-Content logs\discrepancy_detector.log -Tail 30

# Follow logs in real-time (PowerShell)
Get-Content logs\fact_check_ai.log -Wait -Tail 20
```

### Check Running Processes
```bash
# Check if server is running
netstat -ano | findstr :8000

# Find process using port 8000
Get-Process -Id (Get-NetTCPConnection -LocalPort 8000).OwningProcess
```

### Kill Server Process
```bash
# If server is stuck, kill the process
# First, find the process ID
netstat -ano | findstr :8000

# Then kill it (replace PID with actual process ID)
taskkill /PID <PID> /F
```

### Check Python Environment
```bash
# Verify Python version
python --version

# Check installed packages
pip list

# Verify specific package
pip show fastapi
pip show pillow
pip show google-cloud-vision
```

### Test API Documentation
```bash
# Open interactive API docs in browser
start http://localhost:8000/docs

# Alternative: ReDoc documentation
start http://localhost:8000/redoc
```

---

## 🔄 Maintenance Commands

### Update Dependencies
```bash
# Update all packages
pip install --upgrade -r requirements.txt

# Update specific package
pip install --upgrade fastapi
```

### Clear Cache
```bash
# Remove cache directory
Remove-Item -Recurse -Force cache

# Clear Python cache
Remove-Item -Recurse -Force backend\__pycache__
Remove-Item -Recurse -Force backend\*\__pycache__
```

### Clear Temporary Files
```bash
# Remove temporary uploads
Remove-Item -Recurse -Force temp_uploads\*

# Clear logs
Remove-Item logs\*.log
```

### Reinstall Virtual Environment
```bash
# Deactivate current environment
deactivate

# Remove old environment
Remove-Item -Recurse -Force venv

# Create new environment
python -m venv venv

# Activate and install
.\venv\Scripts\activate
pip install -r requirements.txt
```

---

## ❌ Troubleshooting

### Issue: Port Already in Use
```bash
# Find and kill process using port 8000
$process = Get-NetTCPConnection -LocalPort 8000 -ErrorAction SilentlyContinue
if ($process) {
    Stop-Process -Id $process.OwningProcess -Force
}

# Or use a different port
python -m uvicorn backend.main:app --host 0.0.0.0 --port 8001 --reload
```

### Issue: Module Not Found
```bash
# Ensure virtual environment is activated
.\venv\Scripts\activate

# Reinstall dependencies
pip install -r requirements.txt

# Verify installation
pip list | findstr fastapi
```

### Issue: API Keys Not Working
```bash
# Check .env file exists
Test-Path .env

# View current configuration (without exposing keys)
Get-Content .env | Select-String "MOCK_MODE"

# Test in mock mode (no API keys needed)
# Edit .env and set: MOCK_MODE=true
```

### Issue: Frontend Can't Connect to Backend
```bash
# 1. Verify backend is running
curl http://localhost:8000/health

# 2. Check CORS settings in backend/main.py
# 3. Ensure frontend is using correct API URL (http://localhost:8000)

# 4. Check browser console for errors (F12 in browser)
```

### Issue: Image Upload Fails
```bash
# Check upload directory exists
Test-Path temp_uploads

# Create if missing
New-Item -ItemType Directory -Force -Path temp_uploads

# Check file size limits in .env
Get-Content .env | Select-String "MAX_IMAGE_SIZE"
```

---

## 📊 Useful Monitoring Commands

### Monitor Server Logs in Real-Time
```bash
# Open multiple PowerShell windows and run:

# Window 1: Main application logs
Get-Content logs\fact_check_ai.log -Wait -Tail 20

# Window 2: Web search logs
Get-Content logs\web_search_service.log -Wait -Tail 20

# Window 3: Vision analysis logs
Get-Content logs\vision_analyzer.log -Wait -Tail 20
```

### Check System Resources
```bash
# Check memory usage
Get-Process python | Select-Object ProcessName, @{Name="Memory(MB)";Expression={$_.WorkingSet / 1MB}}

# Check CPU usage
Get-Process python | Select-Object ProcessName, CPU
```

### Performance Testing
```bash
# Measure API response time
Measure-Command {
    curl -X POST "http://localhost:8000/api/fact-check" -F "image=@test_images/flood.jpg" -F "caption=Test"
}
```

---

## 🎯 Common Workflows

### Daily Development Workflow
```bash
# 1. Navigate to project
cd "c:\INTERNSHIP\PROJECTS\Multimodel AI"

# 2. Activate environment
.\venv\Scripts\activate

# 3. Pull latest changes (if using git)
git pull

# 4. Update dependencies (if needed)
pip install -r requirements.txt

# 5. Start server
.\run_app.bat
```

### Testing Workflow
```bash
# 1. Activate environment
.\venv\Scripts\activate

# 2. Run tests
python test_example.py
python test_web_search.py

# 3. Check logs for errors
Get-Content logs\fact_check_ai.log -Tail 50

# 4. Test via frontend
start frontend\fact-check.html
```

### Production Deployment Preparation
```bash
# 1. Set production mode
# Edit .env: MOCK_MODE=false

# 2. Verify all API keys are set
Get-Content .env

# 3. Run full test suite
python test_example.py

# 4. Check for errors
Get-Content logs\*.log | Select-String "ERROR"

# 5. Test with real images
# Upload various test images through frontend
```

---

## 📱 Access Points Summary

| Service | URL | Description |
|---------|-----|-------------|
| **Backend API** | http://localhost:8000 | Main API server |
| **API Docs (Swagger)** | http://localhost:8000/docs | Interactive API documentation |
| **API Docs (ReDoc)** | http://localhost:8000/redoc | Alternative API documentation |
| **Health Check** | http://localhost:8000/health | Server health status |
| **Landing Page** | `frontend/index.html` | Project landing page |
| **Fact-Check Tool** | `frontend/fact-check.html` | Main application interface |

---

## 🔑 Environment Variables Reference

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `MOCK_MODE` | No | `true` | Use mock data instead of real APIs |
| `GOOGLE_VISION_API_KEY` | Yes* | - | Google Cloud Vision API key |
| `GOOGLE_SEARCH_API_KEY` | Yes* | - | Google Custom Search API key |
| `GOOGLE_SEARCH_ENGINE_ID` | Yes* | - | Custom Search Engine ID |
| `OPENAI_API_KEY` | No | - | OpenAI API key (alternative to Google Vision) |
| `CACHE_ENABLED` | No | `true` | Enable response caching |
| `CACHE_TTL` | No | `3600` | Cache time-to-live (seconds) |
| `MAX_IMAGE_SIZE_MB` | No | `10` | Maximum upload size |
| `LOG_LEVEL` | No | `INFO` | Logging level (DEBUG/INFO/WARNING/ERROR) |

*Required only when `MOCK_MODE=false`

---

## 📚 Additional Resources

- **Full Documentation**: [README.md](README.md)
- **Quick Start Guide**: [QUICKSTART.md](QUICKSTART.md)
- **Web Sources Fix**: [WEB_SOURCES_FIX.md](WEB_SOURCES_FIX.md)
- **API Documentation**: http://localhost:8000/docs (when server is running)

---

**Built with ❤️ for fighting misinformation**

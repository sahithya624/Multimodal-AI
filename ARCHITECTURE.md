# Architecture Overview

The **Fact-Check Multimodal AI** is a modular, AI-driven system designed to detect misinformation by analyzing images paired with potentially misleading captions. The system integrates computer vision, metadata analysis, web search, and NLP-based reasoning to deliver interpretable verdicts while maintaining security and privacy through temporary data handling.

---

## Prerequisites

### Development Knowledge
- Python programming fundamentals
- RESTful API design and FastAPI framework
- Image processing and metadata extraction concepts
- Natural Language Processing (NLP) basics
- Understanding of multimodal AI systems
- Web search and information retrieval principles
- Asynchronous programming with async/await

### Tools & Frameworks
- **FastAPI** → https://fastapi.tiangolo.com
- **Pillow (PIL)** → https://pillow.readthedocs.io
- **spaCy** → https://spacy.io
- **Geopy** → https://geopy.readthedocs.io
- **Python 3.9+** → https://python.org
- **Visual Studio Code** → https://code.visualstudio.com
- **Uvicorn** → https://www.uvicorn.org

### API Requirements (Optional - for Production Mode)
- **Google Cloud Vision API** → https://cloud.google.com/vision
  - Enable Cloud Vision API in Google Cloud Console
  - Create service account and download credentials
- **OpenAI API** (alternative) → https://platform.openai.com
  - Get API key from OpenAI dashboard
- **Google Custom Search API** → https://developers.google.com/custom-search
  - Create Custom Search Engine
  - Obtain API key and Search Engine ID

### Execution Environment
- **Local / Offline execution** (Mock Mode - no API keys required)
- **Production deployment** (requires API keys)
- Image file input (JPEG/PNG, max 10MB)
- Text caption input via web interface or API
- Modern web browser for frontend interface
- Internet connection for web search and external API calls (Production Mode)

---

## Core Components

### FastAPI Backend
- Handles API request routing and response management
- Manages file upload processing and temporary storage
- Executes orchestrated fact-checking pipeline
- Provides RESTful endpoints for frontend integration
- Serves interactive API documentation via Swagger UI

### Frontend Interface
- **Landing Page** (`index.html`): Professional introduction and navigation
- **Fact-Check Tool** (`fact-check.html`): Interactive interface for image upload and caption input
- Displays verification results including verdict, confidence, and evidence
- Uses vanilla JavaScript and CSS for responsive, lightweight UI
- Provides visual feedback with animations and professional styling

### Orchestrator (`core/orchestrator.py`)
- Coordinates data flow between all services and modules
- Manages parallel execution of metadata extraction, vision analysis, and claim extraction
- Aggregates multimodal signals from different analysis pipelines
- Controls the fact-checking workflow from input to verdict generation
- Handles error propagation and fallback mechanisms

---

## AI Models & Services Integrated

### Vision Analysis Services
- **Google Cloud Vision API**: Object detection, landmark recognition, OCR, and scene analysis
- **OpenAI Vision API** (alternative): Advanced image understanding and content description
- **Reverse Image Search**: Identifies original sources and earliest known usage of images
- Extracts visual context including objects, text, locations, and scene attributes

### Metadata Processing
- **EXIF Data Extraction**: Camera model, capture date/time, GPS coordinates, edit history
- **Geolocation Analysis**: Converts GPS coordinates to human-readable locations using Geopy
- **Temporal Analysis**: Validates date consistency between metadata and claims
- **Edit Detection**: Identifies software modifications and image manipulation indicators

### Natural Language Processing
- **spaCy NLP Engine**: Entity recognition, claim extraction, and text analysis
- **Claim Extractor**: Identifies factual assertions (who, what, where, when) from captions
- **Date Parser**: Extracts and normalizes temporal references from text
- **Entity Extraction**: Identifies people, locations, organizations, and events

### Web Search & Verification
- **DuckDuckGo Search Integration**: Privacy-focused web search for claim verification
- **Source Credibility Analyzer**: Evaluates reliability of news sources and domains
- **Evidence Aggregation**: Collects supporting and contradicting information from web sources
- **Temporal Verification**: Cross-references claimed dates with actual event timelines

---

## Data Processing Pipeline

1. **Input Reception**
   - Image file upload (JPEG/PNG, max 10MB)
   - Caption/claim text submission
   - Request validation and sanitization

2. **Parallel Analysis Phase**
   - Metadata extraction from image EXIF data
   - Vision AI analysis for content understanding
   - Claim extraction from caption text
   - Reverse image search for source identification

3. **Web Verification**
   - Search query generation from extracted claims
   - Web search execution across multiple sources
   - Source credibility assessment
   - Evidence collection and ranking

4. **Discrepancy Detection**
   - Temporal discrepancies (date mismatches)
   - Geospatial discrepancies (location conflicts)
   - Contextual discrepancies (event/content misalignment)
   - Severity scoring for each discrepancy type

5. **Verdict Classification**
   - Rule-based and threshold-driven decision logic
   - Multimodal signal fusion (metadata + vision + web evidence)
   - Confidence score calculation
   - Verdict assignment: TRUE, MISLEADING, FALSE, or INSUFFICIENT_EVIDENCE

6. **Response Generation**
   - Structured JSON response with verdict and evidence
   - Human-readable explanation generation
   - Processing metadata and timing information
   - Evidence packaging for frontend display

---

## Internal Architecture Structure

### Attendance Tracking *(Not Applicable)*
*This module is not part of the fact-checking system.*

### Engagement Estimation → **Discrepancy Detection**
The system identifies and scores discrepancies across multiple dimensions:
- **Temporal Discrepancies**: Mismatches between image capture date and claimed event date
- **Geospatial Discrepancies**: Conflicts between GPS metadata and claimed location
- **Contextual Discrepancies**: Inconsistencies between visual content and caption claims
- **Severity Scoring**: High/Medium/Low classification based on evidence strength

### Teaching Suggestion Generation → **Verdict Classification**
The verdict classifier operates through:
- **Evidence Aggregation**: Combines metadata, vision analysis, and web search results
- **Discrepancy Weighting**: Prioritizes high-severity conflicts
- **Credibility Assessment**: Evaluates source reliability and evidence quality
- **Confidence Scoring**: Calculates certainty level (0.0 - 1.0)
- **Verdict Assignment**: Classifies as TRUE, MISLEADING, FALSE, or INSUFFICIENT_EVIDENCE

### Student Session Analytics → **Evidence Tracking**
The system maintains comprehensive evidence trails:
- **Web Sources**: URLs, titles, snippets, and credibility scores
- **Reverse Image Results**: Original sources and earliest known usage
- **Vision Analysis**: Detected objects, landmarks, text, and scene context
- **Metadata Analysis**: EXIF data, GPS coordinates, and edit history
- **Processing Metrics**: Execution time, API calls, and cache hits

### Report Generation and Visualization
- **Structured JSON Output**: Machine-readable verdict with full evidence chain
- **Human-Readable Explanations**: Natural language summaries of findings
- **Evidence Presentation**: Organized display of supporting/contradicting information
- **Interactive Frontend**: Visual verdict display with expandable evidence sections
- **API Documentation**: Auto-generated Swagger UI for developer integration

---

## Module Communication

Each module operates independently and communicates through:
- **Pydantic Models**: Type-safe data schemas for all inter-module communication
- **Async/Await Patterns**: Non-blocking I/O for parallel service execution
- **Shared Configuration**: Centralized settings via `config.py` and environment variables
- **Logging System**: Structured logging for debugging and monitoring
- **Cache Layer**: Optional caching for expensive operations (reverse image search, web queries)

---

## Technology Stack

### Backend
- **FastAPI**: Modern async web framework
- **Pydantic**: Data validation and settings management
- **Uvicorn**: ASGI server for production deployment
- **Python 3.9+**: Core runtime environment

### AI & ML Libraries
- **Google Cloud Vision**: Image analysis and OCR
- **OpenAI API**: Alternative vision analysis
- **spaCy**: NLP and entity extraction
- **Pillow + piexif**: Image processing and EXIF handling

### External Services
- **DuckDuckGo Search**: Privacy-focused web search
- **Geopy**: Geocoding and location services
- **dateparser**: Temporal expression parsing

### Development & Testing
- **pytest**: Unit and integration testing
- **httpx**: Async HTTP client for testing
- **python-dotenv**: Environment variable management

---

## Deployment Architecture

### Mock Mode (Development)
- No external API keys required
- Simulated responses for all services
- Ideal for testing and demonstration
- Configurable via `MOCK_MODE=true` in `.env`

### Production Mode
- Real API integration with Google Cloud Vision, OpenAI, and web search
- Secure API key management via environment variables
- Temporary file storage with automatic cleanup
- CORS configuration for frontend integration
- Rate limiting and error handling for external services

---

## Security & Privacy

- **Temporary Storage**: Uploaded images deleted immediately after processing
- **No Persistent Data**: No user data or images stored long-term
- **Environment Variables**: Secure API key storage outside codebase
- **Input Validation**: File type, size, and content validation
- **CORS Protection**: Configured allowed origins for API access
- **Error Sanitization**: No sensitive information leaked in error responses

---

## Scalability & Extensibility

The modular architecture enables:
- **Service Swapping**: Easy replacement of vision/search providers
- **Parallel Processing**: Async execution of independent analysis tasks
- **Cache Integration**: Optional Redis/file-based caching for expensive operations
- **API Versioning**: Support for multiple API versions
- **Plugin Architecture**: New discrepancy detectors and evidence sources can be added independently
- **Horizontal Scaling**: Stateless design allows multiple backend instances

---

## Performance Optimization

- **Async I/O**: Non-blocking operations for external API calls
- **Parallel Execution**: Simultaneous metadata, vision, and claim extraction
- **Lazy Loading**: Services initialized only when needed
- **Response Streaming**: Chunked responses for large evidence sets
- **Caching Strategy**: Reverse image search and web query results cached
- **Resource Limits**: File size restrictions and timeout configurations

---

## Development Milestones

### Milestone 1: Requirements Specification and Environment Setup
This milestone focuses on defining functional requirements, selecting libraries, and preparing the development environment.

**Activity 1.1: Create requirements.txt**

**Activity 1.2: Install required libraries and set up virtual environment**

### Milestone 2: Metadata and Vision Module Development
This milestone implements image metadata extraction, EXIF analysis, and vision AI integration for content understanding.

**Activity 2.1: Metadata extraction and geolocation analysis**

**Activity 2.2: Vision AI integration and reverse image search**

### Milestone 3: NLP and Web Search Module Development
This milestone introduces natural language processing for claim extraction and web search for evidence verification.

**Activity 3.1: Claim extraction and entity recognition**

**Activity 3.2: Web search integration and source credibility analysis**

### Milestone 4: Multimodal Reasoning Agent Implementation
This milestone focuses on aggregating signals from metadata, vision, and web search modules and applying rule-based reasoning.

**Activity 4.1: Multimodal discrepancy detection**

**Activity 4.2: Verdict classification and confidence scoring logic**

### Milestone 5: Evidence Aggregation and Explanation Engine
This milestone generates human-readable explanations and structures evidence for user presentation based on verification results.

**Activity 5.1: Evidence packaging and explanation generation logic**

**Activity 5.2: Response formatting and API documentation**

### Milestone 6: Interface, Testing, and Deployment
This milestone validates system performance and provides user-facing interfaces for fact-checking.

**Activity 6.1: Run core backend application**

**Activity 6.2: Launch frontend interface (landing page and fact-check tool)**

**Activity 6.3: Validate outputs and edge cases**

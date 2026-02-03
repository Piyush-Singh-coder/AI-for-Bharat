# Design Document: AI Study Buddy

## Overview

The AI Study Buddy is a full-stack educational platform built with FastAPI (backend) and React (frontend) that leverages AWS Bedrock AI services and PostgreSQL with pgvector for intelligent document processing and retrieval. The system implements a Retrieval Augmented Generation (RAG) architecture to provide context-aware responses based on uploaded study materials.

The core workflow involves:
1. Users create study sessions and upload materials (PDFs, images, audio, YouTube videos)
2. Documents are processed, chunked, and embedded into a vector store
3. User queries trigger semantic search to retrieve relevant chunks
4. Retrieved context is passed to LLMs for generating accurate, grounded responses
5. Additional features (quizzes, summaries, presentations) leverage the same RAG pipeline

## Architecture

### High-Level Architecture

```
┌─────────────────┐
│   Frontend      │
│   (React)       │
└────────┬────────┘
         │ HTTP/REST
         ▼
┌─────────────────────────────────────────┐
│         FastAPI Backend                 │
│  ┌─────────────────────────────────┐   │
│  │  Routers (API Endpoints)        │   │
│  │  - Session, Upload, Chat        │   │
│  │  - Quiz, Audio, Slides          │   │
│  └──────────┬──────────────────────┘   │
│             │                           │
│  ┌──────────▼──────────────────────┐   │
│  │  Services Layer                 │   │
│  │  - RAGService                   │   │
│  │  - ProcessorService             │   │
│  │  - PPTService, DocxGenerator    │   │
│  └──────────┬──────────────────────┘   │
└─────────────┼───────────────────────────┘
              │
    ┌─────────┴─────────┐
    │                   │
    ▼                   ▼
┌─────────────┐   ┌──────────────────┐
│ PostgreSQL  │   │  AWS Bedrock     │
│ + pgvector  │   │  - Nova Pro LLM  │
│             │   │  - Titan Embed   │
└─────────────┘   └──────────────────┘
                  ┌──────────────────┐
                  │  OpenAI          │
                  │  - Whisper STT   │
                  │  - TTS           │
                  └──────────────────┘
```

### Component Responsibilities

**Frontend (React + TypeScript)**
- User interface for all features
- File upload handling
- Real-time chat interface
- Quiz presentation and scoring
- Audio recording and playback

**Backend API (FastAPI)**
- RESTful API endpoints
- Request validation with Pydantic
- Background task processing
- CORS configuration
- Database session management

**RAGService**
- Vector store management (LangChain + PGVector)
- Document chunking and embedding
- Semantic search and retrieval
- LLM prompt engineering
- Context formatting and source tracking

**ProcessorService**
- Multi-format document processing
- PDF text extraction with page tracking
- Image analysis using vision models
- Audio transcription (AWS Transcribe + OpenAI fallback)
- YouTube video download and processing

**PPTService & DocxGenerator**
- PowerPoint presentation generation
- DOCX document creation
- Professional styling and formatting

### Technology Stack

**Backend:**
- Python 3.12+
- FastAPI (web framework)
- SQLAlchemy (ORM)
- LangChain (RAG orchestration)
- Pydantic (data validation)
- boto3 (AWS SDK)
- pypdf (PDF processing)
- python-pptx (presentation generation)
- python-docx (document generation)
- yt-dlp (YouTube processing)

**AI/ML:**
- AWS Bedrock Nova Pro (text generation)
- AWS Bedrock Titan Embeddings (vector embeddings)
- AWS Transcribe (speech-to-text)
- OpenAI Whisper (STT fallback)
- OpenAI TTS (text-to-speech)

**Database:**
- PostgreSQL 14+
- pgvector extension (vector similarity search)

**Frontend:**
- React 18+
- TypeScript
- Vite (build tool)
- Tailwind CSS (styling)

## Components and Interfaces

### 1. Session Router (`/api/session`)

**Endpoints:**

```python
POST /api/session/create
Response: {
    "session_id": str,
    "message": str
}

DELETE /api/session/{session_id}
Response: {
    "message": str  # Includes count of deleted chunks
}
```

**Responsibilities:**
- Generate unique session identifiers (UUID v4)
- Coordinate session deletion with RAGService
- Return deletion statistics

### 2. Upload Router (`/api/upload`)

**Endpoints:**

```python
POST /api/upload/
Request (multipart/form-data):
    - files: List[UploadFile] (optional)
    - youtube_url: str (optional)
    - session_id: str (required)

Response: {
    "message": str,
    "session_id": str,
    "status": "processing"
}
```

**Responsibilities:**
- Accept multiple file uploads and YouTube URLs
- Read file contents immediately (before background processing)
- Queue background processing tasks
- Return immediately to avoid blocking

**Background Processing Flow:**
1. For each file: ProcessorService.process_file_sync()
2. For YouTube: ProcessorService.process_youtube()
3. For each result: RAGService.add_document()
4. Log processing completion

### 3. Chat Router (`/api/chat`)

**Endpoints:**

```python
POST /api/chat/
Request: {
    "query": str,
    "session_id": str
}

Response: {
    "response": str,
    "sources": List[str]  # Source citations with page numbers
}
```

**Responsibilities:**
- Validate chat requests
- Invoke RAGService for context retrieval and generation
- Format responses with source attribution

### 4. Quiz Router (`/api/quiz`)

**Endpoints:**

```python
POST /api/quiz/generate
Request: {
    "session_id": str,
    "topic": str (default: "general"),
    "difficulty": str (default: "medium"),  # easy/medium/hard
    "num_questions": int (default: 5, range: 5-50)
}

Response: {
    "questions": List[{
        "question": str,
        "options": List[str],  # 4 options
        "answer": str,
        "topic": str
    }],
    "count": int,
    "difficulty": str,
    "requested": int,
    "warning": str (optional)
}

POST /api/quiz/analyze
Request: {
    "session_id": str,
    "questions": List[Dict],
    "user_answers": Dict[str, str]  # question_index -> answer
}

Response: {
    "score": int,
    "total": int,
    "weak_spots": List[{
        "question": str,
        "topic": str,
        "correct_answer": str,
        "your_answer": str
    }],
    "topics_to_review": List[str],
    "recommendation": str
}

POST /api/quiz/summary
Request: {
    "session_id": str,
    "context": str (optional),
    "summary_type": str (default: "detailed"),  # brief/detailed
    "source_filter": str (optional)
}

Response: {
    "summary": str
}

GET /api/quiz/documents/{session_id}
Response: {
    "documents": List[str]  # List of source filenames
}

POST /api/quiz/pyq-generator
Request (multipart/form-data):
    - session_id: str
    - file: UploadFile (PYQ paper)

Response: {
    "paper": List[{
        "section": str,
        "marks": int,
        "questions": List[{
            "question": str,
            "answer": str
        }]
    }],
    "original_pattern": Dict
}

POST /api/quiz/download-paper
Request: {
    # Paper data from pyq-generator
}

Response: DOCX file (binary)
```

### 5. Audio Router (`/api/audio`)

**Endpoints:**

```python
POST /api/audio/interact
Request (multipart/form-data):
    - session_id: str
    - text_input: str (optional)
    - language: str (default: "English")
    - audio_file: UploadFile (optional)

Response: {
    "audio_base64": str,  # Base64-encoded audio
    "user_text": str,     # Transcribed or input text
    "ai_text": str,       # Teacher response text
    "sources": List[str]
}
```

**Responsibilities:**
- Accept voice or text input
- Transcribe audio if provided
- Generate teacher-style explanations
- Convert response to speech
- Return audio and transcripts

### 6. Slides Router (`/api/slides`)

**Endpoints:**

```python
POST /api/slides/generate
Request (multipart/form-data):
    - session_id: str
    - topic: str
    - num_slides: int (default: 5)

Response: PPTX file (binary)
```

**Responsibilities:**
- Generate slide content using RAG
- Create professionally styled PowerPoint
- Return downloadable PPTX file

### 7. RAGService

**Core Methods:**

```python
class RAGService:
    def __init__(self, session_id: str = None)
    
    # Document Management
    def add_document(self, text: str, metadata: dict = None) -> int
    def delete_session_documents(self, session_id: str) -> int
    def get_session_documents_list(self) -> List[str]
    
    # Retrieval
    def _get_session_retriever(self, k: int = 15, source_filter: str = None)
    def _format_docs_with_sources(self, docs) -> Tuple[str, List[str]]
    def get_context_for_quiz(self, topic: str) -> Tuple[str, int]
    
    # Generation
    def chat(self, query: str) -> Dict[str, Any]
    def teacher_chat(self, query: str, language: str = "English") -> Dict[str, Any]
    def generate_quiz(self, topic: str, difficulty: str, num_questions: int) -> Dict
    def analyze_weak_spots(self, questions: List, user_answers: Dict) -> Dict
    def generate_summary(self, text_context: str, summary_type: str, source_filter: str) -> str
    def generate_summary_from_store(self, summary_type: str, source_filter: str) -> str
    def analyze_pyq_pattern(self, pyq_text: str) -> Dict
    def generate_sample_paper(self, session_context: str, pyq_pattern: Dict) -> Dict
    async def generate_slide_content(self, topic: str, num_slides: int) -> List[Dict]
```

**Key Design Decisions:**

1. **Session-Based Filtering**: All vector searches filter by session_id to ensure users only retrieve their own documents

2. **Chunking Strategy**: 
   - Chunk size: 1000 characters
   - Overlap: 200 characters
   - Uses RecursiveCharacterTextSplitter for semantic boundaries

3. **Retrieval Configuration**:
   - Default k=15 for chat (balanced recall/precision)
   - k=20 for quiz generation (more context needed)
   - k=100 for detailed summaries (comprehensive coverage)
   - Cosine similarity for vector search

4. **Prompt Engineering**:
   - System prompts enforce grounding in retrieved context
   - Explicit instructions to avoid hallucination
   - Temperature=0.3 for factual responses
   - Temperature=0.5 for creative tasks (teacher mode, analogies)

5. **Source Attribution**:
   - Extracts page numbers from chunk metadata
   - Deduplicates sources
   - Returns formatted citations (e.g., "document.pdf (Page 5/20)")

### 8. ProcessorService

**Core Methods:**

```python
class ProcessorService:
    def __init__(self)
    
    # File Processing
    async def process_file(self, file: UploadFile) -> Tuple[str, Dict]
    def process_file_sync(self, content: bytes, filename: str, content_type: str) -> Tuple[str, Dict]
    
    # Format-Specific Processing
    def process_pdf(self, file_stream, filename: str) -> Tuple[str, Dict]
    def process_image(self, file_bytes: bytes) -> str
    def process_audio_sync(self, audio_bytes: bytes, filename: str) -> str
    def process_youtube(self, url: str) -> Tuple[str, Dict]
    
    # Audio Services
    def _transcribe_audio_direct(self, audio_bytes: bytes, filename: str) -> str
    def text_to_speech(self, text: str) -> BytesIO
```

**Processing Pipeline:**

1. **PDF Processing**:
   - Uses pypdf.PdfReader
   - Extracts text page-by-page
   - Annotates each page with `[Page X of Y]` markers
   - Returns text + metadata (source, type, total_pages)

2. **Image Processing**:
   - Encodes image to base64
   - Sends to AWS Bedrock Nova Pro (multimodal)
   - Prompts for study-focused text/diagram extraction
   - Returns extracted text

3. **Audio Processing**:
   - Primary: AWS Transcribe (async job with S3 upload)
   - Fallback: OpenAI Whisper (direct API call)
   - Handles multiple formats (mp3, wav, m4a)
   - Polls transcription job with 60-second timeout

4. **YouTube Processing**:
   - Uses yt-dlp to download audio
   - Extracts video metadata (title, duration)
   - Transcribes audio using audio processing pipeline
   - Cleans up temporary files

5. **Text-to-Speech**:
   - Uses OpenAI TTS (model: tts-1, voice: alloy)
   - Handles long text by chunking (4000 char limit)
   - Combines audio chunks into single stream
   - Returns BytesIO audio buffer

## Data Models

### Database Schema

**PostgreSQL Tables (managed by LangChain PGVector):**

```sql
-- Vector embeddings table (created by langchain-postgres)
CREATE TABLE langchain_pg_embedding (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    collection_id UUID,
    embedding VECTOR(1024),  -- Titan embeddings dimension
    document TEXT,
    cmetadata JSONB,
    custom_id TEXT
);

-- Metadata structure in cmetadata JSONB:
{
    "session_id": "uuid-string",
    "source": "filename.pdf",
    "type": "pdf|image|audio|youtube",
    "total_pages": 10,  -- for PDFs
    "video_title": "...",  -- for YouTube
    "duration_seconds": 300  -- for YouTube
}

-- Collection table
CREATE TABLE langchain_pg_collection (
    uuid UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT,
    cmetadata JSONB
);

-- Index for fast vector search (HNSW for approximate nearest neighbor)
CREATE INDEX embedding_hnsw ON langchain_pg_embedding 
USING hnsw (embedding vector_cosine_ops);
```

### API Data Models (Pydantic)

```python
# Session
class SessionResponse(BaseModel):
    session_id: str
    message: str

# Chat
class ChatRequest(BaseModel):
    query: str
    session_id: str

class ChatResponse(BaseModel):
    response: str
    sources: Optional[List[str]] = []

# Quiz
class QuizRequest(BaseModel):
    session_id: str
    topic: Optional[str] = "general"
    difficulty: Optional[str] = Field(default="medium", description="easy, medium, or hard")
    num_questions: Optional[int] = Field(default=5, ge=5, le=50)

class SummaryRequest(BaseModel):
    session_id: str
    context: Optional[str] = None
    summary_type: Optional[str] = "detailed"
    source_filter: Optional[str] = None

class WeakSpotsRequest(BaseModel):
    session_id: str
    questions: List[Dict[str, Any]]
    user_answers: Dict[str, str]
```

### Internal Data Structures

**Document Chunk:**
```python
{
    "page_content": str,  # Chunk text
    "metadata": {
        "session_id": str,
        "source": str,
        "type": str,
        # Additional format-specific fields
    }
}
```

**Quiz Question:**
```python
{
    "question": str,
    "options": List[str],  # 4 options
    "answer": str,  # Correct option
    "topic": str
}
```

**Slide Content:**
```python
{
    "title": str,
    "points": List[str],  # 3-5 bullet points
    "notes": str  # Speaker notes
}
```

**Sample Paper Section:**
```python
{
    "section": str,  # Section name
    "marks": int,  # Marks per question
    "questions": List[{
        "question": str,
        "answer": str
    }]
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I identified the following redundancies and consolidations:

**Redundancies Identified:**
1. Properties 3.4 and 3.5 (metadata serialization/deserialization) can be combined into a single round-trip property
2. Properties 5.4 and 5.7 (insufficient content handling) test the same behavior and can be combined
3. Properties 11.5 and 11.6 (session and source filtering) can be combined into a general filtering property
4. Properties 2.1, 2.6, and 2.7 overlap in testing document processing and chunking - can be consolidated
5. Properties 4.1 and 5.1 both test context retrieval - can be generalized
6. Properties 10.6 and 10.7 overlap in testing audio response format - can be combined

**Consolidation Strategy:**
- Combine serialization properties into one round-trip test
- Merge filtering properties into a parameterized test
- Create a general "document processing pipeline" property
- Unify context retrieval properties across features
- Merge audio response validation properties

After reflection, I've reduced the property count from 60+ potential properties to 35 unique, non-redundant properties that provide comprehensive coverage.

### Correctness Properties

#### Session Management Properties

**Property 1: Session ID Uniqueness**
*For any* sequence of session creation requests, all generated session identifiers should be unique with no collisions.
**Validates: Requirements 1.1**

**Property 2: Session Deletion Completeness**
*For any* session with uploaded documents, after deletion, the vector store should contain zero chunks with that session_id.
**Validates: Requirements 1.3**

**Property 3: Deletion Count Accuracy**
*For any* session, if N chunks are added and then the session is deleted, the returned deletion count should equal N.
**Validates: Requirements 1.4**

#### Document Processing Properties

**Property 4: PDF Page Marker Preservation**
*For any* PDF file, the extracted text should contain page markers in the format `[Page X of Y]` for each page.
**Validates: Requirements 2.1**

**Property 5: Document Processing Pipeline Integrity**
*For any* uploaded document, after processing completes, all resulting chunks in the vector store should have the same session_id as specified in the upload request.
**Validates: Requirements 2.1, 2.6, 2.7**

**Property 6: Background Processing Response Time**
*For any* file upload request, the API response time should be less than 1 second regardless of file size.
**Validates: Requirements 2.5, 13.1**

**Property 7: Unsupported File Handling**
*For any* unsupported file type, the system should return a skip message without throwing exceptions.
**Validates: Requirements 2.8**

**Property 8: Multi-File Processing Resilience**
*For any* batch of uploaded files, if one file fails processing, the system should continue processing remaining files.
**Validates: Requirements 13.4**

#### Serialization Properties

**Property 9: Metadata Serialization Round-Trip**
*For any* document metadata object, serializing to JSON then deserializing should produce an equivalent metadata object.
**Validates: Requirements 3.4, 3.5**

**Property 10: Response Format Validation**
*For any* AI service response (image processing, audio transcription), the system should validate that the response is a non-empty string before storing.
**Validates: Requirements 3.2, 3.3**

#### RAG and Retrieval Properties

**Property 11: Context Retrieval for Non-Empty Sessions**
*For any* query on a session containing documents, the system should retrieve at least one relevant chunk.
**Validates: Requirements 4.1, 5.1, 7.1, 9.1**

**Property 12: Source Attribution Completeness**
*For any* chat response where chunks are retrieved, the response should include a non-empty sources list.
**Validates: Requirements 4.3**

**Property 13: Multi-Document Context Aggregation**
*For any* query where multiple documents contain relevant information, retrieved chunks should come from all matching documents.
**Validates: Requirements 4.6**

**Property 14: Session and Source Filtering**
*For any* retrieval query with session_id or source filters, all returned chunks should match the specified filter criteria.
**Validates: Requirements 11.5, 11.6**

**Property 15: Retrieval Result Limit**
*For any* retrieval query with parameter K, the number of returned chunks should not exceed K.
**Validates: Requirements 11.7**

#### Quiz Generation Properties

**Property 16: Quiz Question Structure**
*For any* generated quiz, each question should have exactly 4 options, one correct answer, and a topic label.
**Validates: Requirements 5.2, 5.5, 5.6**

**Property 17: Content-Limited Quiz Generation**
*For any* quiz request where available content is insufficient, the system should return fewer questions than requested and include a warning message.
**Validates: Requirements 5.4, 5.7**

**Property 18: Quiz Answer Validation**
*For any* generated quiz question, the correct answer field should contain one of the four options.
**Validates: Requirements 5.5**

#### Quiz Analysis Properties

**Property 19: Quiz Scoring Accuracy**
*For any* set of quiz answers, the calculated score should equal the count of answers matching the correct answers.
**Validates: Requirements 6.1**

**Property 20: Weak Spot Topic Extraction**
*For any* incorrect answer in quiz analysis, the associated topic should appear in the weak_spots list.
**Validates: Requirements 6.2**

**Property 21: Analysis Response Completeness**
*For any* quiz analysis, the response should contain score, total, weak_spots, and recommendation fields.
**Validates: Requirements 6.3, 6.4**

#### Summary Generation Properties

**Property 22: Brief Summary Length Constraint**
*For any* summary with type "brief", the word count should be between 250 and 400 words.
**Validates: Requirements 7.2**

**Property 23: Detailed Summary Relative Length**
*For any* topic, a detailed summary should be at least 2x longer than a brief summary of the same topic.
**Validates: Requirements 7.3**

**Property 24: Source-Filtered Summary Accuracy**
*For any* summary request with source filter, all retrieved chunks should have metadata matching the specified source.
**Validates: Requirements 7.4**

**Property 25: Summary Formatting Structure**
*For any* generated summary, the text should contain at least one markdown heading (#) or bullet point (-).
**Validates: Requirements 7.6**

#### Sample Paper Generation Properties

**Property 26: PYQ Pattern Extraction Completeness**
*For any* uploaded previous year question paper, the extracted pattern should contain sections, total_marks, and difficulty fields.
**Validates: Requirements 8.1, 8.2**

**Property 27: Sample Paper Structure Consistency**
*For any* generated sample paper, the number of sections should match the number of sections in the input pattern.
**Validates: Requirements 8.3**

**Property 28: Sample Paper JSON Validity**
*For any* generated sample paper, the response should be valid JSON parseable into the expected structure.
**Validates: Requirements 8.5**

**Property 29: DOCX Generation Validity**
*For any* sample paper data, the generated DOCX file should be a valid binary document readable by document processors.
**Validates: Requirements 8.6**

#### Presentation Generation Properties

**Property 30: Slide Count Accuracy**
*For any* slide generation request with num_slides=N, the system should generate exactly N slides.
**Validates: Requirements 9.2**

**Property 31: Slide Content Completeness**
*For any* generated slide, it should contain title, points (list of 3-5 items), and notes fields.
**Validates: Requirements 9.3**

**Property 32: PPTX Generation Validity**
*For any* slide content, the generated PPTX file should be a valid binary presentation readable by presentation software.
**Validates: Requirements 9.5**

#### Teacher Mode Properties

**Property 33: Audio Input Transcription**
*For any* valid audio input to teacher mode, the system should return a non-empty transcribed text.
**Validates: Requirements 10.1**

**Property 34: Teacher Response Audio Format**
*For any* teacher mode response, the output should contain both audio_base64 (non-empty string) and ai_text (non-empty string) fields.
**Validates: Requirements 10.6, 10.7**

#### Error Handling Properties

**Property 35: Graceful Error Handling**
*For any* invalid input (corrupted PDF, invalid image, bad YouTube URL), the system should return an error message without throwing unhandled exceptions.
**Validates: Requirements 12.1, 12.2, 12.4, 12.6**

**Property 36: TTS Fallback Behavior**
*For any* teacher mode request, if TTS generation fails, the response should still contain the ai_text field with the generated response.
**Validates: Requirements 12.5**

**Property 37: Audio Transcription Fallback**
*For any* audio file, if AWS Transcribe fails, the system should attempt transcription with OpenAI Whisper and return a result.
**Validates: Requirements 12.3**

## Error Handling

### Error Categories

**1. Input Validation Errors (400 Bad Request)**
- Empty queries
- Missing required fields (session_id)
- Invalid file formats
- Malformed requests

**2. Processing Errors (500 Internal Server Error)**
- PDF extraction failures
- Image processing failures
- Audio transcription failures
- YouTube download failures
- LLM generation failures
- Vector store connection errors

**3. Not Found Errors (404)**
- Session not found
- No documents in session

### Error Handling Strategies

**Graceful Degradation:**
- AWS Transcribe failure → fallback to OpenAI Whisper
- TTS failure → return text response only
- Single file failure → continue processing other files

**User-Friendly Messages:**
- Empty session: "Please upload study materials first"
- Insufficient content: "Not enough content to generate N questions. Generated M questions instead."
- Processing errors: Include specific error details for debugging

**Logging:**
- Log all processing errors with context
- Log background task completion status
- Log fallback activations

**Retry Logic:**
- No automatic retries for user-facing endpoints (user can retry)
- Background tasks log errors and continue

## Testing Strategy

### Dual Testing Approach

The AI Study Buddy requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests** focus on:
- Specific API endpoint responses
- Edge cases (empty sessions, invalid inputs)
- Error conditions and fallback behavior
- Integration between components
- Mocking external services (AWS, OpenAI)

**Property-Based Tests** focus on:
- Universal properties across all inputs
- Data integrity (session isolation, metadata consistency)
- Format validation (JSON, DOCX, PPTX)
- Invariants (uniqueness, completeness, accuracy)
- Round-trip properties (serialization)

### Property-Based Testing Configuration

**Library:** Hypothesis (Python)

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: `# Feature: ai-study-buddy, Property N: [property description]`
- Custom generators for:
  - Session IDs (UUID v4)
  - Document content (text, PDFs, images)
  - Quiz questions and answers
  - Metadata objects

**Example Test Structure:**

```python
from hypothesis import given, strategies as st
import pytest

# Feature: ai-study-buddy, Property 1: Session ID Uniqueness
@given(st.lists(st.just("create_session"), min_size=10, max_size=100))
def test_session_id_uniqueness(requests):
    """For any sequence of session creation requests, 
    all generated session IDs should be unique."""
    session_ids = [create_session() for _ in requests]
    assert len(session_ids) == len(set(session_ids))

# Feature: ai-study-buddy, Property 9: Metadata Serialization Round-Trip
@given(st.dictionaries(
    keys=st.text(min_size=1),
    values=st.one_of(st.text(), st.integers(), st.floats())
))
def test_metadata_round_trip(metadata):
    """For any metadata object, serializing to JSON then 
    deserializing should produce an equivalent object."""
    import json
    serialized = json.dumps(metadata)
    deserialized = json.loads(serialized)
    assert metadata == deserialized
```

### Integration Testing

**Test Scenarios:**
1. End-to-end document upload and chat flow
2. Quiz generation and analysis workflow
3. Sample paper generation from PYQ
4. Teacher mode with audio input/output
5. Multi-document session management

**External Service Mocking:**
- Mock AWS Bedrock responses for deterministic testing
- Mock OpenAI API calls
- Use test database with pgvector for vector operations

### Performance Testing

**Key Metrics:**
- Upload endpoint response time (< 1 second)
- Chat response time (< 5 seconds)
- Quiz generation time (< 10 seconds)
- Vector search latency (< 500ms)

**Load Testing:**
- Concurrent session creation
- Parallel document uploads
- Multiple simultaneous queries

### Manual Testing Checklist

- [ ] Upload various file formats (PDF, images, audio, YouTube)
- [ ] Test chat with different query types
- [ ] Generate quizzes with different difficulty levels
- [ ] Verify source citations in responses
- [ ] Test teacher mode with voice input
- [ ] Generate presentations and sample papers
- [ ] Test session deletion and cleanup
- [ ] Verify error messages for invalid inputs
- [ ] Test with large documents (100+ pages)
- [ ] Test with multiple concurrent users

## Deployment Considerations

### Environment Variables

Required configuration:
```
# AWS Credentials
AWS_ACCESS_KEY_ID=<key>
AWS_SECRET_ACCESS_KEY=<secret>
AWS_REGION=us-east-1

# AWS Bedrock Models
BEDROCK_TEXT_MODEL=amazon.nova-pro-v1:0
BEDROCK_EMBEDDING_MODEL=amazon.titan-embed-text-v2:0

# OpenAI
OPENAI_API_KEY=<key>

# Database
DATABASE_URL=postgresql://user:pass@host:5432/ai_study_buddy
```

### Database Setup

```sql
-- Install pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- LangChain will create tables automatically
-- Optionally create HNSW index for performance:
CREATE INDEX IF NOT EXISTS embedding_hnsw 
ON langchain_pg_embedding 
USING hnsw (embedding vector_cosine_ops);
```

### Scaling Considerations

**Horizontal Scaling:**
- Stateless API design allows multiple backend instances
- Session IDs enable request routing
- Database connection pooling (pool_size=10, max_overflow=20)

**Vertical Scaling:**
- Increase worker processes for background tasks
- Increase database connection pool size
- Optimize vector index (HNSW vs IVFFlat)

**Caching:**
- Cache frequently accessed documents
- Cache embeddings for common queries
- Redis for session metadata

**Rate Limiting:**
- Implement rate limits for expensive operations (quiz generation, slide creation)
- Queue system for background processing (currently in-memory, consider Celery + Redis)

### Monitoring

**Key Metrics:**
- API response times
- Background task completion rates
- Vector store query performance
- AWS Bedrock API usage and costs
- OpenAI API usage and costs
- Database connection pool utilization
- Error rates by endpoint

**Logging:**
- Structured logging with context (session_id, user_id)
- Log levels: DEBUG for development, INFO for production
- Centralized logging (CloudWatch, ELK stack)

### Security

**API Security:**
- CORS configuration (currently localhost only)
- Add authentication/authorization (JWT tokens)
- Input validation and sanitization
- Rate limiting per user/IP

**Data Security:**
- Encrypt sensitive data at rest
- Use HTTPS for all communications
- Secure credential management (AWS Secrets Manager)
- Regular security audits

**Session Isolation:**
- Strict session_id filtering in all queries
- Prevent cross-session data leakage
- Session expiration and cleanup

## Future Enhancements

1. **User Authentication**: Add user accounts and session ownership
2. **Collaborative Features**: Share sessions between users
3. **Advanced Analytics**: Track learning progress and patterns
4. **Mobile App**: Native iOS/Android applications
5. **Offline Mode**: Cache documents for offline access
6. **Custom Models**: Fine-tune models on user data
7. **Flashcard Generation**: Create spaced repetition flashcards
8. **Mind Map Generation**: Visual concept mapping
9. **Citation Management**: Export citations in various formats
10. **Multi-Language Support**: Full internationalization

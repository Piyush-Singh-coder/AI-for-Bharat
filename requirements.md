# Requirements Document

## Introduction

The AI Study Buddy is an educational platform that helps students learn more effectively through AI-powered features. The system processes various types of study materials (PDFs, images, audio files, YouTube videos) and provides intelligent features including RAG-powered Q&A, quiz generation, summaries, sample paper generation, presentation creation, and interactive teacher mode with voice support.

## Glossary

- **System**: The AI Study Buddy application (backend API and frontend interface)
- **RAG**: Retrieval Augmented Generation - a technique combining document retrieval with LLM generation
- **Session**: A study session containing uploaded materials and their vector embeddings
- **Vector_Store**: PostgreSQL database with pgvector extension storing document embeddings
- **LLM**: Large Language Model (AWS Bedrock Nova Pro)
- **Embedding_Model**: AWS Bedrock Titan Embeddings model
- **Document**: Any uploaded study material (PDF, image, audio, YouTube video)
- **Chunk**: A segment of processed document text stored in the vector store
- **Quiz**: A set of multiple-choice questions generated from study materials
- **Sample_Paper**: An exam paper generated based on previous year question patterns
- **Teacher_Mode**: Interactive AI tutor providing detailed explanations with analogies
- **TTS**: Text-to-Speech conversion
- **STT**: Speech-to-Text transcription

## Requirements

### Requirement 1: Session Management

**User Story:** As a student, I want to create and manage study sessions, so that I can organize my study materials by topic or subject.

#### Acceptance Criteria

1. WHEN a user requests session creation, THE System SHALL generate a unique session identifier
2. WHEN a session is created, THE System SHALL return the session identifier to the user
3. WHEN a user requests session deletion, THE System SHALL remove all associated document chunks from the Vector_Store
4. WHEN a session is deleted, THE System SHALL return the count of removed document chunks

### Requirement 2: Document Upload and Processing

**User Story:** As a student, I want to upload various types of study materials, so that I can use AI features on my course content.

#### Acceptance Criteria

1. WHEN a user uploads a PDF file, THE System SHALL extract text with page numbers and store it in the Vector_Store
2. WHEN a user uploads an image file, THE System SHALL use vision AI to extract text and descriptions
3. WHEN a user uploads an audio file, THE System SHALL transcribe it to text using STT
4. WHEN a user provides a YouTube URL, THE System SHALL download audio, transcribe it, and extract metadata
5. WHEN files are uploaded, THE System SHALL process them in the background and return immediately
6. WHEN processing completes, THE System SHALL split documents into chunks and generate embeddings
7. WHEN a document is processed, THE System SHALL associate all chunks with the session identifier
8. IF an unsupported file type is uploaded, THEN THE System SHALL skip it and log a message

### Requirement 3: Document Parsing and Serialization

**User Story:** As a developer, I want reliable document processing, so that text extraction is consistent and verifiable.

#### Acceptance Criteria

1. WHEN parsing PDF documents, THE System SHALL validate extraction against the PDF structure
2. WHEN processing images with vision AI, THE System SHALL validate the response format
3. WHEN transcribing audio, THE System SHALL validate the transcription output format
4. WHEN storing document chunks, THE System SHALL serialize metadata as JSON
5. WHEN retrieving document chunks, THE System SHALL deserialize metadata from JSON

### Requirement 4: RAG-Powered Chat

**User Story:** As a student, I want to ask questions about my study materials, so that I can get accurate answers based on my uploaded content.

#### Acceptance Criteria

1. WHEN a user submits a query, THE System SHALL retrieve relevant document chunks from the Vector_Store
2. WHEN relevant chunks are found, THE System SHALL use them as context for LLM generation
3. WHEN generating a response, THE System SHALL include source citations with page numbers
4. WHEN no relevant chunks are found, THE System SHALL inform the user to upload materials
5. WHEN answering questions, THE System SHALL base responses only on retrieved context
6. WHEN multiple documents contain relevant information, THE System SHALL aggregate context from all sources

### Requirement 5: Quiz Generation

**User Story:** As a student, I want to generate practice quizzes from my study materials, so that I can test my understanding.

#### Acceptance Criteria

1. WHEN a user requests quiz generation, THE System SHALL retrieve relevant context from the Vector_Store
2. WHEN generating questions, THE System SHALL create multiple-choice questions with 4 options
3. WHEN a difficulty level is specified, THE System SHALL adjust question complexity accordingly
4. WHEN insufficient content exists, THE System SHALL limit question count and warn the user
5. WHEN questions are generated, THE System SHALL include the correct answer for each question
6. WHEN questions are generated, THE System SHALL tag each with a topic label
7. IF the requested number of questions exceeds available content, THEN THE System SHALL generate the maximum possible and notify the user

### Requirement 6: Quiz Analysis and Weak Spot Detection

**User Story:** As a student, I want to analyze my quiz performance, so that I can identify topics I need to review.

#### Acceptance Criteria

1. WHEN a user submits quiz answers, THE System SHALL compare them with correct answers
2. WHEN incorrect answers are identified, THE System SHALL extract the associated topics
3. WHEN analysis is complete, THE System SHALL return a score and list of weak topics
4. WHEN weak spots are identified, THE System SHALL generate personalized study recommendations
5. IF all answers are correct, THEN THE System SHALL provide encouraging feedback

### Requirement 7: Summary Generation

**User Story:** As a student, I want to generate summaries of my study materials, so that I can quickly review key concepts.

#### Acceptance Criteria

1. WHEN a user requests a summary, THE System SHALL retrieve relevant document chunks
2. WHEN summary type is "brief", THE System SHALL generate a 300-word overview
3. WHEN summary type is "detailed", THE System SHALL generate a comprehensive study guide
4. WHEN a source filter is specified, THE System SHALL retrieve chunks only from that source
5. WHEN generating detailed summaries, THE System SHALL include definitions, key terms, and important facts
6. WHEN generating summaries, THE System SHALL structure output with headings and bullet points

### Requirement 8: Sample Paper Generation from Previous Year Questions

**User Story:** As a student, I want to generate practice papers based on previous exam patterns, so that I can prepare for upcoming exams.

#### Acceptance Criteria

1. WHEN a user uploads a previous year question paper, THE System SHALL analyze its structure and pattern
2. WHEN analyzing patterns, THE System SHALL extract section types, question counts, and marks distribution
3. WHEN generating a sample paper, THE System SHALL follow the extracted pattern structure
4. WHEN creating questions, THE System SHALL base content on the session's study materials
5. WHEN the paper is generated, THE System SHALL return it in JSON format
6. WHEN a user requests download, THE System SHALL convert the paper to DOCX format

### Requirement 9: Presentation Generation

**User Story:** As a student, I want to generate PowerPoint presentations from my study materials, so that I can create visual study aids.

#### Acceptance Criteria

1. WHEN a user requests slide generation, THE System SHALL retrieve relevant context for the topic
2. WHEN generating slides, THE System SHALL create the specified number of slides
3. WHEN creating each slide, THE System SHALL include a title, 3-5 bullet points, and speaker notes
4. WHEN slides are generated, THE System SHALL apply professional styling and formatting
5. WHEN the presentation is complete, THE System SHALL return it as a downloadable PPTX file

### Requirement 10: Teacher Mode with Voice Interaction

**User Story:** As a student, I want to interact with an AI teacher using voice or text, so that I can get detailed explanations with examples.

#### Acceptance Criteria

1. WHEN a user submits audio input, THE System SHALL transcribe it to text using STT
2. WHEN a user submits text input, THE System SHALL process it directly
3. WHEN generating teacher responses, THE System SHALL include analogies and real-world examples
4. WHEN explaining concepts, THE System SHALL break down complex ideas into simple steps
5. WHEN a language is specified, THE System SHALL generate responses in that language
6. WHEN a response is generated, THE System SHALL convert it to audio using TTS
7. WHEN returning audio, THE System SHALL include both audio data and text transcripts

### Requirement 11: Vector Search and Retrieval

**User Story:** As a developer, I want efficient vector similarity search, so that the system can quickly retrieve relevant document chunks.

#### Acceptance Criteria

1. WHEN documents are added, THE System SHALL generate embeddings using the Embedding_Model
2. WHEN embeddings are stored, THE System SHALL associate them with session identifiers
3. WHEN a query is received, THE System SHALL generate a query embedding
4. WHEN searching, THE System SHALL use cosine similarity to find relevant chunks
5. WHEN filtering by session, THE System SHALL return only chunks from that session
6. WHEN filtering by source, THE System SHALL return only chunks from that document
7. WHEN retrieving chunks, THE System SHALL return the top K most similar results

### Requirement 12: Error Handling and Graceful Degradation

**User Story:** As a user, I want the system to handle errors gracefully, so that I receive helpful feedback when issues occur.

#### Acceptance Criteria

1. IF PDF extraction fails, THEN THE System SHALL return an error message with details
2. IF image processing fails, THEN THE System SHALL return an error message
3. IF audio transcription fails with AWS, THEN THE System SHALL fall back to OpenAI Whisper
4. IF YouTube download fails, THEN THE System SHALL return a descriptive error
5. IF TTS generation fails, THEN THE System SHALL return the text response without audio
6. IF quiz generation fails to parse JSON, THEN THE System SHALL return an error and suggest retry
7. IF no documents exist in a session, THEN THE System SHALL inform the user to upload materials first

### Requirement 13: Background Processing

**User Story:** As a user, I want file uploads to complete quickly, so that I can start using features without waiting for processing.

#### Acceptance Criteria

1. WHEN files are uploaded, THE System SHALL return a response immediately
2. WHEN processing begins, THE System SHALL execute document processing in the background
3. WHEN background processing completes, THE System SHALL log the number of processed files
4. WHEN processing fails for a file, THE System SHALL log the error and continue with remaining files

### Requirement 14: Multi-Model AI Integration

**User Story:** As a developer, I want to use appropriate AI models for different tasks, so that the system delivers optimal performance.

#### Acceptance Criteria

1. WHEN generating text responses, THE System SHALL use AWS Bedrock Nova Pro
2. WHEN generating embeddings, THE System SHALL use AWS Bedrock Titan Embeddings
3. WHEN processing images, THE System SHALL use AWS Bedrock Nova Pro with vision capabilities
4. WHEN transcribing audio, THE System SHALL use AWS Transcribe with OpenAI Whisper fallback
5. WHEN generating speech, THE System SHALL use OpenAI TTS
6. WHEN models are invoked, THE System SHALL handle rate limits and errors appropriately

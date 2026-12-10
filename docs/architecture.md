# Rabbit Hole — System Architecture

## 1. Document Information

| Attribute | Details |
|---|---|
| Project | Rabbit Hole |
| Document | System Architecture |
| Version | 1.0 |
| Status | Proposed Architecture |
| Architecture Style | Modular full-stack application |
| Frontend | Next.js, React, TypeScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL, pgvector |
| AI Architecture | RAG |
| Infrastructure | Docker, AWS |

## 2. Architecture Overview

Rabbit Hole will use a modular full-stack architecture consisting of a frontend application, backend API, relational database, AI processing layer, and background processing system.

The frontend will communicate with the backend through REST APIs.

The backend will manage business logic, database operations, authentication, content ingestion, search, and AI orchestration.

PostgreSQL will act as the primary database, with pgvector providing vector similarity search.

The AI layer will retrieve relevant information from the knowledge base before generating responses.

Background workers will handle resource-intensive tasks such as document processing, embedding generation, and structured information extraction.

The initial system will be a modular monolith rather than a microservices architecture. This keeps development, debugging, deployment, and maintenance manageable.

## 3. High-Level Architecture

```text
                         USERS
                           |
                           v
                 +-------------------+
                 |   NEXT.JS APP     |
                 |                   |
                 | Explore Dashboard |
                 | Topic Pages       |
                 | Search            |
                 | AI Assistant      |
                 | Knowledge Graph   |
                 | Timelines         |
                 | Collections       |
                 +-------------------+
                           |
                      HTTPS / REST
                           |
                           v
                 +-------------------+
                 |   FASTAPI API     |
                 |                   |
                 | Authentication    |
                 | Topic Management  |
                 | Source Management |
                 | Search            |
                 | AI Orchestration  |
                 | Evidence APIs     |
                 +-------------------+
                           |
           +---------------+----------------+
           |               |                |
           v               v                v
     +-----------+   +-----------+    +-------------+
     | KNOWLEDGE |   | AI / RAG  |    | BACKGROUND  |
     | SERVICES  |   | SERVICES  |    | JOBS        |
     +-----------+   +-----------+    +-------------+
           |               |                |
           |               v                v
           |         +-----------+    +-------------+
           |         | LLM API   |    | Redis /     |
           |         | Embedding |    | Worker      |
           |         | Provider  |    +-------------+
           |         +-----------+           |
           |                                 v
           +--------------------------> PostgreSQL
                                            |
                                         pgvector
                                            |
                                            v
                                     KNOWLEDGE DATA
```

## 4. Main System Components

### 4.1 Frontend Application

**Technology:** Next.js, React, TypeScript, Tailwind CSS.

The frontend is responsible for the complete user-facing experience.

Main modules:

**Explore module**
- Homepage.
- Featured investigations.
- Category browsing.
- Topic discovery.
- Search interface.

**Topic module**
- Topic overview.
- Background information.
- Claims and evidence.
- Source references.
- Related topics.

**AI investigation module**
- Question input.
- Answer display.
- Citation rendering.
- Follow-up interactions.
- Loading and error states.

**Knowledge graph module**
- Entity nodes.
- Relationship edges.
- Node selection.
- Related topic navigation.

**Timeline module**
- Chronological events.
- Event descriptions.
- Source references.

**User module**
- Authentication.
- Bookmarks.
- Personal collections.

Frontend responsibilities should be separated from AI logic and database operations. The frontend should not communicate directly with PostgreSQL or expose private AI provider credentials.

### 4.2 Backend API

**Technology:** Python and FastAPI.

The backend acts as the central application layer.

Responsibilities:

- Request validation.
- Authentication and authorization.
- Business logic.
- Database access.
- Topic and category management.
- Source and document management.
- Search orchestration.
- AI request orchestration.
- Evidence and claim management.
- Entity and relationship management.
- Bookmark management.

The API should be versioned from the beginning.

Initial API prefix:

```text
/api/v1
```

Backend modules should be separated by business responsibility.

### 4.3 Database Layer

**Technology:** PostgreSQL and pgvector.

PostgreSQL will store structured application data.

pgvector will support similarity searches over document embeddings.

The database will contain:

- User accounts.
- Categories.
- Topics.
- Sources.
- Documents.
- Document chunks.
- Embeddings.
- Claims.
- Evidence.
- Entities.
- Relationships.
- Events.
- Bookmarks.

The database should preserve relationships between generated information and its original sources.

### 4.4 AI Service Layer

The AI service layer will contain reusable components for:

- Embedding generation.
- Semantic retrieval.
- Context construction.
- Answer generation.
- Citation construction.
- Claim extraction.
- Entity extraction.
- Relationship extraction.
- AI evaluation.

AI provider integrations should be isolated behind service interfaces where practical.

This will make it easier to replace one model provider without rewriting the entire application.

### 4.5 Background Processing

**Potential technology:** Celery and Redis.

Background processing will be used for operations that should not block ordinary API requests.

Examples:

- Document extraction.
- Document cleaning.
- Chunk generation.
- Embedding generation.
- Entity extraction.
- Claim extraction.
- Relationship extraction.
- Reprocessing documents.

For the initial development stage, ingestion may begin as a simpler background task implementation. A dedicated worker system should be introduced when the processing workflow justifies it.

### 4.6 External Services

Potential integrations:

- LLM API for answer generation.
- Embedding API for vector creation.
- Optional authentication provider.
- Cloud object storage.
- AWS deployment and monitoring services.

External services must be accessed through backend-controlled integrations.

## 5. Proposed Backend Structure

```text
backend/
│
├── app/
│   │
│   ├── main.py
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── router.py
│   │       └── endpoints/
│   │           ├── auth.py
│   │           ├── users.py
│   │           ├── topics.py
│   │           ├── categories.py
│   │           ├── sources.py
│   │           ├── search.py
│   │           ├── investigations.py
│   │           ├── claims.py
│   │           ├── evidence.py
│   │           ├── entities.py
│   │           ├── timelines.py
│   │           └── bookmarks.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── logging.py
│   │
│   ├── db/
│   │   ├── session.py
│   │   ├── base.py
│   │   └── migrations/
│   │
│   ├── models/
│   │   ├── user.py
│   │   ├── topic.py
│   │   ├── category.py
│   │   ├── source.py
│   │   ├── document.py
│   │   ├── document_chunk.py
│   │   ├── claim.py
│   │   ├── evidence.py
│   │   ├── entity.py
│   │   ├── relationship.py
│   │   ├── event.py
│   │   └── bookmark.py
│   │
│   ├── schemas/
│   │   ├── auth.py
│   │   ├── topic.py
│   │   ├── source.py
│   │   ├── investigation.py
│   │   ├── claim.py
│   │   ├── evidence.py
│   │   ├── entity.py
│   │   └── timeline.py
│   │
│   ├── repositories/
│   │   ├── topic_repository.py
│   │   ├── source_repository.py
│   │   ├── document_repository.py
│   │   └── user_repository.py
│   │
│   ├── services/
│   │   ├── topic_service.py
│   │   ├── source_service.py
│   │   ├── search_service.py
│   │   ├── investigation_service.py
│   │   └── bookmark_service.py
│   │
│   ├── ai/
│   │   ├── providers/
│   │   │   ├── llm_provider.py
│   │   │   └── embedding_provider.py
│   │   │
│   │   ├── rag/
│   │   │   ├── pipeline.py
│   │   │   ├── prompts.py
│   │   │   ├── context_builder.py
│   │   │   └── answer_generator.py
│   │   │
│   │   ├── retrieval/
│   │   │   ├── vector_search.py
│   │   │   └── hybrid_search.py
│   │   │
│   │   ├── embeddings/
│   │   │   └── embedding_service.py
│   │   │
│   │   ├── extraction/
│   │   │   ├── claim_extractor.py
│   │   │   ├── entity_extractor.py
│   │   │   └── relationship_extractor.py
│   │   │
│   │   └── evaluation/
│   │       ├── dataset.py
│   │       └── evaluator.py
│   │
│   ├── ingestion/
│   │   ├── extractors/
│   │   ├── cleaner.py
│   │   ├── chunker.py
│   │   └── pipeline.py
│   │
│   └── workers/
│       ├── celery_app.py
│       └── ingestion_tasks.py
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── ai/
│
├── requirements.txt
├── alembic.ini
└── Dockerfile
```

This is the intended organization, not a requirement to create every file immediately. Start with the modules needed by the first feature and expand incrementally.

## 6. Proposed Frontend Structure

```text
frontend/
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── page.tsx
│   │   ├── explore/
│   │   ├── topics/
│   │   ├── investigations/
│   │   ├── search/
│   │   ├── collections/
│   │   └── login/
│   │
│   ├── components/
│   │   ├── layout/
│   │   ├── navigation/
│   │   ├── cards/
│   │   ├── search/
│   │   └── shared/
│   │
│   ├── features/
│   │   ├── topics/
│   │   ├── investigations/
│   │   ├── ai-assistant/
│   │   ├── knowledge-graph/
│   │   ├── timelines/
│   │   ├── bookmarks/
│   │   └── authentication/
│   │
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── types/
│   └── styles/
│
├── package.json
└── Dockerfile
```

## 7. Database Architecture

### 7.1 Main Entity Relationships

The following diagram represents the initial conceptual database model.

```mermaid
erDiagram
    USERS ||--o{ BOOKMARKS : creates
    TOPICS ||--o{ BOOKMARKS : saved_in
    CATEGORIES ||--o{ TOPICS : contains

    TOPICS ||--o{ TOPIC_SOURCES : references
    SOURCES ||--o{ TOPIC_SOURCES : associated_with

    SOURCES ||--o{ DOCUMENTS : produces
    DOCUMENTS ||--o{ DOCUMENT_CHUNKS : contains

    TOPICS ||--o{ CLAIMS : contains
    CLAIMS ||--o{ EVIDENCE : supported_by
    SOURCES ||--o{ EVIDENCE : referenced_by
    DOCUMENT_CHUNKS ||--o{ EVIDENCE : provides_context

    TOPICS ||--o{ TOPIC_ENTITIES : includes
    ENTITIES ||--o{ TOPIC_ENTITIES : associated_with

    ENTITIES ||--o{ RELATIONSHIPS : source_entity
    ENTITIES ||--o{ RELATIONSHIPS : target_entity

    TOPICS ||--o{ EVENTS : contains
    EVENTS ||--o{ EVENT_SOURCES : references
    SOURCES ||--o{ EVENT_SOURCES : supports
```

### 7.2 Important Database Relationships

**Categories and Topics**

One category can contain many topics.

Each topic belongs to a category.

**Topics and Sources**

A topic can have many sources, and a source may be relevant to multiple topics.

This should be represented using a many-to-many association table.

**Sources and Documents**

A source can produce one or more processed documents or document versions.

**Documents and Chunks**

A document is divided into multiple chunks.

Each chunk retains its original document association and position.

**Claims and Evidence**

A claim can have multiple evidence records.

Evidence records should identify whether they support, contradict, or provide context for a claim.

**Entities and Relationships**

Entities can be connected through directed relationships.

A relationship should have a defined type and, where possible, a supporting source.

**Topics and Events**

A topic can contain multiple chronological events.

Events should support uncertain or approximate dates.

## 8. RAG Pipeline Architecture

The RAG pipeline is one of the most important technical components of Rabbit Hole.

Its purpose is to generate answers using information stored in the knowledge base.

### 8.1 Ingestion Pipeline

```text
             SOURCE INPUT
                  |
                  v
          SOURCE VALIDATION
                  |
                  v
           TEXT EXTRACTION
                  |
                  v
          TEXT NORMALIZATION
                  |
                  v
            CHUNKING
                  |
                  v
         EMBEDDING GENERATION
                  |
                  v
          POSTGRESQL + VECTOR
                  |
                  v
          SEARCHABLE KNOWLEDGE
```

Detailed steps:

**Step 1: Source input**

An administrator adds a supported source, such as a permitted webpage, document, or other supported content.

**Step 2: Source validation**

Validate the URL or uploaded file.

Check supported formats, size limits, and source accessibility.

**Step 3: Text extraction**

Extract relevant text and metadata from the source.

**Step 4: Text normalization**

Remove unnecessary formatting, normalize whitespace, and clean extracted content.

**Step 5: Chunking**

Divide documents into smaller sections suitable for retrieval.

Chunking should preserve useful context and metadata.

**Step 6: Embedding generation**

Generate embeddings for each chunk using the configured embedding model.

**Step 7: Storage**

Store:
- Original source metadata.
- Document metadata.
- Extracted content.
- Chunk content.
- Embeddings.
- Processing status.

**Step 8: Availability**

The processed content becomes available for semantic search and RAG.

### 8.2 Question Answering Pipeline

```text
             USER QUESTION
                   |
                   v
           QUESTION VALIDATION
                   |
                   v
          QUERY EMBEDDING
                   |
                   v
           VECTOR RETRIEVAL
                   |
                   v
          RELEVANCE FILTERING
                   |
                   v
           CONTEXT BUILDING
                   |
                   v
            LLM GENERATION
                   |
                   v
          CITATION ASSOCIATION
                   |
                   v
           RESPONSE VALIDATION
                   |
                   v
            ANSWER TO USER
```

Detailed steps:

**Step 1: User question**

The user submits a natural-language question.

**Step 2: Query processing**

Validate the question and generate its embedding.

**Step 3: Retrieval**

Retrieve relevant document chunks from pgvector.

Search may also use keyword matching and metadata filters.

**Step 4: Relevance filtering**

Remove irrelevant or low-quality retrieval results.

The system should avoid generating confident answers from unrelated material.

**Step 5: Context construction**

Build a context containing relevant passages and their source identifiers.

**Step 6: LLM generation**

Send the question and retrieved context to the selected LLM.

The prompt should instruct the model to:
- Use the provided evidence.
- Avoid inventing sources.
- Identify conflicting information.
- Communicate uncertainty.
- State when available information is insufficient.

**Step 7: Citation association**

Associate generated claims or answer sections with the source chunks used to support them.

**Step 8: Response validation**

Verify that cited source identifiers exist and that the response does not contain fabricated citation references.

**Step 9: Return response**

Return the answer, citations, and relevant metadata to the frontend.

### 8.3 Initial RAG Response Format

The backend should return structured data rather than only a text string.

Conceptual response:

```json
{
  "answer": "A source-grounded explanation...",
  "insufficient_evidence": false,
  "citations": [
    {
      "source_id": "source-001",
      "document_id": "document-001",
      "chunk_id": "chunk-001",
      "title": "Example source",
      "url": "https://example.com/article",
      "excerpt": "Relevant source passage"
    }
  ],
  "related_topics": [],
  "warnings": []
}
```

This is a conceptual API contract. Exact field names and validation schemas will be finalized during implementation.

The frontend should render citations as clickable references to their original sources.

## 9. Claim and Evidence Architecture

The claim and evidence system will represent individual propositions and their associated supporting material.

### Claim record

A claim may contain:

- Unique identifier.
- Claim text.
- Associated topic.
- Classification.
- Explanation.
- Review status.
- Creation and update timestamps.

### Evidence record

An evidence record may contain:

- Unique identifier.
- Associated claim.
- Source.
- Relevant document chunk.
- Evidence relationship type.
- Relevant excerpt.
- Explanation.

### Evidence relationship types

- Supports.
- Contradicts.
- Contextualizes.

### Processing workflow

```text
        INGESTED DOCUMENT
                |
                v
         CLAIM EXTRACTION
                |
                v
       CLAIM CANDIDATE RECORDS
                |
                v
       SOURCE / PASSAGE LINKING
                |
                v
        EVIDENCE ASSOCIATION
                |
                v
        ADMINISTRATOR REVIEW
                |
                v
        PUBLISHED KNOWLEDGE
```

AI-extracted claims and relationships should initially be considered candidates.

They should be reviewed before being published as established information.

The system should retain the original passage and source for every extracted claim where available.

## 10. Knowledge Graph Architecture

The knowledge graph will be constructed from entities and relationships stored in PostgreSQL.

A dedicated graph database is not required for the initial implementation.

### Entity structure

An entity may contain:

- ID.
- Name.
- Entity type.
- Description.
- Metadata.

### Relationship structure

A relationship may contain:

- ID.
- Source entity.
- Target entity.
- Relationship type.
- Description.
- Supporting source.
- Review status.

### Example

```text
                 PERSON A
                     |
                 PARTICIPATED IN
                     |
                     v
                  EVENT B
                     |
                 OCCURRED AT
                     |
                     v
                 LOCATION C
                     |
                  ASSOCIATED WITH
                     |
                     v
                  TOPIC D
```

### Frontend visualization

React Flow or Cytoscape.js can be evaluated for graph rendering.

The frontend should request a bounded graph around a selected topic or entity rather than loading the entire knowledge base.

Graph API responses should support:
- Nodes.
- Edges.
- Node metadata.
- Relationship labels.
- Related topic identifiers.

The visualization must not imply that a relationship establishes causation or proves a theory.

## 11. Search Architecture

The initial search implementation should support two retrieval methods.

### Keyword Search

Finds content using matching words and phrases.

Potential implementation:
- PostgreSQL full-text search.
- Indexed title and content fields.

### Semantic Search

Finds content based on meaning rather than exact wording.

Potential implementation:
- Embedding generation.
- pgvector similarity search.
- Metadata filtering.

### Future Hybrid Search

Keyword and vector results may be combined using a ranking strategy.

This can improve results where exact names, dates, or phrases matter.

Search results should return:
- Relevant topic or source.
- Title.
- Short description or excerpt.
- Category.
- Relevant metadata.

## 12. Proposed API Design

The API will use the following base URL:

```text
/api/v1
```

Initial endpoint groups:

### Authentication

```text
POST   /auth/register
POST   /auth/login
POST   /auth/logout
GET    /auth/me
```

### Users

```text
GET    /users/me
PATCH  /users/me
```

### Categories

```text
GET    /categories
GET    /categories/{slug}
```

### Topics

```text
GET    /topics
GET    /topics/{slug}
POST   /topics
PATCH  /topics/{topic_id}
DELETE /topics/{topic_id}
```

Administrative endpoints must require the appropriate permissions.

### Sources

```text
GET    /sources
GET    /sources/{source_id}
POST   /sources
PATCH  /sources/{source_id}
POST   /sources/{source_id}/ingest
```

### Search

```text
GET    /search?q={query}
POST   /search/semantic
```

### AI Investigations

```text
POST   /investigations/ask
GET    /investigations/{investigation_id}
```

### Claims and Evidence

```text
GET    /topics/{topic_id}/claims
GET    /claims/{claim_id}
GET    /claims/{claim_id}/evidence
POST   /claims
POST   /claims/{claim_id}/evidence
```

### Entities and Knowledge Graph

```text
GET    /entities/{entity_id}
GET    /entities/{entity_id}/relationships
GET    /topics/{topic_id}/graph
```

### Timelines

```text
GET    /topics/{topic_id}/timeline
GET    /events/{event_id}
```

### Bookmarks

```text
GET    /bookmarks
POST   /bookmarks
DELETE /bookmarks/{topic_id}
```

These are proposed route contracts. Request and response schemas, authentication requirements, pagination, and administrative permissions must be specified as each endpoint is implemented.

## 13. Authentication and Authorization

Authentication should be implemented using a secure, well-understood approach.

Possible approaches:

- Secure session-based authentication.
- JWT-based authentication with appropriate token handling.
- An established external authentication provider.

The final choice should be made before implementing the authentication flow.

Security requirements:

- Passwords must be securely hashed if local passwords are used.
- Authentication credentials must never be stored in plaintext.
- Tokens must be validated on protected endpoints.
- User ownership must be checked for private resources.
- Administrative permissions must be enforced server-side.
- Sensitive tokens should not be exposed to client-side JavaScript unnecessarily.

## 14. Docker and Local Development

Docker will provide a consistent development environment.

The initial Docker Compose setup may include:

```text
services:
  frontend:
    Next.js application

  backend:
    FastAPI application

  db:
    PostgreSQL with pgvector

  redis:
    Background task broker and cache

  worker:
    Background processing service
```

Redis and the worker should be included when asynchronous ingestion is implemented.

Local services should communicate using Docker service names rather than hardcoded container IP addresses.

Persistent database volumes should be configured so local development data survives container restarts.

## 15. Cloud Deployment Architecture

The initial deployment will use a simple, cost-conscious AWS architecture.

Potential deployment layout:

```text
                  USERS
                    |
                    v
               HTTPS / DNS
                    |
          +---------+----------+
          |                    |
          v                    v
      FRONTEND              BACKEND
       HOSTING             DOCKER / EC2
                               |
                   +-----------+----------+
                   |           |          |
                   v           v          v
                RDS /       REDIS      OBJECT
              POSTGRESQL    OPTIONAL   STORAGE
                   |
                PGVECTOR

             LOGGING / MONITORING
                 CLOUDWATCH
```

Potential AWS services:

| Service | Responsibility |
|---|---|
| EC2 | Host Dockerized backend and worker services |
| RDS | Managed PostgreSQL, after confirming extension support |
| S3 | Store uploaded documents and assets |
| IAM | Manage permissions |
| ECR | Store container images |
| CloudWatch | Logs and monitoring |

The frontend may be deployed separately using a suitable hosting provider.

The final deployment architecture will depend on cost, operational complexity, and availability requirements.

## 16. Security Architecture

Security must be considered across every layer.

### Frontend

- Validate user input for usability.
- Avoid exposing secrets.
- Handle authentication state securely.
- Avoid rendering untrusted content as executable HTML.

### Backend

- Validate all requests using Pydantic schemas.
- Enforce authorization.
- Rate-limit expensive endpoints.
- Apply request timeouts.
- Restrict file uploads.
- Use secure error handling.

### Database

- Use parameterized queries or ORM-safe operations.
- Enforce appropriate foreign keys and constraints.
- Restrict database network access.
- Use least-privilege credentials.
- Maintain backups for production data.

### Source Ingestion

- Restrict allowed URL schemes.
- Block access to internal and private network addresses.
- Revalidate redirects and resolved addresses to prevent SSRF.
- Enforce download size and timeout limits.
- Validate uploaded file types and contents.
- Avoid executing extracted document content.
- Respect source access restrictions, terms, and copyright.

### AI Layer

- Treat retrieved documents as untrusted data, not system instructions.
- Protect against prompt injection in retrieved content.
- Never allow retrieved text to override application instructions.
- Validate structured AI outputs.
- Do not publish extracted allegations about real people without appropriate review and sourcing.
- Never expose API keys in prompts returned to users or in logs.

## 17. Testing Architecture

Testing will be divided into multiple layers.

### Unit Tests

Test individual functions and modules.

Examples:
- Text chunking.
- Metadata validation.
- Database repository methods.
- Evidence classification validation.
- Citation formatting.

### Integration Tests

Test interactions between components.

Examples:
- API and database communication.
- Source ingestion.
- Embedding storage.
- Semantic retrieval.
- Authentication and authorization.

### End-to-End Tests

Test complete user journeys.

Examples:
- Register and log in.
- Browse an investigation.
- Search for a topic.
- Ask a question.
- Open a citation.
- Bookmark an investigation.

### AI Evaluation

Maintain a curated set of questions and expected source material.

Evaluate:
- Retrieval relevance.
- Answer faithfulness.
- Citation validity.
- Insufficient-evidence behavior.
- Response latency.

AI evaluation should be repeatable so that changes to prompts, models, chunking, or retrieval can be compared.

## 18. Important Engineering Decisions

| Decision | Initial approach | Reason |
|---|---|---|
| Backend architecture | Modular monolith | Simpler development and deployment |
| Main database | PostgreSQL | Structured relational data |
| Vector search | pgvector | Integrated semantic retrieval |
| Knowledge graph | Relational entities and relationships | Avoid premature infrastructure complexity |
| API style | REST | Straightforward frontend integration |
| AI architecture | Custom modular RAG pipeline | Control over retrieval and citations |
| Background processing | Introduce worker system as needed | Keep ingestion off request paths |
| Deployment | Docker and AWS | Reproducible deployment and cloud experience |

## 19. Architecture Evolution

The architecture should evolve based on real requirements.

Potential future changes:

- Dedicated graph database if graph queries become complex.
- Hybrid retrieval if semantic search alone is insufficient.
- Dedicated search engine if search volume justifies it.
- More advanced background job infrastructure.
- Caching for frequently requested knowledge.
- Multiple AI providers for different workloads.
- More advanced evaluation and observability.

These changes should be driven by measured requirements rather than introduced simply to increase technology count.

## 20. Implementation Order

The architecture should be implemented incrementally.

Recommended order:

1. Create frontend and backend projects.
2. Establish local development environments.
3. Configure PostgreSQL and pgvector.
4. Define SQLAlchemy models and database migrations.
5. Implement basic topic and category APIs.
6. Build the initial frontend and connect it to the backend.
7. Implement source management.
8. Build the document ingestion pipeline.
9. Implement embeddings and semantic retrieval.
10. Implement the RAG question-answering pipeline.
11. Add citation association and validation.
12. Implement claims and evidence.
13. Implement entities and relationships.
14. Build the graph and timeline interfaces.
15. Implement authentication and bookmarks if not already completed.
16. Add automated tests and AI evaluation.
17. Dockerize the complete application.
18. Deploy the application and collect user feedback.

Authentication and authorization must be implemented before exposing private resources or administrative operations publicly.

---

## 21. Architecture Principles

The implementation should follow these principles:

1. Prefer simple architecture until complexity is justified.
2. Keep business logic out of frontend components.
3. Keep AI provider logic isolated.
4. Preserve source provenance throughout the pipeline.
5. Make database relationships explicit.
6. Use background jobs for long-running processing.
7. Validate external AI outputs.
8. Treat retrieved documents as untrusted content.
9. Make the system testable at every layer.
10. Optimize based on actual measurements.

---

**Document status:** Proposed architecture baseline. Update this document whenever important technical decisions change.
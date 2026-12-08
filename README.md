# 🕳️ Rabbit Hole

### An AI-Powered Knowledge Exploration Platform

> **Explore the stories. Investigate the evidence. Discover the connections.**

Rabbit Hole is an AI-powered knowledge exploration platform designed for curious minds. It brings together mysteries, conspiracy theories, internet phenomena, historical events, science, entertainment, and pop culture in one interactive knowledge ecosystem.

Instead of simply providing AI-generated answers, Rabbit Hole aims to help users investigate topics, understand different perspectives, examine supporting and contradicting evidence, follow timelines, and discover connections between seemingly unrelated subjects.

The goal is to transform ordinary browsing and searching into an interactive journey of discovery.

**Project status:** Planning and initial development  
**Project type:** Full-stack AI application  
**Primary focus:** AI, RAG, knowledge graphs, information retrieval, and cloud engineering

---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [The Problem](#-the-problem)
3. [Our Vision](#-our-vision)
4. [Core Categories](#-core-categories)
5. [Core Features](#-core-features)
6. [How Rabbit Hole Works](#-how-rabbit-hole-works)
7. [AI and Knowledge Engine](#-ai-and-knowledge-engine)
8. [Technology Stack](#-technology-stack)
9. [System Architecture](#-system-architecture)
10. [Database Design](#-database-design)
11. [User Experience and Application Flow](#-user-experience-and-application-flow)
12. [Development Roadmap](#-development-roadmap)
13. [Project Structure](#-proposed-project-structure)
14. [Getting Started](#-getting-started)
15. [Environment Variables](#-environment-variables)
16. [Testing and Evaluation](#-testing-and-evaluation)
17. [Deployment Strategy](#-deployment-strategy)
18. [Future Possibilities](#-future-possibilities)
19. [Development Principles](#-development-principles)
20. [Project Goals](#-project-goals)

---

## 🌌 Project Overview

Rabbit Hole is envisioned as a centralized platform for exploring information and ideas through AI-assisted research.

The platform will allow users to explore topics such as:

- Famous conspiracy theories.
- Unsolved mysteries and unexplained events.
- Internet mysteries and digital folklore.
- Historical controversies.
- Scientific discoveries and unanswered questions.
- Hidden details and theories surrounding movies and television.
- Fictional universes, character connections, and fan theories.
- Pop-culture phenomena and internet trends.
- Unusual historical events and lesser-known stories.

A user should be able to enter a topic, explore a curated knowledge page, ask questions, investigate claims, examine sources, and follow related topics.

The experience should feel like entering a digital research archive combined with an interactive investigation platform.

### The central idea

Most search engines help users find information.

Most AI chatbots generate answers.

Rabbit Hole aims to connect the two experiences by providing an environment where users can:

1. Discover interesting topics.
2. Understand the background and context.
3. Ask questions about a topic.
4. Explore evidence and references.
5. Compare competing explanations.
6. Discover relationships between entities and events.
7. Continue exploring connected subjects.

The platform should encourage curiosity without confusing speculation with established facts.

---

## 🔍 The Problem

Information about mysteries, conspiracy theories, pop culture, and historical events is scattered across articles, websites, research papers, documentaries, forums, and videos.

Users often face several problems:

- Information is fragmented across different platforms.
- It is difficult to distinguish reliable information from speculation.
- AI chatbots can generate convincing but unsupported answers.
- Sources are not always presented clearly.
- Connections between different events, people, theories, and topics are difficult to discover.
- Researching an interesting topic can require visiting many different websites.
- There is no convenient way to organize an investigation and return to it later.

Rabbit Hole attempts to solve these problems through structured knowledge, source-grounded AI responses, and interactive exploration.

---

## 🎯 Our Vision

Build a platform that makes learning, researching, and exploring interesting topics engaging.

Rabbit Hole should not be another generic chatbot or a simple collection of articles.

It should become a connected knowledge ecosystem where every topic can lead to another discovery.

For example:

A user explores an internet mystery.

They discover:
- The original event.
- The people involved.
- The historical background.
- Different explanations.
- Evidence supporting or contradicting each explanation.
- Related internet phenomena.
- Other investigations connected to the subject.

The user can move between these connections without losing context.

**The experience should feel like falling down a rabbit hole of knowledge.**

---

## 🗂️ Core Categories

The initial platform will focus on a few major knowledge categories.

### 1. Conspiracies and Controversies

Explore popular conspiracy theories, their origins, historical context, major claims, available evidence, and criticisms.

Examples:
- Origins of famous conspiracy theories.
- Historical political controversies.
- Popular claims surrounding major events.
- How misinformation and conspiracy narratives spread.

The platform must clearly distinguish documented facts, disputed claims, and unsupported speculation.

### 2. Unsolved Mysteries

Explore unexplained events, historical mysteries, disappearances, strange occurrences, and unresolved questions.

Examples:
- Historical mysteries.
- Unexplained archaeological discoveries.
- Famous missing-person cases.
- Unresolved historical questions.
- Mysterious events and phenomena.

### 3. Internet Mysteries and Digital Culture

Explore unusual events, online communities, digital folklore, viral phenomena, and internet mysteries.

Examples:
- ARGs (Alternate Reality Games).
- Internet puzzles.
- Mysterious websites.
- Viral online phenomena.
- Digital legends and online communities.

### 4. History and Science

Explore interesting historical events, scientific discoveries, unanswered scientific questions, and lesser-known facts.

Examples:
- Unusual historical events.
- Scientific breakthroughs.
- Space and astronomy mysteries.
- Archaeological discoveries.
- Historical theories and debates.

### 5. Movies, Television, and Pop Culture

Explore fictional universes, fan theories, hidden details, character relationships, timelines, and connections between stories.

Examples:
- Movie fan theories.
- Connected cinematic universes.
- Hidden references and Easter eggs.
- Character timelines.
- Symbolism and interpretations.
- Connections between films, shows, and fictional worlds.

This category should provide a more entertaining side of the platform while using the same underlying knowledge and relationship engine.

---

## 🚀 Core Features

The following features define the intended product. They will be implemented progressively, beginning with the essential MVP.

### 1. Explore Dashboard

The main landing page will act as a discovery hub.

It should include:

- Featured investigations.
- Trending topics.
- Recently added topics.
- Popular categories.
- Recommended investigations.
- Related topics.
- Search functionality.

The interface should be visually engaging and make users want to explore.

### 2. Topic Exploration Pages

Every topic should have its own structured knowledge page.

A topic page may contain:

- Overview and introduction.
- Background and historical context.
- Important people and organizations.
- Key events.
- Major claims and theories.
- Supporting evidence.
- Contradicting evidence.
- Important sources and references.
- Related investigations.

The content should be organized and readable rather than presented as an enormous AI-generated response.

### 3. AI Investigation Assistant

Users should be able to ask natural-language questions about a topic.

Example questions:

- What originally started this mystery?
- What evidence supports this theory?
- Are there alternative explanations?
- What happened before and after this event?
- Which sources disagree with each other?
- How is this event connected to another investigation?

The AI assistant should:

- Understand the user's question.
- Retrieve relevant information from the knowledge base.
- Generate answers using retrieved sources.
- Include citations and source links.
- Distinguish facts from interpretations.
- Communicate uncertainty.
- Avoid presenting unsupported information as established truth.

The AI should be an investigation assistant, not an unquestionable authority.

### 4. Claim and Evidence System

One of the most important features of Rabbit Hole.

Instead of treating an entire theory as simply true or false, the platform will break investigations into individual claims.

Each claim can have:

- Claim description.
- Supporting evidence.
- Contradicting evidence.
- Related sources.
- Relevant dates.
- Evidence classification.
- Additional context.

Possible classifications:

| Classification | Meaning |
|---|---|
| Documented fact | Supported by reliable documentation |
| Supported claim | Has relevant supporting evidence |
| Disputed claim | Evidence or interpretations conflict |
| Unverified claim | Available evidence is insufficient |
| Speculation | An interpretation without sufficient supporting evidence |

These classifications describe the evidence currently available. They are not automatic guarantees of truth.

The platform should explain why a claim receives a particular classification.

### 5. Source and Reference Management

Every investigation should have traceable sources.

A source record may include:

- Title.
- Publisher or author.
- Original URL.
- Publication date.
- Source type.
- Relevant excerpts.
- Associated topic.
- Associated claims.
- Retrieval date.

Possible source types:

- Research papers.
- News articles.
- Historical documents.
- Books and publications.
- Official reports.
- Documentaries and interviews.
- Other credible online resources.

Source attribution is essential to the credibility of Rabbit Hole.

The AI should never invent citations or present a generated reference as a real source.

### 6. Interactive Knowledge Graph

Rabbit Hole should allow users to explore relationships between topics visually.

For example:

A particular event may connect to:
- A historical figure.
- A location.
- A related organization.
- A theory.
- Another event.
- A documentary.
- A related investigation.

Users should be able to click nodes and move between related topics.

Possible relationship types:

- Related to.
- Occurred before.
- Occurred after.
- Involved.
- Located in.
- Inspired by.
- References.
- Supports.
- Contradicts.
- Part of the same fictional universe.

The graph should help users discover relationships rather than imply that every connection establishes causation.

### 7. Event Timelines

Investigations involving chronological events should have interactive timelines.

Each timeline entry may include:

- Event title.
- Date or approximate date.
- Description.
- Related people and entities.
- Associated sources.
- Related claims.

Users should be able to follow an event from its origin through important developments.

### 8. Personal Collections and Bookmarks

Registered users should be able to:

- Bookmark investigations.
- Save interesting topics.
- Organize saved content.
- Revisit previous investigations.
- Continue exploring related subjects.

This makes Rabbit Hole useful beyond a single browsing session.

### 9. Search and Discovery

Search should support:

- Keyword search.
- Semantic search.
- Topic search.
- Entity search.
- Related topic discovery.

Users should be able to search using natural language rather than needing to know the exact title of a topic.

### 10. Responsive Experience

The application should work across:

- Desktop browsers.
- Laptops.
- Tablets.
- Mobile browsers.

The desktop experience can emphasize interactive graphs, timelines, and detailed research layouts.

The mobile experience should prioritize readable content, search, and simplified navigation.

---

## 🧠 How Rabbit Hole Works

The application will use an AI-powered knowledge pipeline.

A simplified investigation workflow:

1. A user searches for a topic or asks a question.
2. The backend identifies the relevant topic and intent.
3. The retrieval system searches the knowledge base.
4. Relevant document chunks and metadata are retrieved.
5. The AI processes the retrieved context.
6. An answer is generated using the available evidence.
7. Citations are attached to relevant statements.
8. The user can open sources, examine claims, and explore related topics.

The platform should also support content ingestion.

### Content ingestion workflow

1. An administrator adds a source or investigation.
2. The system extracts text and metadata.
3. The content is cleaned and normalized.
4. The document is divided into smaller chunks.
5. Embeddings are generated.
6. The chunks and embeddings are stored.
7. Entities, claims, and relationships can be extracted.
8. The information becomes searchable.

This ingestion process should be designed so that new knowledge can be added without manually modifying application code.

---

## 🤖 AI and Knowledge Engine

AI is a central part of Rabbit Hole, but it should be implemented as a collection of well-defined components rather than one enormous prompt.

### 1. Retrieval-Augmented Generation (RAG)

RAG will allow the application to generate answers using information stored in its knowledge base.

The intended pipeline:

**User Question → Retrieval → Context Construction → LLM → Answer with Citations**

Key responsibilities:

- Convert questions into embeddings.
- Retrieve semantically relevant chunks.
- Filter results using metadata.
- Construct relevant context.
- Generate grounded responses.
- Attach citations.
- Handle insufficient evidence.

The first implementation will use vector similarity search through PostgreSQL and pgvector.

Hybrid retrieval combining keyword and semantic search can be introduced when needed.

### 2. Embeddings and Semantic Search

Embeddings will represent text as numerical vectors.

They will allow Rabbit Hole to identify related content even when users use different words from those present in the original documents.

Example:

Searching for "mysterious disappearance" should be capable of retrieving relevant material containing terms such as "missing person", "vanishing", or "unexplained absence".

### 3. Claim Extraction

An AI processing pipeline may identify individual claims within an article or document.

For example, a document might contain:

- A date.
- A reported event.
- A statement made by a person.
- An interpretation of the event.
- An allegation.

These should be extracted as separate records where appropriate.

Claims must retain references to their original sources and supporting passages.

### 4. Entity Extraction

The AI should identify important entities, including:

- People.
- Organizations.
- Locations.
- Events.
- Films.
- Television shows.
- Historical periods.
- Other topics.

These entities can be used to construct the knowledge graph.

### 5. Relationship Extraction

The system should identify meaningful relationships between extracted entities.

For example:

- Person A participated in Event B.
- Event B occurred in Location C.
- Film D references Historical Event E.

Relationships should be stored with their supporting context and source references.

AI-generated relationships should not automatically be treated as verified facts.

### 6. AI Summarization

The system can generate:

- Topic introductions.
- Document summaries.
- Investigation summaries.
- Timeline descriptions.
- Explanations of competing theories.

Summaries should preserve important caveats and not remove uncertainty from the original sources.

### 7. AI Evaluation

AI-generated responses need to be tested.

Important evaluation areas:

- Retrieval relevance.
- Answer faithfulness to retrieved context.
- Citation correctness.
- Source coverage.
- Unsupported claim frequency.
- Response latency.

A small curated evaluation dataset should be maintained and expanded throughout development.

---

## 🛠️ Technology Stack

The following is the proposed technology stack. Specific libraries and services may change as development progresses.

### Frontend

| Technology | Purpose |
|---|---|
| Next.js | Main web application |
| React | Component-based UI |
| TypeScript | Type safety |
| Tailwind CSS | Styling |
| Framer Motion | Animations and transitions |
| React Flow or Cytoscape.js | Interactive knowledge graphs |
| Recharts | Charts and visual analytics |

The frontend should be modular, responsive, and designed around reusable components.

### Backend

| Technology | Purpose |
|---|---|
| Python | Main backend language |
| FastAPI | REST API and backend services |
| Pydantic | Data validation |
| SQLAlchemy | Database interaction |
| Alembic | Database migrations |

FastAPI will handle business logic, authentication integration, retrieval orchestration, content management, and AI-related operations.

### Database and Storage

| Technology | Purpose |
|---|---|
| PostgreSQL | Primary relational database |
| pgvector | Vector storage and similarity search |
| Redis | Caching and background task support |
| Object storage | Documents and uploaded files |

PostgreSQL will store users, topics, sources, claims, entities, relationships, and bookmarks.

pgvector will store embeddings associated with document chunks.

A dedicated graph database is not required for the initial version. The first knowledge graph can be constructed using relational entity and relationship tables.

### AI and LLM

The AI layer will be provider-independent where practical.

Potential components:

- An LLM API for answer generation.
- An embedding model for semantic search.
- Document extraction and processing libraries.
- Custom RAG orchestration.
- Structured LLM outputs for claim and entity extraction.

The exact LLM and embedding provider will be selected during implementation based on cost, quality, availability, and API support.

### Background Processing

Potential technologies:

- Celery.
- Redis.
- Python document-processing libraries.

Background jobs may handle:

- Document ingestion.
- Text extraction.
- Chunk creation.
- Embedding generation.
- Claim extraction.
- Entity extraction.
- Relationship processing.

This prevents long-running AI tasks from blocking normal API requests.

### DevOps and Cloud

| Technology | Purpose |
|---|---|
| Git and GitHub | Version control |
| Docker | Containerization |
| Docker Compose | Local multi-service development |
| AWS | Cloud deployment |
| GitHub Actions | CI/CD automation |
| Logging and monitoring tools | Application observability |

The initial cloud deployment will favor a straightforward, cost-conscious architecture. More advanced infrastructure should be introduced only when justified.

---

## 🏗️ System Architecture

The intended architecture follows a modular full-stack design.

```text
                 USER
                   |
                   v
          NEXT.JS FRONTEND
                   |
                   v
             FASTAPI BACKEND
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
  AUTH SERVICE  SEARCH      AI SERVICE
                   |           |
                   |           v
                   |      RAG PIPELINE
                   |           |
                   v           v
              POSTGRESQL    LLM API
                   |
                PGVECTOR
                   |
          KNOWLEDGE DATABASE
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
     TOPICS      SOURCES     ENTITIES
                   |
                 CLAIMS
                   |
             RELATIONSHIPS
                   |
               TIMELINES

       BACKGROUND PROCESSING
                   |
             REDIS / CELERY
                   |
          DOCUMENT INGESTION
          EMBEDDING GENERATION
          ENTITY EXTRACTION
          CLAIM EXTRACTION

                   |
                   v
              DOCKER
                   |
                   v
                AWS
```

### Architectural principles

- Keep frontend and backend responsibilities separate.
- Use a modular backend instead of prematurely introducing microservices.
- Store original source metadata and extracted content.
- Keep AI operations separate from normal application business logic.
- Make ingestion jobs asynchronous where appropriate.
- Design APIs with clear validation and error handling.
- Maintain traceability between answers, claims, documents, and sources.
- Keep the AI provider replaceable where practical.

---

## 🗄️ Database Design

The initial relational schema will likely contain the following entities.

### Users

Stores account information.

Potential fields:
- id
- username
- email
- password_hash or external_auth_id
- created_at

### Topics

Stores the main investigations and knowledge pages.

Potential fields:
- id
- title
- slug
- description
- category_id
- content
- cover_image
- created_at
- updated_at

### Categories

Stores topic categories.

Potential fields:
- id
- name
- slug
- description

### Sources

Stores source metadata.

Potential fields:
- id
- title
- url
- author
- publisher
- publication_date
- source_type
- retrieved_at

### Documents

Stores processed document information.

Potential fields:
- id
- source_id
- extracted_text
- processing_status
- created_at

### Document Chunks

Stores smaller sections of extracted documents.

Potential fields:
- id
- document_id
- chunk_index
- content
- embedding
- metadata

### Claims

Stores individual statements and propositions.

Potential fields:
- id
- topic_id
- claim_text
- classification
- explanation
- created_at

### Evidence

Stores evidence associated with claims.

Potential fields:
- id
- claim_id
- source_id
- document_chunk_id
- evidence_type
- relevant_excerpt
- explanation

### Entities

Stores people, locations, organizations, events, and other important objects.

Potential fields:
- id
- name
- entity_type
- description

### Relationships

Connects entities and topics.

Potential fields:
- id
- source_entity_id
- target_entity_id
- relationship_type
- description
- source_id

### Events

Stores chronological events.

Potential fields:
- id
- topic_id
- title
- description
- event_date
- date_precision

### Bookmarks

Stores saved investigations.

Potential fields:
- id
- user_id
- topic_id
- created_at

This schema is an initial design, not a finalized database migration. It should be refined before implementation, especially around many-to-many relationships, source provenance, and evidence traceability.

---

## 👤 User Experience and Application Flow

The application should make exploration intuitive.

### Main navigation

Potential navigation sections:

- Home
- Explore
- Mysteries
- Conspiracies
- Pop Culture
- History and Science
- My Collections
- Search

### Example user journey

**Scenario: A user wants to investigate an internet mystery.**

1. The user opens Rabbit Hole.
2. The homepage displays featured investigations.
3. The user selects an internet mystery.
4. The topic page provides an overview and background.
5. The user opens the AI investigation assistant.
6. They ask what originally happened.
7. The AI retrieves relevant sources and generates an answer.
8. The user opens the cited references.
9. They explore the timeline.
10. They open the knowledge graph and discover related topics.
11. They bookmark the investigation.
12. They return later and continue exploring.

This is the primary experience the initial product should deliver.

---

## 📅 Development Roadmap

The planned development cycle is twelve weeks.

The initial target is a working public beta, not a fully mature commercial platform.

### Phase 1: Foundation (Weeks 1–2)

**Goal:** Establish the project architecture and development environment.

Tasks:

- [ ] Finalize the product requirements document.
- [ ] Define the MVP feature scope.
- [ ] Create user flows and wireframes.
- [ ] Finalize the initial database schema.
- [ ] Set up the GitHub repository.
- [ ] Set up the Next.js frontend.
- [ ] Set up the FastAPI backend.
- [ ] Configure PostgreSQL.
- [ ] Configure pgvector.
- [ ] Create Dockerfiles.
- [ ] Set up Docker Compose.
- [ ] Establish frontend-backend communication.

**Milestone:** The application foundation runs locally.

### Phase 2: Core Platform (Weeks 3–4)

**Goal:** Build the foundation users interact with.

Tasks:

- [ ] Implement authentication.
- [ ] Create the main dashboard.
- [ ] Build category navigation.
- [ ] Create topic listing pages.
- [ ] Build individual topic pages.
- [ ] Implement topic and source APIs.
- [ ] Create basic search.
- [ ] Implement source ingestion.
- [ ] Add initial curated investigation content.

**Milestone:** Users can browse topics and search the knowledge base.

### Phase 3: RAG and AI Assistant (Weeks 5–6)

**Goal:** Build the first major AI capability.

Tasks:

- [ ] Implement document extraction.
- [ ] Implement document chunking.
- [ ] Generate embeddings.
- [ ] Store embeddings in pgvector.
- [ ] Implement semantic retrieval.
- [ ] Build context construction.
- [ ] Integrate an LLM provider.
- [ ] Generate answers using retrieved context.
- [ ] Implement source citations.
- [ ] Handle insufficient evidence.
- [ ] Test answers against known questions.

**Milestone:** Users can ask questions and receive source-grounded answers.

### Phase 4: Knowledge Intelligence (Weeks 7–8)

**Goal:** Convert unstructured information into connected knowledge.

Tasks:

- [ ] Implement claim extraction.
- [ ] Design claim classification.
- [ ] Implement evidence records.
- [ ] Connect claims to supporting sources.
- [ ] Connect claims to contradicting sources.
- [ ] Implement entity extraction.
- [ ] Create relationship records.
- [ ] Build event timeline APIs.
- [ ] Add selected timeline interfaces.

**Milestone:** Investigations contain structured claims, evidence, and entities.

### Phase 5: Interactive Experience (Weeks 9–10)

**Goal:** Make the platform engaging and useful.

Tasks:

- [ ] Implement the interactive knowledge graph.
- [ ] Add entity navigation.
- [ ] Add related topic discovery.
- [ ] Implement user bookmarks.
- [ ] Create personal collections.
- [ ] Improve search experience.
- [ ] Improve responsive layouts.
- [ ] Add loading, error, and empty states.
- [ ] Polish the interface and interactions.

**Milestone:** Users can explore connected investigations and save their discoveries.

### Phase 6: Testing, Deployment, and Launch (Weeks 11–12)

**Goal:** Make Rabbit Hole available to real users.

Tasks:

- [ ] Write backend unit tests.
- [ ] Add API integration tests.
- [ ] Test the complete RAG pipeline.
- [ ] Create a curated AI evaluation dataset.
- [ ] Measure retrieval relevance.
- [ ] Validate citations.
- [ ] Check authentication and authorization.
- [ ] Review security and input validation.
- [ ] Optimize slow database queries.
- [ ] Dockerize the complete application.
- [ ] Deploy to AWS.
- [ ] Configure environment variables and secrets.
- [ ] Set up basic logging and monitoring.
- [ ] Add initial curated investigations.
- [ ] Invite beta users.
- [ ] Collect feedback.
- [ ] Write technical documentation.
- [ ] Record a product demonstration.

**Milestone:** A deployed, usable public beta with documentation and real user feedback.

---

## 📁 Proposed Project Structure

The repository will initially use a frontend/backend separation.

```text
Rabbit-hole/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   ├── components/
│   │   ├── features/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── services/
│   │   ├── types/
│   │   └── styles/
│   ├── package.json
│   └── Dockerfile
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── v1/
│   │   ├── core/
│   │   ├── db/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── ai/
│   │   │   ├── rag/
│   │   │   ├── embeddings/
│   │   │   ├── retrieval/
│   │   │   ├── extraction/
│   │   │   └── evaluation/
│   │   ├── ingestion/
│   │   ├── workers/
│   │   └── main.py
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
│
├── docs/
│   ├── project-overview.md
│   ├── requirements.md
│   ├── user-workflows.md
│   ├── architecture.md
│   ├── database-schema.md
│   ├── api-documentation.md
│   └── development-roadmap.md
│
├── scripts/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

The structure may evolve as the application grows. Avoid creating empty modules or abstractions before they are needed.

---

## 💻 Getting Started

Rabbit Hole is currently in its planning stage. The following setup describes the intended development environment and will be updated as the application is implemented.

### Prerequisites

Install the following tools:

- Node.js and npm.
- Python 3.11 or a compatible version.
- Git.
- Docker Desktop.
- PostgreSQL with pgvector support, or a compatible Docker image.
- A code editor such as VS Code.
- An API key for the selected LLM provider.

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Rabbit-hole.git

cd Rabbit-hole
```

### Frontend setup

```bash
cd frontend

npm install

npm run dev
```

The Next.js development server will normally run at:

```text
http://localhost:3000
```

### Backend setup

Open another terminal:

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment.

macOS/Linux:

```bash
source .venv/bin/activate
```

Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the backend:

```bash
uvicorn app.main:app --reload
```

The FastAPI development server will normally run at:

```text
http://localhost:8000
```

API documentation:

```text
http://localhost:8000/docs
```

### Database and Docker

The intended local development environment will use Docker Compose to run the required services.

Once the Docker configuration is implemented:

```bash
docker compose up --build
```

To stop the services:

```bash
docker compose down
```

These commands will become fully usable once the relevant Docker configuration and application services have been added.

---

## 🔐 Environment Variables

Secrets and configuration should be managed through environment variables.

An initial `.env.example` may look like this:

```env
# Application
APP_ENV=development
APP_NAME=Rabbit Hole

# Backend
BACKEND_HOST=0.0.0.0
BACKEND_PORT=8000

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1

# Database
DATABASE_URL=postgresql+psycopg://user:password@localhost:5432/rabbit_hole

# Redis
REDIS_URL=redis://localhost:6379/0

# AI Provider
LLM_PROVIDER=
LLM_API_KEY=
LLM_MODEL=

# Embeddings
EMBEDDING_PROVIDER=
EMBEDDING_API_KEY=
EMBEDDING_MODEL=

# Authentication
JWT_SECRET_KEY=
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

Actual variable names and configuration will be finalized during implementation.

**Important:**
- Never commit `.env` files containing real secrets.
- Never expose private API keys in frontend code.
- Use `.env.example` to document required variables.
- Use secure secrets management in production.
- Validate all configuration at application startup.

---

## 🧪 Testing and Evaluation

Rabbit Hole must be tested as both a traditional software application and an AI-powered knowledge system.

### Frontend testing

Potential tools:
- Vitest.
- React Testing Library.
- Playwright.

Test:
- Navigation.
- Search interactions.
- Topic pages.
- User authentication flows.
- Bookmark functionality.
- Responsive layouts.

### Backend testing

Potential tools:
- Pytest.
- HTTPX.
- FastAPI test clients.

Test:
- API endpoints.
- Database operations.
- Authentication.
- Input validation.
- Permissions.
- Error handling.
- Ingestion workflows.

### AI and RAG evaluation

The AI pipeline should be evaluated independently.

Important metrics and checks:

| Evaluation area | What to measure |
|---|---|
| Retrieval relevance | Whether retrieved documents answer the question |
| Retrieval precision | How many retrieved results are relevant |
| Faithfulness | Whether answers stay grounded in retrieved context |
| Citation validity | Whether citations point to real, relevant sources |
| Coverage | Whether important evidence is represented |
| Hallucination | Whether unsupported statements are generated |
| Latency | Time taken to retrieve and generate an answer |

A small test dataset should include:
- Questions with known answers.
- Questions with multiple valid interpretations.
- Questions with conflicting sources.
- Questions where evidence is insufficient.
- Questions that should not be answerable from the knowledge base.

The system should be able to say that it does not have enough evidence instead of inventing an answer.

---

## ☁️ Deployment Strategy

The initial deployment should be simple, reliable, and affordable.

Potential infrastructure:

- Next.js frontend hosting.
- FastAPI backend hosted in a Docker container.
- PostgreSQL database with pgvector.
- Redis for background processing where required.
- Object storage for uploaded documents.
- GitHub Actions for automated checks and deployment.
- AWS infrastructure for cloud hosting.

Potential AWS services to evaluate:

| Service | Potential use |
|---|---|
| EC2 | Host Dockerized application services |
| RDS | Managed PostgreSQL, subject to pgvector support and configuration |
| S3 | Store uploaded documents and assets |
| IAM | Manage access permissions |
| CloudWatch | Logs and monitoring |
| ECR | Store Docker images |

The initial deployment does not need every AWS service.

The objective is to understand and implement a practical cloud deployment, not to maximize infrastructure complexity.

---

## 🔮 Future Possibilities

Once the core platform is stable and users find it useful, additional features can be explored.

### Advanced AI features

- Multi-step AI research agents.
- Automated source discovery.
- More advanced hybrid retrieval.
- Cross-investigation analysis.
- Automatic contradiction detection.
- Better source quality assessment.
- Personalized investigation recommendations.
- AI-generated investigation summaries.

### Community features

- Public user-created investigations.
- User-submitted sources.
- Community annotations.
- Collaborative research.
- Discussion threads.
- Community contribution review.

### Advanced knowledge exploration

- More sophisticated graph traversal.
- Cross-topic entity discovery.
- Interactive geographical maps.
- Advanced chronological exploration.
- Personalized knowledge graphs.
- Exportable investigation reports.

### Additional content experiences

- Audio summaries.
- Documentary and video references.
- Reading lists.
- Interactive quizzes.
- Themed collections.
- Curated investigation series.

These are future possibilities, not requirements for the initial twelve-week build.

---

## 🧭 Development Principles

Rabbit Hole will follow a few important principles.

### 1. Evidence before speculation

The platform should make the difference between documented information, disputed claims, and speculation clear.

### 2. Transparency

AI-generated answers should provide traceable references. Users should be able to inspect the sources behind important statements.

### 3. Useful AI, not AI for decoration

Every AI feature should solve an actual user problem.

### 4. Product quality over feature quantity

A small number of reliable, well-designed features is better than many unfinished features.

### 5. Modular engineering

The system should be maintainable and extensible. Avoid unnecessary complexity and premature microservices.

### 6. Responsible information handling

Be careful with misinformation, allegations involving real people, privacy, copyright, and sensitive events. Clearly communicate uncertainty and avoid presenting unsupported accusations as facts.

### 7. Real users matter

The platform should be tested with actual users. Feedback should influence product decisions.

---

## 🏁 Project Goals

The primary objective is to build a complete, usable AI-powered product that demonstrates practical engineering skills.

By the end of the initial development cycle, Rabbit Hole should ideally have:

- [ ] A deployed and responsive web application.
- [ ] A curated knowledge base with 20–30 quality investigations.
- [ ] Topic exploration and search.
- [ ] A functioning RAG pipeline.
- [ ] AI-generated answers with verifiable citations.
- [ ] Structured claims and evidence.
- [ ] An interactive knowledge graph.
- [ ] Event timelines.
- [ ] Authentication and personal bookmarks.
- [ ] Dockerized development and deployment.
- [ ] Automated tests.
- [ ] A basic AI evaluation dataset.
- [ ] Technical documentation.
- [ ] Feedback from at least 5–10 beta users.

These are target milestones, not claims of current functionality.

---

## 💡 Why Rabbit Hole?

The internet is full of interesting questions.

Some are historical. Some are scientific. Some are fictional. Some are mysteries that have remained unanswered for decades.

The problem is not a lack of information. It is the difficulty of connecting information, understanding its credibility, and discovering what lies beyond the first search result.

Rabbit Hole is an attempt to make that experience better.

**One question leads to another. One discovery leads to another connection. And before you know it, you've fallen down a rabbit hole.**

---

### Project Information

**Project:** Rabbit Hole  
**Repository:** Rabbit-hole  
**Type:** AI-powered knowledge exploration platform  
**Status:** Planning / Development  
**Initial development target:** 12 weeks  
**Primary technologies:** Next.js, TypeScript, FastAPI, Python, PostgreSQL, pgvector, Docker, AWS

---

*Built out of curiosity. Engineered for discovery.* 🕳️

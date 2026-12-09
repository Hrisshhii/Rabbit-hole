# Rabbit Hole — Project Overview

## 1. Project Information

| Attribute | Details |
|---|---|
| Project Name | Rabbit Hole |
| Project Type | AI-powered knowledge exploration platform |
| Project Status | Planning / Initial Development |
| Frontend | Next.js, React, TypeScript |
| Backend | Python, FastAPI |
| Database | PostgreSQL, pgvector |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Deployment | Docker and AWS |

## 2. Introduction

Rabbit Hole is an AI-powered knowledge exploration platform designed to help people investigate and understand interesting topics across mysteries, conspiracy theories, internet culture, history, science, and pop culture.

The platform combines traditional knowledge discovery with AI-powered research capabilities.

Users should be able to explore curated topics, ask questions, examine evidence, investigate competing explanations, follow event timelines, and discover connections between seemingly unrelated subjects.

Unlike a conventional chatbot, Rabbit Hole is intended to provide a structured and interconnected knowledge experience.

Every important AI-generated answer should be grounded in available sources, with references that users can inspect independently.

The central idea is to turn curiosity into an interactive research experience.

## 3. Problem Statement

Information about mysteries, historical events, conspiracy theories, internet phenomena, and pop culture is scattered across different websites, articles, publications, videos, and online communities.

Users face several challenges:

- Finding trustworthy information among large amounts of online content.
- Understanding the background and context of a particular topic.
- Distinguishing documented facts from disputed claims and speculation.
- Finding sources that support or contradict a statement.
- Understanding the chronological development of an event.
- Discovering connections between people, events, organizations, and topics.
- Organizing interesting discoveries for future reference.

General-purpose search engines provide links to information, while conventional AI chatbots may produce answers without sufficient source transparency.

Rabbit Hole aims to bridge this gap through structured knowledge, source-grounded AI responses, and interactive exploration.

## 4. Product Vision

The vision is to create an engaging digital knowledge ecosystem where users can investigate topics and continuously discover related information.

Rabbit Hole should make it possible to:

1. Discover interesting investigations.
2. Understand the background of a topic.
3. Ask questions using natural language.
4. Retrieve relevant information from trusted and documented sources.
5. Examine individual claims and supporting evidence.
6. Compare competing explanations.
7. Explore related people, events, places, and topics.
8. Follow chronological timelines.
9. Save investigations and return to them later.

The product should make knowledge exploration intuitive, transparent, and enjoyable.

## 5. Target Audience

Rabbit Hole is intended for:

### Curious explorers

People interested in discovering unusual stories, mysteries, historical events, and unexplained phenomena.

### Pop-culture enthusiasts

People who enjoy exploring movies, fictional universes, fan theories, hidden references, and character relationships.

### Research-oriented users

People who want to understand a subject beyond a short article or search result and examine the sources behind an explanation.

### Internet culture enthusiasts

People interested in digital folklore, internet mysteries, online phenomena, and alternate reality games.

## 6. Core Product Categories

The initial platform will support the following categories.

### 6.1 Conspiracies and Controversies

Explore conspiracy theories, their origins, historical context, major claims, and available evidence.

The system must distinguish between documented information, disputed claims, and unsupported speculation.

### 6.2 Unsolved Mysteries

Explore unexplained events, historical mysteries, missing-person cases, unusual discoveries, and unresolved questions.

### 6.3 Internet Mysteries and Digital Culture

Explore internet phenomena, online puzzles, digital folklore, alternate reality games, and unusual online events.

### 6.4 History and Science

Explore historical events, scientific discoveries, archaeological findings, and unanswered questions.

### 6.5 Movies, Television, and Pop Culture

Explore fictional universes, movie theories, character relationships, timelines, symbolism, hidden references, and connections between entertainment properties.

## 7. Core Product Modules

### 7.1 Discovery and Exploration

Provides the homepage, categories, featured investigations, topic listings, and search experience.

### 7.2 Knowledge Management

Stores structured topics, documents, sources, claims, entities, relationships, and events.

### 7.3 AI Investigation Assistant

Allows users to ask questions and receive source-grounded responses through a RAG pipeline.

### 7.4 Claim and Evidence Management

Breaks investigations into individual claims and connects them to supporting or contradicting evidence.

### 7.5 Knowledge Graph

Visualizes connections between entities, events, topics, and investigations.

### 7.6 Timeline Explorer

Displays important events chronologically with associated descriptions and references.

### 7.7 Personal Collections

Allows registered users to bookmark and revisit investigations.

## 8. Main Differentiators

Rabbit Hole should distinguish itself through the following characteristics:

**Source-grounded AI:** Answers should be based on retrieved information, with traceable citations.

**Structured investigations:** Topics should contain organized background information, claims, evidence, sources, and timelines.

**Evidence transparency:** Users should be able to inspect why a claim is classified in a particular way.

**Connected knowledge:** Users should discover relationships between topics through an interactive graph.

**Exploration-focused design:** The interface should encourage users to move naturally from one discovery to another.

## 9. MVP Scope

The first release should focus on a small but complete product experience.

### Must-have features

- Responsive homepage and discovery dashboard.
- Topic categories and topic pages.
- Curated knowledge base.
- Source ingestion and storage.
- Search functionality.
- RAG-based AI question answering.
- Source citations and references.
- Basic claim and evidence records.
- Entity and relationship records.
- Basic interactive knowledge graph.
- Event timelines for selected investigations.
- User authentication.
- Bookmarks and saved investigations.
- Docker-based local development.
- Deployed public beta.

### Not included in the initial MVP

- Public discussion forums.
- User-to-user messaging.
- Complex social networking.
- Fully autonomous research agents.
- Large-scale web crawling.
- Advanced recommendation algorithms.
- Dedicated graph database infrastructure.
- Native mobile applications.
- Complex community moderation systems.

These may be considered after the first release has been tested with real users.

## 10. Primary User Journey

A typical user journey:

1. A user opens Rabbit Hole.
2. They discover a featured investigation or search for a topic.
3. They open the topic page.
4. They read the overview and background.
5. They examine the major claims and evidence.
6. They ask a question through the AI investigation assistant.
7. The AI retrieves relevant information and generates a cited answer.
8. The user opens the references to inspect the original material.
9. They explore the timeline and knowledge graph.
10. They discover related investigations.
11. They bookmark the topic for later.

This journey represents the primary experience around which the MVP should be developed.

## 11. Technical Direction

The application will use a modular full-stack architecture.

### Frontend

Next.js, React, TypeScript, and Tailwind CSS.

Responsibilities:

- User interface.
- Navigation.
- Topic exploration.
- Search interactions.
- AI investigation interface.
- Graph and timeline visualization.
- User collections.

### Backend

Python and FastAPI.

Responsibilities:

- REST APIs.
- Authentication integration.
- Business logic.
- Knowledge management.
- Search orchestration.
- AI service integration.
- Content ingestion.
- Database access.

### Database

PostgreSQL with pgvector.

Responsibilities:

- User records.
- Topics and categories.
- Sources and documents.
- Document chunks and embeddings.
- Claims and evidence.
- Entities and relationships.
- Events and timelines.
- Bookmarks.

### AI Layer

The AI layer will use:

- LLM-based answer generation.
- Text embeddings.
- Semantic retrieval.
- RAG orchestration.
- Claim extraction.
- Entity extraction.
- Relationship extraction.
- AI response evaluation.

### Infrastructure

Docker will provide consistent development and deployment environments. AWS will be evaluated for hosting and cloud infrastructure.

## 12. Success Criteria

The initial project should be considered successful when:

- Users can browse and search curated investigations.
- The knowledge base contains at least 20–30 quality topics.
- The ingestion pipeline processes source material successfully.
- Users can ask questions about available knowledge.
- AI answers include verifiable source references.
- The system handles insufficient evidence appropriately.
- Claims can be linked to supporting and contradicting evidence.
- Users can explore relationships and timelines.
- Users can bookmark investigations.
- The application is deployed and accessible.
- The system has automated tests and a basic AI evaluation dataset.
- At least 5–10 beta users have tested the application and provided feedback.

These are development targets, not current product capabilities.

## 13. Development Strategy

The project will be developed in six phases:

| Phase | Duration | Objective |
|---|---|---|
| Foundation | Weeks 1–2 | Requirements, design, architecture, environment |
| Core Platform | Weeks 3–4 | Authentication, topics, search, source ingestion |
| AI and RAG | Weeks 5–6 | Retrieval, embeddings, grounded answers |
| Knowledge Intelligence | Weeks 7–8 | Claims, evidence, entities, relationships |
| User Experience | Weeks 9–10 | Graphs, timelines, collections, polish |
| Launch | Weeks 11–12 | Testing, deployment, beta feedback |

## 14. Guiding Principles

1. Evidence before speculation.
2. Transparency in AI-generated answers.
3. Verifiable sources and references.
4. Useful AI functionality rather than unnecessary AI features.
5. Modular and maintainable engineering.
6. Responsible handling of information about real people and events.
7. User feedback over assumptions.
8. Product quality over feature quantity.

## 15. Long-Term Direction

Rabbit Hole may eventually evolve into a broader knowledge exploration platform.

Potential future directions include:

- AI-assisted multi-source research.
- Automated source discovery.
- Advanced hybrid retrieval.
- Cross-investigation analysis.
- Collaborative investigations.
- User-submitted research.
- Advanced knowledge graph exploration.
- Personalized recommendations.
- Exportable research reports.

The long-term objective is to make Rabbit Hole a useful destination for people who enjoy learning, investigating, and discovering connections between ideas.

---

**Project motto:** Built out of curiosity. Engineered for discovery.

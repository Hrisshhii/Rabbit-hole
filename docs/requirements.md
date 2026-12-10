# Rabbit Hole — Software Requirements Specification

## 1. Document Information

| Attribute | Details |
|---|---|
| Project | Rabbit Hole |
| Document | Software Requirements Specification |
| Version | 1.0 |
| Status | Initial Draft |
| Project Stage | Planning |
| Intended Audience | Developers, contributors, project reviewers |

## 2. Purpose

This document defines the functional and non-functional requirements for Rabbit Hole.

It establishes the expected application behavior, feature boundaries, system constraints, and acceptance criteria.

The purpose is to provide a consistent reference during development so that implementation decisions remain aligned with the product vision.

## 3. Product Scope

Rabbit Hole is an AI-powered knowledge exploration platform.

It will allow users to discover topics, browse structured investigations, ask questions, inspect sources, explore evidence, follow timelines, and discover relationships between entities and topics.

The initial application will consist of:

- A public-facing web application.
- A backend API.
- A structured knowledge database.
- A source ingestion pipeline.
- An AI-powered retrieval and answer generation system.
- A basic knowledge graph.
- A user account and bookmarking system.

## 4. User Roles

### 4.1 Visitor

A visitor is an unauthenticated user.

Permissions:

- View the homepage.
- Browse public categories.
- Browse public investigations.
- Search public knowledge.
- View sources, claims, and timelines.
- Use permitted public AI investigation functionality, subject to configured limits.

### 4.2 Registered User

A registered user has an account.

Permissions:

- All visitor permissions.
- Save investigations.
- Manage bookmarks.
- Access personal collections.
- View permitted personal activity or investigation history.

### 4.3 Administrator

An administrator manages the platform's knowledge content.

Permissions:

- Create and edit topics.
- Manage categories.
- Add and manage sources.
- Trigger source ingestion.
- Review extracted claims and entities.
- Correct inaccurate or incomplete information.
- Manage relationships and timelines.
- Publish or unpublish investigations.

Administrative permissions must be enforced by the backend, not just hidden in the frontend.

## 5. Functional Requirements

Requirements are identified using stable IDs so they can be referenced in issues, pull requests, and tests.

Priority definitions:

- **P0 — Critical:** Required for the initial working product.
- **P1 — Important:** Expected in the initial release, but can follow the core functionality.
- **P2 — Future:** Optional functionality for later releases.

### 5.1 Authentication and User Management

| ID | Requirement | Priority |
|---|---|---|
| AUTH-01 | The system shall allow users to register an account. | P0 |
| AUTH-02 | The system shall allow registered users to log in and log out. | P0 |
| AUTH-03 | The system shall validate user input. | P0 |
| AUTH-04 | The system shall protect user-specific resources. | P0 |
| AUTH-05 | The system shall support role-based permissions. | P0 |
| AUTH-06 | The system shall allow users to manage basic account information. | P1 |
| AUTH-07 | The system may support password recovery. | P1 |

Acceptance criteria:

- A user can create an account using the configured authentication method.
- Invalid credentials are rejected.
- Protected endpoints reject unauthorized requests.
- A user cannot access another user's private collections.
- Administrative operations are restricted to authorized administrators.

### 5.2 Homepage and Discovery

| ID | Requirement | Priority |
|---|---|---|
| DISC-01 | The system shall display a homepage with featured investigations. | P0 |
| DISC-02 | The system shall display available knowledge categories. | P0 |
| DISC-03 | The system shall allow users to browse investigations. | P0 |
| DISC-04 | The system shall display recently added topics. | P1 |
| DISC-05 | The system shall display popular investigations. | P1 |
| DISC-06 | The system may provide personalized recommendations. | P2 |

Acceptance criteria:

- The homepage loads available public content.
- Users can navigate to categories and topic pages.
- Empty states are displayed when no content is available.
- Loading and error states are handled gracefully.

### 5.3 Topic Management

| ID | Requirement | Priority |
|---|---|---|
| TOP-01 | The system shall store individual knowledge topics. | P0 |
| TOP-02 | Every topic shall have a unique identifier and slug. | P0 |
| TOP-03 | Every topic shall belong to a category. | P0 |
| TOP-04 | A topic shall support an overview and detailed content. | P0 |
| TOP-05 | Topics shall support associated sources. | P0 |
| TOP-06 | Topics shall support associated claims and entities. | P1 |
| TOP-07 | Administrators shall be able to create and edit topics. | P0 |
| TOP-08 | Administrators shall be able to publish or unpublish topics. | P0 |

Acceptance criteria:

- A topic can be created and retrieved through the backend.
- A topic can be displayed through its public page.
- Topic slugs are unique.
- Unpublished content is not exposed through public endpoints.
- Related records are retrievable without losing their source associations.

### 5.4 Search

| ID | Requirement | Priority |
|---|---|---|
| SRCH-01 | The system shall support keyword-based topic search. | P0 |
| SRCH-02 | The system shall support semantic search over ingested knowledge. | P0 |
| SRCH-03 | Search results shall include relevant topic or source information. | P0 |
| SRCH-04 | The system shall support filtering by category. | P1 |
| SRCH-05 | The system may support advanced hybrid search. | P1 |

Acceptance criteria:

- Users can search using topic titles and relevant keywords.
- Semantic search can retrieve related material using different wording.
- Results include enough information to identify their content.
- Empty searches and no-result queries are handled appropriately.

### 5.5 Source Management

| ID | Requirement | Priority |
|---|---|---|
| SRC-01 | The system shall store source metadata. | P0 |
| SRC-02 | Sources shall include a title and original URL where applicable. | P0 |
| SRC-03 | Sources shall be associated with relevant topics. | P0 |
| SRC-04 | Sources shall retain publisher and publication-date information when available. | P1 |
| SRC-05 | The system shall record source retrieval or ingestion time. | P1 |
| SRC-06 | Administrators shall be able to add and update sources. | P0 |
| SRC-07 | The system shall preserve provenance for extracted content. | P0 |

Acceptance criteria:

- Every ingested document can be traced to its original source record.
- Source metadata is stored independently from generated summaries.
- Original URLs are retained.
- Missing metadata is represented as unknown rather than fabricated.

### 5.6 Document Ingestion

| ID | Requirement | Priority |
|---|---|---|
| ING-01 | The system shall accept supported document sources for ingestion. | P0 |
| ING-02 | The system shall extract text from supported formats. | P0 |
| ING-03 | The system shall clean and normalize extracted text. | P0 |
| ING-04 | The system shall divide documents into chunks. | P0 |
| ING-05 | The system shall generate embeddings for supported chunks. | P0 |
| ING-06 | The system shall store document chunks and embeddings. | P0 |
| ING-07 | The system shall track ingestion status. | P0 |
| ING-08 | Failed ingestion jobs shall expose useful error information. | P1 |
| ING-09 | The system should support safe reprocessing of documents. | P1 |

Acceptance criteria:

- A supported source can be processed into searchable content.
- Every chunk retains its document and source association.
- Embeddings correspond to the stored chunk content and embedding model.
- Failed jobs can be identified and retried where appropriate.
- Duplicate ingestion is handled through an explicit update or deduplication strategy.

### 5.7 AI Investigation Assistant

| ID | Requirement | Priority |
|---|---|---|
| AI-01 | Users shall be able to submit natural-language questions. | P0 |
| AI-02 | The system shall retrieve relevant knowledge before generating answers. | P0 |
| AI-03 | Answers shall be generated using retrieved context. | P0 |
| AI-04 | Answers shall include source references. | P0 |
| AI-05 | The system shall communicate when evidence is insufficient. | P0 |
| AI-06 | The system shall avoid presenting unsupported claims as established facts. | P0 |
| AI-07 | The system should support contextual follow-up questions. | P1 |
| AI-08 | The system may maintain investigation conversation history. | P2 |

Acceptance criteria:

- A question triggers retrieval from the knowledge base.
- The answer is grounded in retrieved information.
- Citations resolve to actual stored source records.
- The system can decline to provide a definitive answer when evidence is insufficient.
- Errors from external AI providers are handled gracefully.
- The user is informed when an answer is limited by available source material.

### 5.8 Claim and Evidence Management

| ID | Requirement | Priority |
|---|---|---|
| EVD-01 | The system shall store individual claims. | P1 |
| EVD-02 | Claims shall be associated with topics. | P1 |
| EVD-03 | Claims shall support associated evidence records. | P1 |
| EVD-04 | Evidence shall reference its original source. | P1 |
| EVD-05 | Evidence shall distinguish supporting and contradicting relationships. | P1 |
| EVD-06 | Claims shall support evidence classifications. | P1 |
| EVD-07 | The system shall retain the reasoning or explanation behind a classification. | P1 |
| EVD-08 | Administrators shall be able to review and correct extracted claims. | P1 |

Initial evidence classifications:

- Documented fact.
- Supported claim.
- Disputed claim.
- Unverified claim.
- Speculation.

Acceptance criteria:

- A claim can have multiple associated evidence records.
- Evidence records identify their original sources.
- Supporting and contradicting evidence are represented separately.
- Classification is not treated as an unquestionable AI verdict.
- Administrators can correct incorrect or misleading information.

### 5.9 Entities and Knowledge Graph

| ID | Requirement | Priority |
|---|---|---|
| KG-01 | The system shall store knowledge entities. | P1 |
| KG-02 | Entities shall have a name and type. | P1 |
| KG-03 | The system shall store relationships between entities. | P1 |
| KG-04 | Relationships shall have defined relationship types. | P1 |
| KG-05 | Relationships should retain supporting source references. | P1 |
| KG-06 | The frontend shall display an interactive knowledge graph. | P1 |
| KG-07 | Users shall be able to navigate to related topics through graph nodes. | P1 |

Initial entity types:

- Person.
- Organization.
- Location.
- Event.
- Topic.
- Film.
- Television show.
- Other relevant entity types.

Acceptance criteria:

- Entities can be retrieved with their relationships.
- Relationships can be traversed in both relevant directions.
- Users can select a graph node and view its details.
- Unsupported AI-generated relationships are not automatically published as verified facts.

### 5.10 Timelines

| ID | Requirement | Priority |
|---|---|---|
| TIME-01 | The system shall store events associated with topics. | P1 |
| TIME-02 | Events shall support dates and descriptions. | P1 |
| TIME-03 | The system shall support approximate or uncertain dates. | P1 |
| TIME-04 | Events should reference related sources. | P1 |
| TIME-05 | The frontend shall display chronological timelines. | P1 |

Acceptance criteria:

- Events can be displayed in chronological order.
- Approximate dates are not represented as exact dates.
- Timeline entries can be opened to view their associated information.
- Events can link to relevant sources and topics.

### 5.11 Bookmarks and Collections

| ID | Requirement | Priority |
|---|---|---|
| BOOK-01 | Registered users shall be able to bookmark investigations. | P1 |
| BOOK-02 | Users shall be able to view saved investigations. | P1 |
| BOOK-03 | Users shall be able to remove bookmarks. | P1 |
| BOOK-04 | Users may organize bookmarks into collections. | P2 |

Acceptance criteria:

- A registered user can save an investigation.
- Saved investigations remain available across sessions.
- A user cannot access another user's bookmarks.
- Removing a bookmark does not delete the underlying investigation.

### 5.12 Administration and Content Review

| ID | Requirement | Priority |
|---|---|---|
| ADM-01 | Administrators shall manage topics and categories. | P0 |
| ADM-02 | Administrators shall manage sources. | P0 |
| ADM-03 | Administrators shall review ingestion status. | P0 |
| ADM-04 | Administrators shall review extracted claims and entities. | P1 |
| ADM-05 | Administrators shall correct incorrect information. | P1 |
| ADM-06 | Administrators shall control publication status. | P0 |

The first version may use protected administrative endpoints or a simple internal interface rather than a sophisticated content-management dashboard.

## 6. Non-Functional Requirements

### 6.1 Performance

- Public pages should load efficiently.
- Database queries should use appropriate indexes.
- Search results should be returned within a reasonable response time.
- AI operations should expose loading states.
- Long-running ingestion tasks should run asynchronously.
- Pagination should be used for large result sets.

Initial engineering targets, to be validated through testing:

| Metric | Initial target |
|---|---|
| Typical non-AI API response | Under 500 ms at p95 in a controlled test environment |
| Topic page load | Under 3 seconds on a typical broadband connection |
| Search response | Under 1 second for ordinary queries in a small initial dataset |
| AI response | Target under 15 seconds for a normal short investigation, subject to provider performance |

These are development targets, not guarantees.

### 6.2 Reliability

- The backend should return predictable error responses.
- External API failures should not crash the application.
- Background jobs should expose their processing status.
- Database transactions should protect important multi-step writes.
- Failed ingestion tasks should be recoverable where possible.

### 6.3 Security

- Passwords must never be stored in plaintext.
- Secrets must not be committed to GitHub.
- Protected endpoints must enforce authentication and authorization.
- User data must be isolated by ownership.
- All user input must be validated.
- Administrative operations must be protected.
- Database access should use parameterized queries or ORM-safe operations.
- Rate limiting should be considered for expensive AI endpoints.
- Uploaded files must be validated and size-limited.
- Source ingestion must guard against server-side request forgery (SSRF), malicious files, and unsafe URLs.
- Logs must not expose credentials, private user content, or API keys.

### 6.4 Scalability

The system should be designed so that:

- The frontend and backend can be deployed independently.
- Background processing can scale separately.
- Database access is centralized and maintainable.
- AI providers can be replaced without rewriting the application.
- Additional topic categories can be introduced without major schema changes.

### 6.5 Maintainability

- Use modular code organization.
- Maintain consistent naming conventions.
- Document API contracts.
- Use database migrations.
- Write tests for important application behavior.
- Keep configuration outside source code.
- Use Git branches and meaningful commits.

### 6.6 Accessibility and Usability

- The interface should be responsive.
- Important interactions should be keyboard accessible.
- Text should have sufficient contrast.
- Loading and error states should be clear.
- Graphs should have an accessible alternative, such as a related-entities list.
- Complex information should be divided into readable sections.

### 6.7 AI Reliability and Transparency

- Answers should be grounded in retrieved context.
- Citations should refer to actual source records.
- The system should communicate uncertainty.
- Insufficient evidence should result in an appropriately cautious response.
- Contradictory sources should not be silently ignored.
- AI-extracted information should be reviewable.
- Evaluation should be performed on a curated test dataset.

## 7. Data Requirements

The initial application will manage the following major data categories:

| Data | Description |
|---|---|
| Users | Account and authorization information |
| Categories | Knowledge categories |
| Topics | Main investigation records |
| Sources | Original references and metadata |
| Documents | Extracted source content |
| Document chunks | Searchable text segments |
| Embeddings | Vector representations of chunks |
| Claims | Individual propositions |
| Evidence | Support or contradiction associated with claims |
| Entities | People, places, organizations, events, and other objects |
| Relationships | Connections between entities |
| Events | Chronological information |
| Bookmarks | User-saved investigations |

Data should preserve provenance wherever possible.

Extracted information should remain traceable to the original document, source, and relevant passage.

## 8. External Integrations

Potential external services include:

- LLM provider API.
- Embedding provider API.
- Optional authentication provider.
- Cloud object storage.
- AWS hosting and monitoring services.

The exact providers are implementation decisions and should not be hardcoded into the requirements.

External integrations must support failure handling, timeouts, and appropriate configuration.

## 9. Out of Scope for Initial Release

The following are deliberately excluded from the initial MVP:

- Social networking.
- Direct messaging.
- Public forums.
- User-created public investigations.
- Autonomous web-wide crawling.
- Fully autonomous research agents.
- Native Android or iOS applications.
- Large-scale recommendation systems.
- Advanced graph database infrastructure.

## 10. Acceptance Criteria for the Initial Release

The initial release is considered ready for beta testing when:

- [ ] Visitors can access public investigations.
- [ ] Users can register and authenticate.
- [ ] Topics can be managed through administrative operations.
- [ ] Sources can be ingested.
- [ ] Document chunks and embeddings can be stored.
- [ ] Semantic search returns relevant content.
- [ ] The AI assistant can answer questions using retrieved context.
- [ ] AI answers include verifiable citations.
- [ ] The system handles insufficient evidence.
- [ ] Claims can be associated with evidence.
- [ ] Entities and relationships can be retrieved.
- [ ] An interactive graph can display selected relationships.
- [ ] Timelines can display selected events.
- [ ] Users can bookmark investigations.
- [ ] Important backend functionality has automated tests.
- [ ] A basic RAG evaluation dataset exists.
- [ ] The application is deployed.
- [ ] The application has been tested by external beta users.

## 11. Requirement Change Management

Requirements may evolve during development.

Changes should be documented through:

- GitHub Issues.
- Pull requests.
- Updated requirements.
- Updated architecture documentation.
- Milestone reviews.

New features should be evaluated based on user value, implementation effort, and impact on the initial release.

The MVP scope should remain protected unless there is a clear reason to change it.

---

**Document status:** Initial requirements baseline. Update this document as implementation decisions are finalized.
# DocMind AI

**Local-first document intelligence for AI-ready context**

DocMind AI is a locally deployed document workspace that extracts available text from uploaded files and exports compact Markdown context for downstream AI applications.

## The problem

Long PDFs, reports and spreadsheets can exceed a model's context window or consume a substantial portion of its token budget. Manually copying excerpts is slow and can lose source information. DocMind AI explores a reusable preprocessing layer that keeps originals available while producing smaller, portable context files.

## The approach

1. **Intake** — An authenticated user uploads a supported document through the web workspace.
2. **Fingerprint** — The backend computes a SHA-256 hash and checks for duplicates within the workspace.
3. **Extract** — Apache Tika parses available text. Originals and extracted text are stored locally.
4. **Organize** — PostgreSQL records metadata, processing status, extraction warnings and file fingerprints.
5. **Select** — An offline, deterministic selector ranks extracted passages and selects those that fit the requested character budget.
6. **Export** — Markdown includes source metadata and selected passages for use with an AI application.

The selector can omit important information. Character limits are an approximation of context size and do not guarantee a particular model's token count.

## Architecture

```mermaid
flowchart LR
    U[User] --> W[React workspace]
    W --> N[Nginx reverse proxy]
    N --> B[Spring Boot REST API]
    B --> T[Apache Tika extraction]
    B --> P[(PostgreSQL metadata)]
    B --> F[(Local file storage)]
    B --> C[Context selector]
    C --> M[Markdown export]
```

| Component | Technology | Responsibility |
| --- | --- | --- |
| Web workspace | React, TypeScript, Vite | Sign-in, upload, library search and export |
| API | Java 21, Spring Boot | Validation, document lifecycle and REST endpoints |
| Persistence | Spring Data JPA, PostgreSQL, Flyway | Metadata, constraints and versioned schema |
| Extraction | Apache Tika | Text parsing for supported formats |
| Delivery | Docker Compose, Nginx | Local service orchestration and reverse proxy |

## API overview

The API is rooted at /api/v1. Document endpoints require HTTP Basic authentication. Write requests require the X-DocMind-Request: 1 header.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /health | Service status |
| GET | /documents | List workspace documents |
| POST | /documents | Upload a multipart file in the file field |
| GET | /documents/{id} | Retrieve document metadata |
| GET | /documents/{id}/content | Retrieve extracted text |
| GET | /documents/{id}/export | Export full extracted text as Markdown |
| GET | /documents/{id}/context | Export compact Markdown with an optional maxCharacters parameter |

The default context budget is 8,000 characters. Duplicate uploads return HTTP 409. The default upload limit is 50 MB.

## Privacy and security

The local deployment binds the web interface to the loopback address. PostgreSQL is available on the Docker network. The application uses a configured account, BCrypt password verification and a custom header for write requests. Browser credentials are held in memory. Processing does not call an external AI service.

This is a single-account MVP. Public deployment would require TLS, stronger identity and authorization controls, parser isolation, malware scanning, rate limits, quotas, monitoring and tested backups.

## Current capabilities and boundaries

**Implemented** — Document upload, fingerprinting, duplicate detection, text extraction, metadata storage, library browsing, full and compact Markdown export, and containerized local deployment.

**Planned** — OCR for scanned pages, chart and diagram interpretation, structured spreadsheet and formula extraction, page-level provenance, semantic summarization, background processing and multi-user authorization.

Image-only files may produce no extracted text. The current implementation does not interpret visual content or guarantee that every fact survives compression. Review the original document when completeness matters.

## Validation

The deployed MVP passed three automated tests. Local checks verified health, authentication, a text upload, compact export and duplicate detection. These checks do not establish extraction accuracy across every supported file format.

## Development roadmap

- Introduce OCR with page-level references and confidence indicators.
- Preserve spreadsheet cells, formulas and chart relationships.
- Evaluate semantic extraction against representative documents and measure factual coverage.
- Add asynchronous processing, retry handling and operational metrics.
- Introduce workspace-level authorization and deployment hardening.

## Repository scope

This repository is a public technical showcase. Application source, deployment secrets and private documents are kept outside this repository. The documentation describes the implemented MVP and its planned evolution.

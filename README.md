# DocMind AI

**Local-first document intelligence for AI-ready context**

DocMind AI is a locally deployed document workspace that extracts available text from uploaded files and exports compact Markdown context for downstream AI applications.

## Problem and approach

Long PDFs, reports and spreadsheets can consume a model's context window. Manual copying can lose source information. DocMind AI keeps originals available and produces smaller, portable context files through a deterministic local selection process.

1. **Intake** — An authenticated user uploads a supported document.
2. **Fingerprint** — The backend computes a SHA-256 hash and checks for duplicates.
3. **Extract** — Apache Tika parses available text. Originals and extracted text are stored locally.
4. **Organize** — PostgreSQL records metadata, status and extraction warnings.
5. **Select** — A local selector ranks passages within a character budget.
6. **Export** — Markdown includes source metadata and selected passages.

Character budgets do not guarantee a model's token count. Selection can omit important information.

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
| Web | React, TypeScript, Vite | Sign-in, upload, library and export |
| Backend | Java 21, Spring Boot | REST API and document orchestration |
| Persistence | Spring Data JPA, PostgreSQL, Flyway | Metadata and versioned schema |
| Extraction | Apache Tika | Available text parsing |
| Delivery | Docker Compose, Nginx | Local orchestration and reverse proxy |

## Spring Boot project structure

The application uses a conventional layered package layout rooted at com.docmind.

```text
com.docmind/
  DocMindApplication.java
  config/       Security and application configuration
  controller/   REST request handling
  dto/          API response data models
  entity/       JPA persistence entities
  enums/        Document status values
  exception/    Custom exceptions and global exception handling
  repository/   Spring Data JPA repositories
  service/      Service interfaces and supporting services
    impl/       Service implementations
  util/         Context selection utilities
  validation/   File validation rules
```

The controller delegates to the service interface. The implementation coordinates validation, storage, extraction and persistence. DTOs define the API response independently of JPA entities. Tests mirror the production packages. Flyway migrations live under src/main/resources/db/migration.

The React application separates its entry point, shared layout, authentication and document features. Document API calls, hooks, types and presentation components have dedicated modules.

## API overview

The API is rooted at /api/v1. Document endpoints require HTTP Basic authentication. Write requests require the X-DocMind-Request: 1 header.

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | /health | Service status |
| GET | /documents | List documents |
| POST | /documents | Upload a multipart file in the file field |
| GET | /documents/{id} | Retrieve metadata |
| GET | /documents/{id}/content | Retrieve extracted text |
| GET | /documents/{id}/export | Export full extracted text |
| GET | /documents/{id}/context | Export compact Markdown with optional maxCharacters |

The default context budget is 8,000 characters. Duplicate uploads return HTTP 409. The default upload limit is 50 MB.

## Privacy and security

The local web interface binds to loopback. PostgreSQL stays on the Docker network. The application uses a configured account, BCrypt password verification and a custom header for write requests. Browser credentials remain in memory. Document processing does not call an external AI service.

This is a single-account MVP. Public deployment requires TLS, stronger identity and authorization controls, parser isolation, malware scanning, rate limits, quotas, monitoring and tested backups.

## Capabilities and limitations

**Implemented** — Upload, fingerprinting, duplicate detection, text extraction, metadata storage, library browsing and Markdown export.

**Planned** — OCR, chart and diagram interpretation, structured spreadsheet extraction, page-level provenance, semantic summarization, background processing and multi-user authorization.

Image-only files may yield no text. The current selector does not guarantee that every fact survives compression. Review the original when completeness matters.

## Validation

The layered application passed five automated tests. Health and authenticated access to the existing library were verified after deployment. Earlier checks verified text upload, compact export and duplicate detection. These checks do not establish extraction accuracy across every file format.

## Repository scope

This public repository is a technical showcase. Application source, deployment secrets and private documents are kept outside this repository.

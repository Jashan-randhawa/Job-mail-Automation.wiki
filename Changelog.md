# 📜 Changelog

All notable changes, release versions, and architectural milestones for **Job Mail & WhatsApp Automation**.

---

## v1.4.1 (Current Release)

### Added & Fixed
- **OCI Image Specification Labels**: Added Open Container Initiative (OCI) image source labels (`org.opencontainers.image.source` and `org.opencontainers.image.description`) in both the root `Dockerfile`, `whatsapp-service/Dockerfile`, and `.github/workflows/docker-publish.yml`. This links packages published on GitHub Container Registry (GHCR) directly to the parent GitHub repository.
- **Version Alignment**: Synced root package and WhatsApp microservice manifests to version 1.4.1.

---

## v1.4.0 & v1.3.0 — Multi-Container Orchestration & Packages

### Added
- **Multi-Container Docker Orchestration**: Added root `docker-compose.yml` to launch both `job-mail-backend` (port 3000) and `job-mail-whatsapp` (port 4000) with inter-container DNS networking and persistent volume mounts (`./data`, `./whatsapp-service/data`, `./resume`).
- **Container Images on GHCR**: Built and published Docker images for both services to GitHub Container Registry:
  - `ghcr.io/jashan-randhawa/job-mail-automation:latest`
  - `ghcr.io/jashan-randhawa/whatsapp-service:latest`
- **CLI Executable (`job-mail-automation`)**: Configured `bin` field in `package.json` pointing to `server.js` with `#!/usr/bin/env node`, enabling execution via `npx @jashan-randhawa/job-mail-automation` or global installation.
- **Modular Library Exports**: Exposed modular subpath exports in `package.json` (`.`, `./services/*`, `./persistence/*`, `./config/*`) for programmatic embedding into external automation pipelines.
- **Automated CI/CD Workflows**:
  - `.github/workflows/docker-publish.yml`: Multi-arch Docker Buildx builds and pushes to GHCR.
  - `.github/workflows/npm-publish.yml`: Publishes root and WhatsApp packages to GitHub Packages.
- **Telemetry & Performance**: Integrated `@vercel/analytics` (^2.0.1) and `@vercel/speed-insights` (^2.0.0) into the web dashboard for real-time traffic and Core Web Vitals monitoring.

---

## v1.2.0 — Resilient Groq Generation & Auto-Retry

### Fixed
- **Flaky Groq Generation Handling**: Groq's native `response_format: { type: 'json_object' }` mode occasionally rejected generations server-side before reaching the client (surfacing as `400 Failed to validate JSON`).
  - Added automatic jittered retries (configurable via `GROQ_DRAFT_MAX_ATTEMPTS`, default `3`) in `services/cerebrasService.js` for schema validation failures, rate limits (429), and upstream 5xx errors.
  - Non-retryable errors (e.g. 401 invalid API key) still terminate immediately on the first attempt.
  - Retries append a strict "JSON only" constraint reminder to subsequent prompt iterations.

### Added
- `test/cerebrasServiceRetry.test.js`: Direct client mock test suite verifying retry behaviors on schema failures, 503 errors, retry exhaustion, and immediate fail-fast on 401 unauthorized errors.

---

## v1.1.0 — Server-Side Cooldown & Security Hardening

### Fixed
- **Server-Side Cooldown Enforcement (Path B)**: Migrated the 45-second pacing gap between outreach dispatches from a browser-only timer to server-enforced logic in `api/send-outreach.js`. Tracks `lastSendAt` on warm instances and rejects premature calls with HTTP 429 and `retryAfterMs`.
- **Repository Security (.gitignore)**: Added a comprehensive `.gitignore` ensuring candidate profiles (`profile.json`), resumes (`resume/*.pdf`), queue states (`data/*.json`), and environment secrets (`.env`) are never accidentally committed to public version control.
- **Housekeeping**: Removed stray 1-byte artifact from assets.

### Added
- `test/sendOutreachCooldown.test.js`: Validates that immediate consecutive requests on Path B are rejected with 429 and do not invoke Groq or SMTP sockets until the cooldown elapses.
- Upgraded test runner execution to support Node.js module mocks (`--experimental-test-module-mocks`).

---

## v1.0.0 — Production Recruiter Outreach Platform

Initial tagged production release:
- **Dual Runtime Pipeline**: Express persistent worker (Path A) with atomic file storage alongside stateless Vercel edge streaming (Path B).
- **Intelligent LLM Outreach**: Domain classification (Tech, Sales, Customer Support, Hybrid) and fact-grounded drafting powered by Groq Cloud.
- **De-obfuscating Contact Extractor**: Regex extraction handling standard and obfuscated emails (`[at]`, `[dot]`, spacing) and phone numbers.
- **Pre-Send Safety Gate**: Strict validation blocking hallucinated placeholders (`[Company]`), eligibility mismatches, and malformed responses.
- **Unpooled Gmail SMTP**: Fresh TLS connections per dispatch to prevent socket hang-ups.
- **Baileys WhatsApp Microservice**: On-demand messaging with authentic PDF resume document attachment.
- **Web Dashboard**: Glassmorphic UI with real-time SSE / NDJSON execution ledger and QR pairing viewer.

---

## Pre-v1.0.0 Development Phases

### Phase 10 — WhatsApp Microservice & Dual Runtime Integration
- Swapped headless Puppeteer for lightweight Baileys WebSocket protocol.
- Document resume attachment support via native WhatsApp documents.
- Real-time NDJSON event streaming on Path B.

### Phase 9 — Pre-Send Safety Gate & Placeholder Interception
- Engineered `draftSafety.js` to block template brackets (`[Company]`, `[Role]`).
- Heuristic checks for protected characteristics and mandatory local certifications.
- Added `DRY_RUN` mode writing to `data/drafts.json` for risk-free auditing.

### Phase 8 — Role Classification & Fact Mapping
- Implemented 4-domain classification with dynamic profile fact mapping.
- Added obfuscated email regex parsing.

### Phases 1–7 — Foundation
- Initial Express server, Nodemailer integration, Groq LLM prompt pipelines, and responsive web dashboard.

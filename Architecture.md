# 🏗️ System Architecture

Job Mail & WhatsApp Automation is engineered with a modular, dual-runtime architecture supporting both persistent server orchestration (Path A) and serverless streaming edge execution (Path B), complemented by a dedicated WebSocket microservice for WhatsApp messaging.

---

## ⚖️ Dual Runtime Model

The core outreach engine can execute across two distinct architectural runtimes:

```
                          +------------------------------------------+
                          |        Incoming Outreach Request         |
                          +------------------------------------------+
                                               |
                                               v
                        +----------------------------------------------+
                        |           Dual Runtime Decision              |
                        +----------------------------------------------+
                                       /                \
                                      /                  \
                                     v                    v
                  +-----------------------+     +-------------------------+
                  |  Path A: server.js    |     | Path B: send-outreach.js|
                  |  (Persistent Express) |     | (Serverless Vercel)     |
                  +-----------------------+     +-------------------------+
                  | - In-memory Job Queue |     | - 100% Stateless        |
                  | - Atomic JSON Store   |     | - Real-time NDJSON Stream|
                  | - Batching & Jitter   |     | - Warm Instance Cooldown|
                  | - Pollable Job State  |     | - Auto-terminating      |
                  | - CLI Executable      |     | - Client-side Analytics |
                  +-----------------------+     +-------------------------+
```

### Path A: Express Persistent Server (`server.js`)
- **Queue State Machine**: Incoming requests enter an in-memory job queue with lifecycle states:  
  `queued` → `processing` → `drafting` → `waiting` → `sending` → `sent` (with terminal failures: `rejected`, `draft_failed`, `send_failed`, `send_unknown`).
- **Atomic Persistence**: Queue state is committed atomically to disk via temporary file creation and POSIX rename in `persistence/store.js` (`queue-state.json.tmp` → `queue-state.json`). If the server restarts unexpectedly, pending jobs resume automatically without corruption.
- **Human-like Pacing**: Dispatches in batches of `BATCH_SIZE` (default 3) separated by `BATCH_DELAY_MS` (default 45 min), with randomized inter-message jitter (`MIN_SEND_INTERVAL_MS` of 45s + `SEND_JITTER_MAX_MS` of 20s).
- **Executable CLI & Package**: Provides `bin: { "job-mail-automation": "server.js" }` and exports modular sub-paths (`./services/*`, `./persistence/*`, `./config/*`) for programmatic embedding.

### Path B: Serverless Vercel Function (`api/send-outreach.js`)
- **Stateless Execution**: Operates as an ephemeral serverless function with a 60-second execution window.
- **NDJSON Streaming**: Streams live status events (`{"phase":"queued"}`, `{"phase":"drafting"}`, `{"phase":"sending"}`, `{"phase":"sent"}`) over standard HTTP chunked transfer encoding directly to the web dashboard.
- **Server-Side Cooldown**: Tracks `lastSendAt` at the worker instance level to enforce `POST_SEND_COOLDOWN_MS` (default 45s). Prevents rate limit abuse even if users refresh the page, open multiple tabs, or call the API directly via curl.

---

## 🐳 Multi-Container Architecture (Docker & GHCR)

To run the complete system reliably across diverse environments, both the main backend and WhatsApp services are containerized and published as OCI-compliant images on GitHub Container Registry (GHCR):

```mermaid
flowchart LR
    Client["Browser / API Client"] -->|Port 3000| Backend["Backend Container<br/>(ghcr.io/.../job-mail-automation)"]
    
    subgraph Compose["Docker Compose Network Bridge"]
        Backend -->|Internal HTTP :4000<br/>WHATSAPP_SERVICE_URL| WAService["WhatsApp Container<br/>(ghcr.io/.../whatsapp-service)"]
    end

    WAService -->|WebSocket TLS| WANetwork[("WhatsApp Web Protocol")]
    Backend -->|SMTP Port 587/465| Gmail[("Gmail SMTP Server")]

    subgraph Volumes["Host Persistent Volume Mounts"]
        DataVol[("./data -> /app/data")] -.-> Backend
        ResumeVol[("./resume -> /app/resume")] -.-> Backend
        ResumeVol -.-> WAService
        WASessionVol[("./whatsapp-service/data -> /app/data")] -.-> WAService
    end
```

### Components:
1. **`job-mail-backend`**: Exposes port `3000`, mounts `./data` for queue persistence and `./resume` for PDF attachments.
2. **`job-mail-whatsapp`**: Exposes port `4000`, mounts `./whatsapp-service/data` for Baileys session keys and `./resume` for PDF attachment distribution.
3. **Internal Bridge Network**: Automatically connects the backend to the WhatsApp microservice via DNS name `http://whatsapp-service:4000`.

---

## 🔍 Core Intelligence & Processing Pipeline

```mermaid
flowchart TD
    Post["Raw Hiring Post Text"] --> Extractor["1. Contact Extractor (emailExtractor.js)"]
    Extractor -->|Extracted Email/Phone| Limiter["2. Groq Rate Limiter (groqRateLimiter.js)"]
    Profile[("Candidate Facts (profile.json)")] --> Classifier
    Limiter --> Classifier["3. Classifier & Prompt Engine (cerebrasService.js)"]
    Classifier --> LLM["Groq LLM (openai/gpt-oss-20b)"]
    
    subgraph RetryLoop["Resilient Generation Loop"]
        LLM -->|Schema Error (400) / Rate Limit (429) / 5xx| Retry{"Attempts < GROQ_DRAFT_MAX_ATTEMPTS?"}
        Retry -->|Yes| JitterBackoff["Exponential Jitter Backoff"]
        JitterBackoff --> LLM
        Retry -->|No| FailDraft["draft_failed"]
    end

    LLM -->|Valid JSON Output| SafetyGate["4. Pre-Send Safety Gate (draftSafety.js)"]
    
    SafetyGate -->|Rejected| Abort["Rejection Logged"]
    SafetyGate -->|Approved| Dispatcher{"5. Delivery Dispatcher"}
    
    Dispatcher -->|Email| EmailService["Email Dispatcher (emailService.js)"]
    Dispatcher -->|WhatsApp| WAServiceClient["WhatsApp Service Client (whatsappService.js)"]
```

### 1. Contact Extraction (`services/emailExtractor.js`)
Ingests arbitrary raw text from job posts and performs multi-pattern regex extraction:
- Standard RFC 5322 email matching.
- Obfuscated syntax decoding: `name [at] domain [dot] com`, `name (at) domain . com`.
- Spaced token reconciliation: `name @ domain . com`.
- International E.164 phone number extraction for WhatsApp channels.

### 2. Resilient Drafting Engine (`services/cerebrasService.js`)
- **Domain Verticals**: Classifies the position into **Technical**, **Sales & Business Development**, **Customer Support**, or **General Hybrid**.
- **Dynamic Fact Mapping**: Resolves relevant candidate bullet points matching the classified domain from `profile.json`.
- **Fault-Tolerant Retry Loop**: Automatically recovers from Groq JSON schema validation rejections (HTTP 400), rate limits (429), server errors (5xx), and missing subject/body up to `GROQ_DRAFT_MAX_ATTEMPTS` (default 3) with randomized exponential backoff.

### 3. Pre-Send Safety Gate (`services/draftSafety.js`)
Every generated draft must satisfy 4 safety assertions before initiating any outbound network socket:
1. **Placeholder Rejection**: Intercepts un-interpolated template brackets (`/[[^]]{1,40}]/`), such as `[Company]`, `[Hiring Manager]`, or `[Role]`.
2. **Eligibility Guardrails**: Checks whether the job post demands non-negotiable requirements (e.g., local security clearances or specific certifications) that the candidate profile does not possess.
3. **Length Boundaries**: Verifies body length is valid (minimum 50 characters, typically 250–2,500 characters).
4. **Subject Integrity**: Ensures the subject line is non-empty and formatted appropriately.

### 4. Email Dispatcher (`services/emailService.js`)
- **Unpooled Nodemailer Transports**: Configured with `pool: false` to ensure a fresh, clean TLS handshake on every outbound email, eliminating stale connection socket drops on Gmail SMTP.
- **Resume Attachment**: Resolves candidate resume from `RESUME_PATH` and delivers it as an authentic PDF MIME attachment.
- **Dry-Run Logging**: Appends candidate outreach drafts to `DRY_RUN_LOG_PATH` (`data/drafts.json`) when `DRY_RUN=1`.

### 5. WhatsApp Client & Microservice (`whatsappService.js` & `whatsapp-service/`)
- Talks to the Baileys microservice via HTTP (`WHATSAPP_SERVICE_URL`) using an `x-api-key` header.
- Automatically handles timeout management (`WHATSAPP_API_TIMEOUT_MS`) and status polling.

---

## 🗄️ Persistence Layer (`persistence/store.js`)

To prevent JSON corruption during power loss or server restarts, state transitions are written using an atomic two-phase write pattern:
1. Write the full serialized state to a temporary file (`queue-state.json.tmp`).
2. Flush file descriptors to physical storage.
3. Perform atomic filesystem rename (`fs.renameSync` / `fsp.rename`) over the target file (`queue-state.json`).
4. On startup, orphaned jobs in transient states (`processing`, `drafting`, `sending`) are cleanly detected and restored to retryable or terminal states.

---

## 📈 Client Telemetry & Analytics

The public frontend (`public/index.html` and `public/js/`) incorporates:
- **`@vercel/analytics`**: Real-time page view and interaction event logging.
- **`@vercel/speed-insights`**: Core Web Vitals performance tracking (FCP, LCP, CLS, FID) to ensure responsive dashboard operation.

---

## 🛡️ Admin Observability & Safety Architecture

The system incorporates an isolated administrative control plane decoupled from the public candidate/user dashboard:

```mermaid
flowchart TD
    Client["Admin Client (/admin)"] -->|Auth Token / Cookie| Auth["1. Admin Auth & Rate Limiter<br/>(adminAuthMiddleware)"]
    
    subgraph CoreEngine["Server Core (server.js)"]
        Auth --> DiagnosticRouter["2. Admin API Router (/api/admin/*)"]
        
        DiagnosticRouter --> Invariants["3. Queue Invariants Checker<br/>(checkQueueInvariants)"]
        DiagnosticRouter --> StuckDetector["4. Stuck Job Detector<br/>(stateEnteredAt Thresholds)"]
        DiagnosticRouter --> RecoveryEngine["5. Ambiguous Send Resolver<br/>(send_unknown State Machine)"]
        DiagnosticRouter --> ServiceProbe["6. External Service Probes<br/>(transporter.verify)"]
        
        subgraph RingBuffers["In-Memory Operational Ring Buffers"]
            EventsBuf[("systemEvents Ring Buffer (500 items)<br/>auth_rate_limit, worker_start, stale_recovered")]
            AuditBuf[("adminActions Audit Trail (200 items)<br/>retries, manual resolutions, operator notes")]
        end
        
        DiagnosticRouter --> RingBuffers
        
        subgraph MemoryControl["Memory Retention Controller"]
            Pruner["pruneOldJobs & pruneOldBatches<br/>(Strictly terminal jobs only; protects active work)"]
        end
        
        DiagnosticRouter --> MemoryControl
    end
```

### Key Architectural Safeguards:
1. **Administrative Boundary**: All `/api/admin/*` endpoints pass through `adminAuthMiddleware`, which evaluates `ADMIN_TOKEN`. Repeated authentication failures result in progressive delays and rate-limiting blocks (`429 Too Many Requests`).
2. **Secrets & Privacy Sanitizer**: Responses generated by `server.js` systematically redact passwords, private tokens, API keys, and auth headers, replacing them with `●●●●●●●●`. Recipient emails are masked (`j***@example.com`).
3. **Queue Invariant Engine**: Regularly inspects internal queue collections (`queuedJobIds`, `jobs`, `batches`) for structural anomalies (orphan jobs, queue mismatches, timestamp deficiencies) and returns detailed health metrics and sample IDs.
4. **Ambiguous Send State Machine**: Destructive operations are disallowed on `send_unknown` jobs. The state machine permits transitions only to `sent-confirmed` (marked delivered) or `queued` (re-queued), requiring an operator audit note and emitting an event to `adminActions`.
5. **Bounded In-Memory Footprint**: Memory usage is constrained by configurable limits (`JOB_RETENTION_LIMIT=1000`, `BATCH_RETENTION_LIMIT=500`). The pruning routine evicts exclusively from terminal statuses, ensuring active jobs are never dropped during high memory pressure.

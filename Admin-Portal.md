# 🛡️ Admin Portal & Operational Observability

The **Admin Portal** (`/admin` or `/admin.html`) provides a dedicated, real-time operations console for monitoring, diagnosing, and safely resolving issues in the recruiter outreach pipeline.

---

## 🔒 1. Access Control & Security Modes

### Authentication
The admin portal and all `/api/admin/*` endpoints are protected by an administrative token configured via the `ADMIN_TOKEN` environment variable.

Supported authentication methods:
- **Authorization Header**: `Authorization: Bearer <ADMIN_TOKEN>`
- **Query Parameter**: `?token=<ADMIN_TOKEN>`
- **Cookie**: `admin_token=<ADMIN_TOKEN>`

### Security Modes
- **Protected Mode** (`ADMIN_TOKEN` is set):
  - All admin endpoints require valid authentication.
  - Failed authentication attempts trigger progressive delays and rate limiting.
  - Exceeding the failure limit returns HTTP `429 Too Many Requests` with a `Retry-After` header.
- **Unprotected Mode** (`ADMIN_TOKEN` is unset or empty):
  - Requests are permitted for quick local prototyping.
  - A persistent, prominent yellow security banner warns: **"Security Warning: Admin portal is running in UNPROTECTED mode. Set ADMIN_TOKEN in your environment."**

### Privacy & Secrets Sanitization
- **Secrets Masking**: Database credentials, SMTP passwords, Groq API keys, and auth headers are automatically stripped and replaced with `●●●●●●●●` in all API responses.
- **Recipient Masking**: Candidate and recruiter email addresses are partially masked (`j***@example.com`) across queue tables and drawers to prevent accidental visual data leakage during demos or screen sharing.

---

## 🖥️ 2. The 5 Specialized Operational Views

The portal interface is structured into five distinct operational tabs:

```
[ 📋 Live Queue ]  [ 🩺 Diagnostics ]  [ 🔄 Recovery ]  [ ⚡ Services ]  [ 📜 System Events ]
```

### 1. 📋 Live Queue & Worker Diagnostics
Provides real-time visibility into active queue processing and worker health:
- **Authoritative FIFO Queue**: Rendered strictly according to internal `queueIds` and batch assignments, matching the server's exact dispatch execution order.
- **Worker Status Indicator**:
  - `idle`: Worker is waiting for incoming jobs.
  - `working`: Actively drafting or sending outreach messages (displays active job ID and heartbeat).
  - `stalled`: Worker has been active without progress beyond timeout thresholds.
- **Process Uptime & Restart Detection**: Displays server startup timestamp (`processStartedAt`). If uptime is under 5 minutes, displays a "Recent Process Restart" banner informing the operator that crash recovery routines may be underway.

### 2. 🩺 Diagnostics & Invariant Integrity
Automated health-checking that detects state corruption before it impacts outbound outreach:
- **Queue Invariants Checker**:
  - Detects orphan jobs (present in memory but missing from queue and batch structures).
  - Detects missing timestamp fields (`createdAt`, `stateEnteredAt`).
  - Detects queue mismatches (terminal jobs lingering in active queues).
  - Detects batch disassociations (jobs assigned to non-existent batches).
  - Outputs sample job IDs for immediate operator inspection.
- **Stuck Job Detection**: Compares job duration in its current phase against predefined safety limits:
  - `drafting`: Flagged if exceeding 30s.
  - `waiting`: Flagged if waiting for global slot exceeds 60s.
  - `sending`: Flagged if SMTP transmission exceeds 60s.
  - `processing`: Flagged if total processing lock exceeds 120s.

### 3. 🔄 Recovery & Ambiguous Send Resolution
Incident management and safe retry tooling:
- **Grouped Failure Classes**: Jobs are categorized by failure nature:
  - `draft`: Groq schema validation failure or unrecoverable prompt error.
  - `rejected`: Pre-send safety gate failure (placeholders, eligibility mismatch).
  - `send`: SMTP delivery failure or connection timeout.
  - `unknown-send`: Dispatched to SMTP socket but dropped before receiving delivery confirmation.
- **Repeated Failure Alert**: If 3 or more consecutive failures occur within the same class, a persistent diagnostic banner alerts operators to potential systemic issues (e.g., SMTP credential expiration, LLM quota depletion).
- **Check Inbox Safe State Machine (`send_unknown`)**:
  - Instead of destructive actions or blind retries that risk spamming recruiters with duplicate applications, ambiguous jobs enter the "Check Inbox" view.
  - Operators can resolve ambiguous jobs via two non-destructive actions:
    1. **Mark Delivered (`sent-confirmed`)**: Transitions job to a terminal sent state when verified in the Gmail Sent folder.
    2. **Re-queue (`queued`)**: Re-enqueues the job at the back of the queue when confirmed not sent.
  - **Mandatory Audit Note**: Every resolution requires an explanation note (e.g., *"Verified in Gmail Sent folder at 10:30"*), recorded immutably in the administrative audit log.

### 4. ⚡ Services Health & Live Probes
Status monitoring for external downstream dependencies:
- **Standardized Health Matrix**:
  - `healthy`: Configured and recent operations succeeded.
  - `configured`: Environment credentials detected, awaiting first request or verification.
  - `degraded`: Intermittent failures or rate-limiting detected.
  - `offline`: Required credentials missing, connection refused, or unrecoverable authentication errors.
- **Live SMTP Transporter Probe**: Interactive "Test Connection" button invoking `POST /api/admin/services/email/test`, which performs a live `transporter.verify()` against Gmail SMTP servers and returns measured round-trip latency.

### 5. 📜 System Events & Audit Trail
- **System Events Ring Buffer (500 entries)**: Records high-level operational milestones including worker startups, worker shutdowns, authentication rate-limit triggers, and stale job sweep recoveries.
- **Admin Actions Audit Trail (200 entries)**: Records all operator-initiated actions (manual retries, ambiguous send resolutions) with timestamps and operator notes.

---

## 💾 3. Memory Retention & Bounds

To ensure the Node.js process operates with predictable memory consumption across long-running deployments, state retention is strictly bounded:
- **Job Retention Limit (`JOB_RETENTION_LIMIT`)**: Default `1,000` jobs.
- **Batch Retention Limit (`BATCH_RETENTION_LIMIT`)**: Default `500` batches.
- **Protected Active State**: The pruning algorithm (`pruneOldJobs`) only selects from terminal statuses (`sent`, `sent-confirmed`, `rejected`, `draft_failed`, `send_failed`). Active (`processing`, `drafting`, `waiting`, `sending`) and queued jobs are strictly protected from eviction.
- **On-Demand Detail Lazy-Loading**: Lightweight summaries are served in list endpoints (`GET /api/admin/overview`), while full draft texts and prompts are fetched on-demand via `GET /api/admin/jobs/:id`.

---

## ⚡ 4. Client Hardening & Resilience

The admin frontend (`public/js/admin.js`) is hardened for enterprise reliability:
- **Exponential Backoff Polling**: Polling operates on a 3-second base interval. If the server becomes temporarily unreachable, the interval backs off exponentially (3s → 6s → 12s → 24s → 30s cap). Upon reconnecting, it resets immediately to 3 seconds.
- **Persistent Connection Banner**: Displays an alert banner after 3 consecutive polling failures informing the operator of lost connectivity.
- **Tab Visibility Awareness**: Pauses background polling when the browser tab is hidden (`document.visibilityState === 'hidden'`) to conserve client and server resources, resuming immediately when the tab is focused.
- **Accessibility & Responsiveness**:
  - High-contrast 2px visible focus rings for keyboard navigation.
  - `aria-live="polite"` announcements for asynchronous notifications.
  - Responsive mobile drawer adapting to a slide-up bottom sheet on small viewports (<480px).

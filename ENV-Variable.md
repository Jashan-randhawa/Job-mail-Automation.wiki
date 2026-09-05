# Environment Variables

Copy `.env.example` to `.env` and fill in at minimum the three required variables. Everything else has a working default.

> Startup only **warns** (doesn't crash) if `GROQ_API_KEY`, `EMAIL_USER`, or `EMAIL_APP_PASSWORD` are missing — but every job/request fails until they're set.

## Required

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | Auth for Groq's OpenAI-compatible API |
| `EMAIL_USER` | Gmail address to send from |
| `EMAIL_APP_PASSWORD` | Gmail App Password (not your normal password) |

## Drafting

| Variable | Default | Purpose |
|---|---|---|
| `GROQ_MODEL` | `openai/gpt-oss-20b` | Any model in your Groq account's catalog |
| `GROQ_RPM_LIMIT` / `GROQ_TPM_LIMIT` | `30` / `8000` | Per-minute request/token caps the rate limiter paces against — match to your actual Groq plan/model |

## Sending

| Variable | Default | Purpose |
|---|---|---|
| `RESUME_PATH` | `./resume/resume.pdf` | Where the resume PDF lives |
| `REPLY_TO_EMAIL` | same as `EMAIL_USER` | Reply-to address if different from the sending address |
| `DRY_RUN` / `DRY_RUN_LOG_PATH` | off / `./data/drafts.json` | Draft-only mode — see [Getting Started](Getting-Started#6-turn-on-dry-run-mode-for-your-first-pass) |

## Candidate Profile Overrides

Normally you don't touch these — put your real data in `profile.json` instead (gitignored; copy `profile.example.json` to start). These exist as per-field overrides mainly for a one-off deploy where you don't want to ship a `profile.json` at all.

| Variable | Default | Purpose |
|---|---|---|
| `CANDIDATE_NAME` | built-in default | Overrides the "From" display name and resume filename without a `profile.json` |
| `CONTACT_EMAIL` | falls back to `EMAIL_USER` | Public contact email shown in the signature |
| `CONTACT_PHONE` / `PORTFOLIO_LINK` / `GITHUB_LINK` / `LINKEDIN_LINK` | built-in defaults | Per-field overrides for the signature block |
| `DEGREE` / `GRADUATION_YEAR` / `AVAILABILITY` | built-in defaults | Filled into the drafting prompt's logistics paragraph — keep current as your status changes |
| `RESUME_ATTACHMENT_FILENAME` | built-in default | Filename the resume is attached as (separate from `RESUME_PATH`, which is where it's read from) |
| `PROFILE_PATH` | `./profile.json` | Override where the profile JSON is read from |

## Path A — Batching & Send Pacing (`server.js`)

| Variable | Default | Purpose |
|---|---|---|
| `MIN_SEND_INTERVAL_MS` / `SEND_JITTER_MAX_MS` | `45000` / `20000` | Minimum gap + random jitter between sends *within* a processing batch |
| `BATCH_SIZE` | `3` | Jobs per batch |
| `BATCH_DELAY_MS` | `2700000` (45 min) | Delay between a batch locking and it becoming eligible to send |
| `ORPHAN_BATCH_TIMEOUT_MS` | `7200000` (2h) | If a batch never fills, promote it anyway after this long |
| `QUEUE_PERSIST_PATH` | `./data/queue-state.json` | Where queue/batch state is persisted between restarts |
| `QUEUE_PERSIST_DEBOUNCE_MS` | `250` | Minimum gap between persisted writes |
| `JOB_RETENTION_LIMIT` / `BATCH_RETENTION_LIMIT` | `1000` / `500` | Oldest-terminal-first cap on completed jobs/batches kept in memory |
| `JOB_EVENT_LIMIT` / `JOB_LIST_LIMIT` | `50` / `100` | Per-job event history cap, and max jobs returned by the list endpoint |
| `DRAFT_TIMEOUT_MS` / `SEND_TIMEOUT_MS` | `60000` / `60000` | Per-phase timeout for drafting and sending a single job |
| `WAIT_TIMEOUT_MS` / `JOB_PROCESSING_TIMEOUT_MS` | `600000` / `300000` | Timeout while a job waits for its send slot, and overall stale-job cutoff |
| `STALE_SWEEP_INTERVAL_MS` | `15000` | How often the independent stale-job sweep runs |
| `ESTIMATED_DRAFT_SECONDS` / `ESTIMATED_SEND_SECONDS` | `20` / `10` | Rough per-phase seconds used only to estimate a job's ETA in the UI |

## Path B — Send Pacing (`api/send-outreach.js`, Vercel)

| Variable | Default | Purpose |
|---|---|---|
| `POST_SEND_COOLDOWN_MS` | `45000` | Minimum gap between sends, enforced server-side with a `429` (see [Architecture](Architecture#path-b--apisend-outreachjs-vercel-serverless)) |

## Local Server

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `3000` | Local server port (Path A only) |
| `NODE_ENV` | — | Set to `test` to suppress `server.js`'s own `app.listen()` (used by the test suite) |

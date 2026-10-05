# ⚙️ Environment Variables Reference

Complete guide to all environment variables supported across the backend server (`server.js`), serverless functions (`api/send-outreach.js`), and the WhatsApp microservice (`whatsapp-service/server.js`).

---

## 🌐 1. Core Server & Runtime Configuration

Configured in root `.env` or container environment:

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `PORT` | Number | `3000` | Local HTTP port for the main Express server and web dashboard |
| `NODE_ENV` | String | `development` | Application runtime mode (`development`, `production`, `test`) |
| `CLIENT_URL` | String | `http://localhost:3000` | Allowed CORS origin for API requests |
| `ADMIN_TOKEN` | String | *Empty / Unset* | Bearer token secret to authenticate Admin Portal (`/admin`) and `/api/admin/*` endpoints. If unset, portal displays an UNPROTECTED security warning banner |
| `RESUME_PATH` | String | `./resume/resume.pdf` | Path to candidate PDF resume attached to outgoing emails and WhatsApp |
| `PROFILE_PATH` | String | `./profile.json` | Path to candidate JSON profile file containing personal facts |

---

## 🤖 2. Groq LLM & Resilience Configuration

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `GROQ_API_KEY` | String | *Required* | API key from [Groq Cloud Console](https://console.groq.com) |
| `GROQ_MODEL` | String | `openai/gpt-oss-20b` | Target LLM model hosted on Groq Cloud |
| `GROQ_DRAFT_MAX_ATTEMPTS` | Number | `3` | Maximum automatic retry attempts for Groq schema validation errors (400), rate limits (429), and 5xx errors with jittered backoff |
| `GROQ_RPM_LIMIT` | Number | `30` | Maximum API requests allowed per minute in sliding window |
| `GROQ_TPM_LIMIT` | Number | `6000` | Maximum token budget consumed per minute (adjust to `20000` for paid tiers) |

---

## 📧 3. Gmail SMTP Delivery & Dry-Run Mode

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `EMAIL_USER` | String | *Required* | Sender Gmail address (e.g. `your.name@gmail.com`) |
| `EMAIL_APP_PASSWORD` | String | *Required* | 16-character Google App Password generated with 2FA enabled |
| `REPLY_TO_EMAIL` | String | `EMAIL_USER` | Optional alternative Reply-To email address |
| `CONTACT_EMAIL` | String | `EMAIL_USER` | Optional fallback contact email injected into outreach prompts |
| `DRY_RUN` | String/Number | `0` | When set to `1` or `true`, validates drafts and logs them to disk without sending real emails or WhatsApp messages |
| `DRY_RUN_LOG_PATH` | String | `./data/drafts.json` | Destination path where dry-run drafts are appended for tone auditing |

---

## ⏱️ 4. Queue, Batching & Pacing (Path A & Path B)

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `BATCH_SIZE` | Number | `3` | Number of emails sent in one active batch on Path A |
| `BATCH_DELAY_MS` | Number | `2700000` (45 min) | Delay between consecutive batches on Path A |
| `MIN_SEND_INTERVAL_MS` | Number | `45000` (45s) | Minimum pacing delay between individual sends in a batch |
| `SEND_JITTER_MAX_MS` | Number | `20000` (20s) | Maximum randomized jitter added to each send interval |
| `POST_SEND_COOLDOWN_MS` | Number | `45000` (45s) | Server-side cooldown delay enforced on warm Vercel serverless instances (Path B) |
| `QUEUE_PERSIST_PATH` | String | `./data/queue-state.json` | Atomic state storage path for in-memory queue |
| `QUEUE_PERSIST_DEBOUNCE_MS` | Number | `250` | Debounce interval for disk flush operations |
| `DRAFT_TIMEOUT_MS` | Number | `30000` | Timeout threshold for draft generation before flagging as stalled |
| `SEND_TIMEOUT_MS` | Number | `30000` | Timeout threshold for SMTP send before flagging as stalled |
| `JOB_PROCESSING_TIMEOUT_MS` | Number | `120000` | Overall timeout for active job processing |
| `STALE_SWEEP_INTERVAL_MS` | Number | `60000` | Periodic background interval to recover orphaned or stalled jobs |
| `JOB_RETENTION_LIMIT` | Number | `1000` | Maximum terminal historical jobs kept in memory before oldest-completed eviction (active & queued jobs protected) |
| `BATCH_RETENTION_LIMIT` | Number | `500` | Maximum completed/empty batch records retained in memory |

---

## 🔗 5. WhatsApp Client Connection (Main Server -> WhatsApp Microservice)

Configured in the root application `.env` to communicate with the WhatsApp service:

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `WHATSAPP_SERVICE_URL` | String | `http://localhost:4000` | Base URL of the WhatsApp microservice (in Docker: `http://whatsapp-service:4000`) |
| `WHATSAPP_API_KEY` | String | *Required if enabled* | Shared secret sent in `x-api-key` header to authenticate with microservice |
| `WHATSAPP_API_TIMEOUT_MS` | Number | `35000` (35s) | Timeout for standard HTTP requests to WhatsApp service |
| `WHATSAPP_JOB_TIMEOUT_MS` | Number | `600000` (10 min) | Max time allowed for WhatsApp queue job resolution |
| `WHATSAPP_POLL_MS` | Number | `3000` (3s) | Polling interval for WhatsApp worker checks |

---

## 💬 6. WhatsApp Microservice Configuration (`whatsapp-service/.env`)

Variables loaded by the standalone microservice:

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `PORT` | Number | `4000` | HTTP port for the WhatsApp Express service |
| `WHATSAPP_API_KEY` | String | *Required* | Shared secret verified against `x-api-key` request header |
| `WHATSAPP_SESSION_DIR` | String | `./data/wa-session` | Directory where Baileys multi-file authentication keys are stored |
| `WHATSAPP_PERSIST_PATH` | String | `./data/sent-contacts.json` | Path to JSON log recording previously contacted phone numbers |
| `RESUME_ATTACHMENT_FILENAME` | String | `Jashanpreet_Singh_Resume.pdf` | Document title presented when attaching candidate resume PDF |
| `WHATSAPP_WATCHDOG_STALL_MS` | Number | `180000` (3 min) | Self-exit watchdog threshold if socket hangs without progress during pairing |
| `WHATSAPP_LOG_LEVEL` | String | `warn` | Pino logger verbosity (`trace`, `debug`, `info`, `warn`, `error`) |
| `WHATSAPP_PHONE_OVERRIDE` | String | *None* | Test override: reroutes all outgoing messages to this phone number |

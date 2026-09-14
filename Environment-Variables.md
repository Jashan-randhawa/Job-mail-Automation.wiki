# ⚙️ Environment Variables Reference

Complete guide to all environment variables used by the backend server, Vercel function, and WhatsApp microservice.

---

## 🌐 Core Server & Runtime Variables

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `PORT` | Number | `3000` | Local HTTP port for the Express application |
| `NODE_ENV` | String | `development` | Application runtime mode (`development` / `production` / `test`) |
| `CLIENT_URL` | String | `http://localhost:3000` | Allowed CORS origin for API requests |
| `RESUME_PATH` | String | `./resume/resume.pdf` | Path to candidate PDF resume attached to emails and WhatsApp |
| `PROFILE_PATH` | String | `./profile.json` | Path to candidate JSON profile file |

---

## 🤖 Groq LLM Configuration

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `GROQ_API_KEY` | String | *Required* | API key from Groq Cloud Console |
| `GROQ_MODEL` | String | `openai/gpt-oss-20b` | Target LLM model hosted on Groq Cloud |
| `GROQ_RPM_LIMIT` | Number | `30` | Maximum API requests allowed per minute |
| `GROQ_TPM_LIMIT` | Number | `20000` | Maximum token budget consumed per minute |

---

## 📧 Gmail SMTP Email Dispatch

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `GMAIL_USER` | String | *Required* | Sender Gmail address (e.g. `you@gmail.com`) |
| `GMAIL_APP_PASS` | String | *Required* | 16-character Google App Password (spaces optional) |
| `EMAIL_FROM_NAME` | String | Candidate Name | Display name appearing in the recruiter's inbox |

---

## ⏱️ Queue, Pacing & Safety (Path A)

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `DRY_RUN` | Boolean | `true` | When `true`, writes drafts to JSON without sending real outreach |
| `BATCH_SIZE` | Number | `3` | Number of emails sent in one active batch |
| `BATCH_DELAY_MS` | Number | `60000` | Delay (in ms) between consecutive batches |
| `MIN_ITEM_DELAY_MS` | Number | `5000` | Minimum randomized jitter between items in a batch |
| `MAX_ITEM_DELAY_MS` | Number | `15000` | Maximum randomized jitter between items in a batch |
| `POST_SEND_COOLDOWN_MS` | Number | `30000` | Serverless cooldown delay for Path B |

---

## 💬 WhatsApp Microservice Variables

Configured in `whatsapp-service/.env`:

| Variable | Type | Default | Description |
|---|---|:---:|---|
| `PORT` | Number | `3001` | Port for the standalone WhatsApp Express service |
| `WHATSAPP_API_KEY` | String | *Optional* | Shared secret checked via `x-api-key` header |
| `WHATSAPP_SESSION_DIR` | String | `./session` | Directory where Baileys authentication keys are persisted |
| `WHATSAPP_PHONE_OVERRIDE` | String | *None* | Test override: reroutes all WhatsApp dispatches to this number |

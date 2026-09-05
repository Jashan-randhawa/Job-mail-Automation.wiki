# Architecture

## Request Lifecycle

```
┌──────────────┐    ┌───────────────┐    ┌───────────────┐    ┌──────────────┐    ┌────────────┐
│ 1. Paste post │ →  │ 2. Extract    │ →  │ 3. LLM drafts │ →  │ 4. Safety    │ →  │ 5. Send +  │
│   + email     │    │   email addr  │    │   the email   │    │   gate       │    │   attach   │
│  (optional)   │    │  (if omitted) │    │  (Groq LLM)   │    │              │    │   resume   │
└──────────────┘    └───────────────┘    └───────────────┘    └──────────────┘    └────────────┘
```

1. **Paste a post.** If the pasted text contains a contact email — plain (`hr@acme.com`) or de-obfuscated (`hr [at] acme [dot] com`) — the **Recipient** field auto-fills client-side. A manually entered address always wins over auto-detection, both in the browser and again server-side as a fallback if the field is left blank.
2. **Draft.** An LLM (via Groq's OpenAI-compatible API, default model `openai/gpt-oss-20b`) extracts the concept behind the post, classifies the role type, and writes a subject + body using only the matching fact block(s) from your profile.
3. **Safety gate.** The draft is rejected if it's empty, missing a subject, suspiciously short, contains leftover placeholder text (like `[Company]`), or is flagged for an eligibility mismatch.
4. **Send.** If it passes, the email goes out via Gmail SMTP with your resume attached, as HTML with a plain-text fallback.
5. **Track.** How this works depends on which deployment path you're running — see below.

## Two Independent Implementations

This repo ships **two backends** sharing `config/`, `services/`, and the frontend under `public/`. They are **not interchangeable** — pick one per environment.

### Path A — `server.js` (persistent server)

For Render, Railway, Fly.io, a VPS, or local `npm start`.

- A single Express app holds an **in-memory FIFO job queue**, a **batching layer**, and a background worker (single-worker pacing loop — jobs draft and send one at a time, not concurrently), all driven by a `setInterval` sweep.
- Jobs move through explicit states:
  `queued → processing → drafting → waiting → sending → sent`
  (terminal failures: `draft_failed`, `send_failed`, `send_unknown`, `rejected`)
- **Jobs send in batches, not one at a time.** New jobs assemble into a batch of `BATCH_SIZE` (default 3). Once full — or after `ORPHAN_BATCH_TIMEOUT_MS` (default 2h) without filling — it locks and becomes eligible `BATCH_DELAY_MS` later (default 45 min). Only one batch processes at a time, in arrival order. Within a processing batch, sends are still individually paced: `MIN_SEND_INTERVAL_MS` (default 45s) plus random jitter (`SEND_JITTER_MAX_MS`, default 20s) between sends.
- The frontend polls `GET /api/status/:jobId` every 3s per job for live position/ETA/status. `GET /api/jobs` gives worker state + a batch summary.
- **Persistence**: queue/batch state is written to a JSON file (`QUEUE_PERSIST_PATH`, default `data/queue-state.json`) after every state change, debounced (`QUEUE_PERSIST_DEBOUNCE_MS`, default 250ms). On startup, any batch that matured while the process was down is evaluated immediately.
- **Self-healing**: an independent stale-job sweep (`STALE_SWEEP_INTERVAL_MS`, default 15s) recovers anything stuck past its processing timeout.

### Path B — `api/send-outreach.js` (Vercel serverless)

For Vercel, using the function under `api/`.

- **No queue, no database.** Every request to `POST /api/send-outreach` drafts *and* sends its own email, start to finish, inside that one function invocation.
- The response is **streamed, newline-delimited JSON**: the client reads a line per phase as it happens — `queued → drafting → drafted → sending → sent` (or a failure phase) — instead of waiting on one opaque response.
- HTTP status is always `200` once streaming starts; success/failure is carried in the final event's `phase` field. Input validation and the send-cooldown check (below) still fail fast with a normal 4xx JSON response before any streaming begins.
- **Send pacing is enforced server-side** (as of v1.1.0): `api/send-outreach.js` tracks the timestamp of the last successful send and rejects an early request with `429` + `retryAfterMs`, before any Groq/Gmail call is made. Configurable via `POST_SEND_COOLDOWN_MS` (default 45s). This lives in a plain in-memory variable scoped to whichever serverless instance is warm — strong for the common single-user case, not a hard cross-instance guarantee. See the code comment above `POST_SEND_COOLDOWN_MS` in `api/send-outreach.js` for the full explanation and what to swap in if you need a stronger guarantee (Vercel KV / Upstash with atomic read-and-set).
- "Retry" just means resubmitting the same post text — there's no job id to retry against.
- `vercel.json` sets `maxDuration: 60` on `api/send-outreach.js` since drafting + sending both have to complete inside one request.

## The Drafting Engine

`services/cerebrasService.js` (named for historical reasons — the actual provider is Groq) builds the prompt from `config/profile.js`'s fact blocks, calls Groq's OpenAI-compatible API, and parses the structured response (concept, subject, body, optional `eligibilityFlag`). Role classification picks which fact block(s) — `techFacts`, `salesFacts`, `customerCareFacts` — the model is allowed to draw from, so a sales-role email doesn't read like a copy-pasted engineering pitch.

If a post states an eligibility criterion tied to a protected characteristic that the candidate doesn't meet, the model is instructed to flag it (`eligibilityFlag`) rather than draft a work-around email. `services/draftSafety.js` treats that flag as an automatic rejection.

## Rate Limiting Groq Calls

`services/groqRateLimiter.js` gates outbound Groq calls with a sliding 60-second window over both requests and tokens (`GROQ_RPM_LIMIT`, `GROQ_TPM_LIMIT`). Reservations are made with a conservative worst-case token estimate before the call, then reconciled down to real usage from the response. Defaults match Groq's published Free plan limits for `openai/gpt-oss-20b`.

## Email Sending

`services/emailService.js` uses Nodemailer over Gmail SMTP, **intentionally unpooled** — a pooled connection can go stale after Gmail closes it server-side, and the next send just hangs on the dead socket until the send timeout kills it. Opening a fresh connection per send costs a little latency but is what's actually reliable here.

## Frontend / Backend Compatibility

`public/js/main.js` is served by both paths and branches on the response's `Content-Type`:

- `application/x-ndjson` → Path B: stream progress; a `429` mid-stream means the cooldown hasn't cleared, handled with an automatic wait-and-retry.
- Anything else → Path A: a single `202 { jobId, position, etaSeconds, ... }` response, then the frontend polls `GET /api/status/:jobId` every 3 seconds until the job reaches a terminal status.

On Path A the submit button re-enables immediately after queuing (the server's own pacing handles spacing). Failed jobs retry via `POST /api/jobs/:jobId/retry` on Path A, or by resubmitting as a new job on Path B.

See [API Reference](API-Reference) for the full endpoint list.

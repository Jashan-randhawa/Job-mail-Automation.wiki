# API Reference

## Path A (`server.js`)

| Endpoint | Description |
|---|---|
| `POST /api/send-outreach` | Queues a new job. Returns `202` with `jobId`, `position`, and `etaSeconds`. |
| `POST /api/jobs/:jobId/retry` | Re-queues a failed/rejected job at the back of the queue, preserving `retryCount`. |
| `GET /api/status/:jobId` | Detailed status for one job — lifecycle timestamps, phase, queue position/ETA, event history. |
| `GET /api/jobs` | Current worker state, batch summary, and a list of recent jobs. |

### `POST /api/send-outreach` request body

```json
{
  "postText": "We are hiring a backend engineer. Send your resume to hr@acme.com to apply.",
  "recipientEmail": ""
}
```

`recipientEmail` is optional — if blank or invalid, the server falls back to auto-detecting an address from `postText`.

### `POST /api/send-outreach` response (202)

```json
{
  "jobId": "…",
  "status": "queued",
  "position": 1,
  "etaSeconds": 30,
  "recipientEmail": "hr@acme.com",
  "emailAutoDetected": true
}
```

## Path B (`api/send-outreach.js`, Vercel)

| Endpoint | Description |
|---|---|
| `POST /api/send-outreach` | Drafts and sends synchronously. `200` with a newline-delimited JSON stream of phase events. `429` if the send cooldown hasn't cleared yet (see below). Input validation errors return a normal `4xx` JSON response before streaming starts. |

### Streamed phases (in order)

`queued → drafting → drafted → sending →` one of: `sent`, `draft_failed`, `rejected`, `send_failed`, `send_unknown`

Each line is a complete JSON object, e.g.:

```json
{"jobId":"…","phase":"drafting","message":"Asking the LLM to read the post and draft an email."}
{"jobId":"…","phase":"drafted","concept":"Backend engineer role at Acme","subject":"Application for Backend Engineer","message":"Draft passed the safety check."}
{"jobId":"…","phase":"sent","recipientEmail":"hr@acme.com","emailAutoDetected":true,"concept":"…","subject":"…","message":"Email sent."}
```

### `429` — send cooldown not elapsed

*(as of v1.1.0)*

```json
{
  "error": "Pacing sends to avoid looking automated — try again in 23s.",
  "retryAfterMs": 23000
}
```

A `Retry-After` header (seconds) is also set. `public/js/main.js` handles this automatically: it waits the exact amount and resends, so this is invisible during normal use through the UI. It only surfaces directly if you're calling the endpoint yourself (curl, Postman, a script).

### `400` — validation error

```json
{ "error": "Enter a valid recipient email, or paste a post that includes one." }
```

Returned when `postText` is empty, or no valid email is provided and none can be auto-detected from the post.

## Notes

- The two paths are **not interchangeable** — the frontend detects which one it's talking to via response `Content-Type` (see [Architecture](Architecture#frontend--backend-compatibility)).
- Neither path has authentication built in. If you expose either publicly, put your own auth/rate-limiting in front of it (e.g. a reverse-proxy basic-auth, or a Vercel Edge Middleware check) — this tool assumes a single trusted user.

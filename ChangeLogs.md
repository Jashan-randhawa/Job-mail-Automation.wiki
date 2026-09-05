# Changelog

## v1.1.0

### Fixed

- **Send cooldown on Vercel (Path B) is now enforced server-side.** Previously
  the 45-second gap between outreach emails lived only in
  `public/js/main.js` as a browser-tab timer — it reset on page reload,
  didn't apply across tabs, and did nothing at all for a request sent
  directly to `/api/send-outreach` (curl, Postman, another script).
  `api/send-outreach.js` now tracks the last successful send and rejects
  an early request with `429` + `retryAfterMs` before any Groq/Gmail call
  is made. New optional env var: `POST_SEND_COOLDOWN_MS` (default `45000`).
  The frontend treats `429` as expected pacing and retries automatically,
  so this is invisible in normal use.
  - Known limitation (documented in code): the tracked timestamp lives in
    a plain in-memory variable scoped to whichever Vercel serverless
    instance is currently warm, not shared storage. Strong for the common
    single-user case; not a hard guarantee across concurrent instances.

- **Missing `.gitignore`.** The README has long stated that `profile.json`,
  `resume/resume.pdf`, and `.env` are "gitignored," but no `.gitignore`
  file actually existed in the repository. Depending on how this repo was
  set up, that could mean personal data (name, phone, email, resume) or
  secrets (Gmail App Password, Groq API key) were one `git add .` away
  from being committed. Added a `.gitignore` that actually excludes:
  `.env`/`.env.*`, `profile.json`, `resume/*.pdf`, `data/*.json` (queue
  state / dry-run drafts), `node_modules/`, `.vercel/`, and OS/editor
  cruft. **If you have an existing repo, check `git log` for these files
  and scrub/rotate any leaked secrets — adding `.gitignore` now does not
  remove them from history.**

- Removed a stray 1-byte junk file (`public/assets/hero-frames/s`) that
  had been accidentally committed.

### Added

- `test/sendOutreachCooldown.test.js` — exercises the Path B handler
  directly (mocking the Groq draft + Gmail send calls) to verify the
  cooldown: first send succeeds → an immediate second attempt is rejected
  with `429` and never calls the draft/send services → a send succeeds
  again once the cooldown elapses → validation errors still short-circuit
  before the cooldown check runs.
- `npm test` now runs with `--experimental-test-module-mocks` (Node 22+)
  to support the mocking above.

### Notes

- Path A (`server.js`) was not affected by the cooldown bug — its
  `MIN_SEND_INTERVAL_MS`/`SEND_JITTER_MAX_MS` pacing already lives
  server-side in the in-memory queue/worker and needed no change.

---

## v1.0.0

Initial tagged snapshot: dual-path outreach tool (Express queue/worker for
persistent hosts, Vercel streaming function for serverless), Groq-drafted
emails with a safety gate, Gmail SMTP sending, resume attachment,
recipient auto-detection from pasted post text, and a static frontend
with live job-status ledger.

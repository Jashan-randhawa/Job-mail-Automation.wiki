# Deployment

## Path A: Render (or any host running a persistent Node process)

1. Push this repo to your Git host. `.env`, `profile.json`, and `resume/resume.pdf` stay out automatically via `.gitignore`.
2. On Render: create a new **Web Service** from this repo — build command `npm install`, start command `npm start`.
3. Set `GROQ_API_KEY`, `EMAIL_USER`, `EMAIL_APP_PASSWORD` as environment variables in Render's dashboard (everything else is optional — see [Environment Variables](Environment-Variables)).
4. Get your resume PDF (and `profile.json`, if used) onto the instance. Since `.gitignore` keeps them out of git by design, upload them via Render's dashboard/shell, a build step, or a deploy-only copy outside `.gitignore`.

Railway, Fly.io, and a plain VPS work the same way — anything that keeps one Node process alive continuously.

## Path B: Vercel

1. Push this repo to your Git host.
2. Import the repo as a new Vercel project. `vercel.json` already configures `api/send-outreach.js`'s function settings (`maxDuration: 60`) — no extra framework config needed.
3. Set `GROQ_API_KEY`, `EMAIL_USER`, `EMAIL_APP_PASSWORD` as environment variables in the Vercel dashboard. Optionally set `POST_SEND_COOLDOWN_MS` if you want a different send-pacing gap than the 45s default.
4. Resume and profile: since `resume/resume.pdf` / `profile.json` are gitignored by design, commit a deploy-only copy outside `.gitignore`, or point `RESUME_PATH` / `PROFILE_PATH` at a location your build includes.

No Redis, KV, or other storage add-on is required for this path.

## Before you deploy either path: check your git history

If this repo predates the `.gitignore` fix in v1.1.0, run:

```bash
git log --all --full-history -- profile.json resume/resume.pdf .env
```

If any of these show up, they were committed at some point. Adding `.gitignore` afterward does **not** remove them from history — you'd need to scrub it (`git filter-repo` or BFG) and rotate any credentials that were ever in a committed `.env` before you push this publicly.

## Known Deployment Gotchas

- **Cloud providers often block outbound SMTP.** Render, Railway, and other free-tier PaaS hosts frequently throttle or block ports 465/587 by default. If Gmail SMTP isn't reachable from your host, an HTTP-based email API (SendGrid, Brevo, Resend) is the usual fallback — you'd need to swap `services/emailService.js`'s transport.
- **Gmail's sending limits apply** — roughly 500/day on a free account. Fine for personal outreach volume, not built for bulk sending.
- **The SMTP transporter is intentionally unpooled.** Don't add `pool: true` to the Nodemailer transport without also handling stale-connection detection — see the comment in `services/emailService.js`.

See [Troubleshooting & FAQ](Troubleshooting-and-FAQ) for more.

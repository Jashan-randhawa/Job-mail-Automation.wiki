# Getting Started

## 1. Clone and install

```bash
git clone https://github.com/Jashan-randhawa/Job-mail-Automation.git
cd Job-mail-Automation
npm install
```

## 2. Get your credentials

You need three things minimum:

- **Groq API key** — [console.groq.com/keys](https://console.groq.com/keys)
- **A Gmail address** to send from
- **A Gmail App Password** (not your normal password) — requires 2-Step Verification on your account first: [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)

## 3. Configure your environment

```bash
cp .env.example .env
```

Open `.env` and fill in at minimum:

```
GROQ_API_KEY=
EMAIL_USER=
EMAIL_APP_PASSWORD=
```

Everything else in `.env.example` is optional and documented inline — see [Environment Variables](Environment-Variables) for the full reference.

## 4. Set up your profile

```bash
cp profile.example.json profile.json
```

Fill in your name, contact links, and fact blocks (`techFacts`, `salesFacts`, `customerCareFacts`) — see `config/profile.js`'s built-in defaults for the level of detail to aim for. **`profile.json` is gitignored** so your real background never gets committed by accident.

You can also override just the display name via `CANDIDATE_NAME` without touching the fact blocks.

## 5. Add your resume

Drop your resume PDF into `resume/` and name it exactly `resume.pdf` (or set `RESUME_PATH` in `.env` to point elsewhere). This file is also gitignored.

## 6. Turn on dry-run mode for your first pass

Before pointing this at a real recruiter, set in `.env`:

```
DRY_RUN=1
```

Drafting still happens for real (Groq is called, the safety gate still runs), but `sendOutreachEmail` skips Gmail entirely and appends the would-be email — recipient, subject, body, resume filename, timestamp, both plain-text and HTML — to `data/drafts.json` instead.

Read through your first 10–20 drafts for tone and accuracy. Once you're happy, flip `DRY_RUN` off (unset it or set to `0`). Consider self-sending one real batch to a secondary address of your own as a final check.

## 7. Run it

**Path A (persistent server, local dev):**
```bash
npm start
# or, for auto-restart on file changes:
npm run dev
```
Open [http://localhost:3000](http://localhost:3000).

**Path B (Vercel functions, local dev):** use the [Vercel CLI](https://vercel.com/docs/cli):
```bash
vercel dev
```

## 8. Run the tests

```bash
npm test
```

See [API Reference](API-Reference) for what each path exposes, and [Architecture](Architecture) for how the two paths differ under the hood.

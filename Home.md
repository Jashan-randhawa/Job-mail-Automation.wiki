# Job Mail Automation — Wiki

**Paste a LinkedIn job post → an LLM reads it, drafts a personalized outreach email, attaches your resume, and sends it — with no manual review step in between.**

Built with Node.js, Express, Groq's LLM API, and Nodemailer. Ships with **two independent, production-ready ways to run it**: a persistent Express server with a real job queue, or a serverless Vercel function.

This wiki covers setup, architecture, configuration, and operations in more depth than the README. Start here, then jump to whichever page matches what you're doing.

## Pages

| Page | What's on it |
|---|---|
| [Getting Started](Getting-Started) | Clone, configure, run locally in ~10 minutes |
| [Architecture](Architecture) | Request lifecycle, Path A vs Path B, drafting engine, safety gate |
| [Environment Variables](Environment-Variables) | Full reference table, required vs optional, defaults |
| [API Reference](API-Reference) | Every endpoint on both paths, request/response shapes |
| [Deployment](Deployment) | Render / Railway / Fly.io (Path A) and Vercel (Path B) |
| [Troubleshooting & FAQ](Troubleshooting-and-FAQ) | Common failure modes and the caveats worth knowing up front |
| [Changelog](Changelog) | Release-by-release history |

## What This Project Does

1. **Detects the recruiter's email** directly from pasted post text (handles plain, obfuscated, and spaced-out formats like `hr [at] acme [dot] com`).
2. **Classifies the role** (technical, sales/business, customer care, or hybrid) and picks the matching set of facts about you to draw from.
3. **Drafts a complete, personalized email** via Groq's LLM API — subject, salutation, a hook referencing the actual post, a proof paragraph with a real metric, logistics, and a call to action.
4. **Runs a safety check** on the draft (no placeholders, no eligibility red flags, not suspiciously short) before anything sends.
5. **Sends it via Gmail SMTP** with your resume attached, as HTML with a plain-text fallback.
6. **Paces itself** so outreach goes out in small, human-looking bursts rather than a mechanical drip.

## Key Features

- 🤖 LLM-drafted, role-aware emails
- 📧 Automatic recipient detection (including de-obfuscated addresses)
- 🛡️ A safety gate before every send
- 📦 Human-like batching & pacing (Path A)
- 💾 Crash-safe persistence (Path A)
- ⚡ Two deployment targets, one shared codebase
- 🎯 Groq-aware rate limiting
- 🧪 A real test suite (Node's built-in test runner)
- 🧵 Dry-run mode for reviewing drafts before they touch a real inbox
- 🎨 A polished animated frontend with live per-submission status

## License

ISC — see `package.json` in the repo root.

# Troubleshooting & FAQ

## "Every job fails at draft or send time"

Check that `GROQ_API_KEY`, `EMAIL_USER`, and `EMAIL_APP_PASSWORD` are actually set. Startup only **warns** if they're missing, it doesn't crash — so the server looks like it's running fine right up until every real job fails. See [Environment Variables](Environment-Variables).

## "Gmail authentication is failing"

`EMAIL_APP_PASSWORD` must be a Gmail **App Password**, not your regular account password. Generate one at [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) — this requires 2-Step Verification to be turned on for the account first.

## "SMTP connection times out / hangs on Render or Railway"

Free-tier PaaS hosts frequently block or throttle outbound SMTP ports (465/587) by default. If this is happening, either upgrade to a tier that allows outbound SMTP, or switch to an HTTP-based email API (SendGrid, Brevo, Resend) — see [Deployment](Deployment#known-deployment-gotchas).

## "I got a 429 from `/api/send-outreach` on Vercel"

That's expected — as of v1.1.0, Path B enforces a minimum gap between sends server-side (default 45s, `POST_SEND_COOLDOWN_MS`). The response includes `retryAfterMs`; the frontend already waits and retries automatically. If you're calling the endpoint directly (curl/script), you need to handle the `429` yourself — see [API Reference](API-Reference#429--send-cooldown-not-elapsed).

## "The draft got rejected — nothing sent"

That's the safety gate doing its job (`services/draftSafety.js`). A draft is rejected if it's empty, missing a subject, suspiciously short, contains leftover placeholder text like `[Company]`, or the post stated an eligibility requirement (tied to a protected characteristic) that your `profile.json` doesn't meet — in the last case, the tool deliberately skips the post rather than drafting a work-around email. Check the job's `error` field for the specific reason.

## "The email doesn't sound like me" / "I want to review before it sends"

There is **no human review step by design** — the safety gate catches structural problems (empty, too short, placeholders), not tone. Run with `DRY_RUN=1` first and read through your first 10–20 drafts in `data/drafts.json` before turning it off. See [Getting Started](Getting-Started#6-turn-on-dry-run-mode-for-your-first-pass).

## "Recipient email wasn't auto-detected"

The extractor (`services/emailExtractor.js`) handles plain (`hr@acme.com`), de-obfuscated (`hr [at] acme [dot] com`, `hr(at)acme(dot)com`), and spaced-out (`hr @ acme . com`) forms. If the post doesn't contain a matching pattern, type the recipient in manually — a manually entered address always wins over auto-detection anyway.

## "Groq requests are getting rate-limited (429 from Groq itself)"

Check `GROQ_RPM_LIMIT` / `GROQ_TPM_LIMIT` actually match your Groq account's real limits for the model you're using — check [console.groq.com/settings/limits](https://console.groq.com/settings/limits). The built-in defaults match the Free plan's `openai/gpt-oss-20b` limits; a different model or paid tier will have different numbers.

## "I forked this for someone else and it's still sending as the original candidate"

All identity resolution goes through `config/profile.js` (priority: `profile.json` → per-field env vars → built-in defaults). Update `profile.json` (or set `CANDIDATE_NAME` and friends) rather than hardcoding a name anywhere else — see [Getting Started](Getting-Started#4-set-up-your-profile).

## "Is my profile/resume data safe in this repo?"

`profile.json`, `resume/*.pdf`, and `.env` are gitignored as of v1.1.0. If your clone predates that fix, check whether they were ever committed:

```bash
git log --all --full-history -- profile.json resume/resume.pdf .env
```

If they show up, scrub history (`git filter-repo` or BFG) and rotate any leaked credentials before treating the repo as safe to make public. See [Deployment](Deployment#before-you-deploy-either-path-check-your-git-history).

## Where do I track applications separately from the tool's own queue?

`Job_Application_Tracker.xlsx` in the repo root — a standalone spreadsheet for logging company, role, recruiter contact, post/JD link, date applied, status, and follow-up date. It's independent of the tool's in-memory/queue tracking. Row 2 is a greyed-out example; the Summary tab totals things automatically.

# ❓ Troubleshooting & Operational FAQ

A comprehensive, field-tested troubleshooting guide for common failure modes across Gmail SMTP, Groq Cloud API, WhatsApp Baileys integration, and deployment environments.

---

## 🧭 Quick Diagnostic Index

| Problem Area | Common Symptom | Root Cause |
|---|---|---|
| **Email / SMTP** | `535-5.7.8 Username and Password not accepted` | Using account password instead of Google App Password |
| **Email / SMTP** | `ETIMEDOUT` / `ECONNRESET` on port 465/587 | ISP blocking SMTP or idle socket timeout |
| **Email / SMTP** | Outreach says completed, but no email arrived | `DRY_RUN=true` is active |
| **Groq LLM** | `429 Rate Limit Exceeded` (TPM) | Token budget exhausted by long prompt template |
| **Safety Gate** | `Safety check rejected: Contains placeholder text` | Post lacks company details; LLM emitted `[Company]` |
| **Safety Gate** | `Skipped: post states an eligibility requirement...` | Role demands credentials/clearances not in profile |
| **WhatsApp** | QR code fails to render or times out | Session state corrupted or microservice port conflict |
| **WhatsApp** | Connection drops with code `401` or `515` | Multi-device session revoked or stream desynchronized |
| **Vercel** | `FUNCTION_INVOCATION_TIMEOUT` (504) | Serverless execution exceeded 10s/15s free limit |
| **Resume** | `ENOENT: no such file or directory './resume/resume.pdf'` | Missing resume file or misconfigured `RESUME_PATH` |

---

## 📧 1. Email & Gmail SMTP Troubleshooting

### Issue: `Invalid login: 535-5.7.8 Username and Password not accepted`
- **Explanation**: Google disabled "Less Secure Apps" access. You cannot use your standard Gmail login password to authenticate automated SMTP connections.
- **Resolution**:
  1. Open your [Google Account Security Settings](https://myaccount.google.com/security).
  2. Ensure **2-Step Verification** is turned **ON**.
  3. Under *How you sign in to Google*, select **App Passwords** (or search "App Passwords" in the top bar).
  4. Create a new password named `Job Outreach Bot`.
  5. Google will generate a 16-character code (e.g. `abcd efgh ijkl mnop`).
  6. Copy this string into `GMAIL_APP_PASS` in your `.env` file (spaces are automatically stripped).
  7. If using Google Workspace, ensure your Workspace administrator has enabled *Allow users to turn on 2-step verification and App Passwords*.

### Issue: `Connection timeout / ETIMEDOUT 142.250.xxx.xxx:465`
- **Explanation**: Some cloud hosts (e.g. digitalocean basic droplets, certain AWS security groups, or local corporate firewalls) block outbound traffic on SMTP ports `25` and `465` by default.
- **Resolution**:
  - Test connectivity from your host terminal:
    ```bash
    telnet smtp.gmail.com 587
    # or
    curl -v telnet://smtp.gmail.com:587
    ```
  - Ensure your hosting provider or cloud security group allows outbound traffic on port `587` (STARTTLS) and port `465` (SMTPS).

### Issue: The API returns success, but no email is received
- **Explanation**: `DRY_RUN` mode is likely enabled.
- **Resolution**:
  - Check the server logs. If you see:
    ```
    [DRY RUN] Email drafted and validated, skipping SMTP send.
    ```
  - Open `data/dry-run-drafts.json` to inspect your rendered draft.
  - When ready to send live emails, update `.env` with:
    ```env
    DRY_RUN=false
    ```
  - Restart the application.

---

## 🤖 2. Groq LLM & Prompt Issues

### Issue: `429 Rate Limit Exceeded (Tokens Per Minute)`
- **Explanation**: Groq Free Tier limits accounts to **8,000 TPM**. Because the full candidate fact profile and structured system instructions consume ~3,800 tokens on their own, firing back-to-back requests will exhaust the per-minute token quota before the request-count quota is touched.
- **Resolution**:
  1. The integrated `groqRateLimiter.js` handles this by queueing calls until token capacity resets. Ensure you have not bypassed this limiter.
  2. If using Path A, keep `BATCH_SIZE=3` and `BATCH_DELAY_MS=60000` to allow the 60-second sliding window to age out prior reservations.
  3. Set explicit limits in `.env` if on a paid tier:
     ```env
     GROQ_RPM_LIMIT=30
     GROQ_TPM_LIMIT=20000
     ```
  4. Consider selecting more efficient models such as `llama-3.3-70b-versatile` or `mixtral-8x7b-32768`.

### Issue: `Safety check rejected: Contains placeholder text`
- **Explanation**: The LinkedIn posting pasted was too brief or omitted the company name (e.g., *"Hiring React developer! DM your resume"*). The LLM attempted to produce a formal business email and outputted bracketed tokens like `[Company Name]` or `[Hiring Team]`.
- **Resolution**:
  - Paste the complete job posting text, including company name and recruiter context.
  - Alternatively, prepend the company name directly to the post text:
    ```text
    Company: Stripe
    Role: Frontend Engineer
    <paste the rest of the post text here>
    ```

---

## 💬 3. WhatsApp Microservice Troubleshooting

### Issue: QR Code fails to display or repeatedly expires
- **Explanation**: Baileys generates a temporary cryptographic key that expires after 20 seconds if not scanned. Alternatively, previous broken session data in `whatsapp-service/session/` is locking the socket.
- **Resolution**:
  1. Stop the WhatsApp microservice (`Ctrl+C`).
  2. Delete the session cache directory:
     ```bash
     rm -rf whatsapp-service/session
     ```
  3. Restart the service:
     ```bash
     cd whatsapp-service && npm start
     ```
  4. Open `http://localhost:3001/whatsapp/qr` and immediately scan the fresh QR code.

### Issue: Error `Connection terminated: 515 (Stream Error / Restart Required)`
- **Explanation**: Baileys occasionally encounters WebSocket stream resets when WhatsApp updates protocol handshakes or when synchronizing message history.
- **Resolution**:
  - Code `515` is normal behavior during initial authentication sync.
  - The microservice auto-reconnects on `515`. Do not delete the session folder; allow the process 10–15 seconds to finalize registration.

### Issue: Error `401 Unauthorized / Logged Out`
- **Explanation**: The phone was manually unlinked from WhatsApp mobile settings (**Linked Devices > Remove Device**), or WhatsApp forced a security re-authentication.
- **Resolution**:
  - Remove the old session folder (`rm -rf whatsapp-service/session`) and scan a new QR code.

---

## 🌐 4. Cloud & Deployment FAQ

### Q: Why can't I deploy the WhatsApp microservice to Vercel?
**A:** Vercel functions are stateless and ephemeral—they spin down to 0 after executing HTTP requests. WhatsApp Web protocol requires an uninterrupted, stateful WebSocket connection to WhatsApp's multi-device servers. For WhatsApp outreach, host the microservice on a persistent server (Render, Railway, Fly.io, or your local machine).

### Q: How do I avoid Vercel 504 Gateway Timeouts on Path B?
**A:** The free Vercel Hobby plan has a strict **10-second (or 15-second)** execution timeout for serverless functions. If Groq takes 6 seconds and SMTP handshake takes 5 seconds, standard HTTP requests will fail with `504 FUNCTION_INVOCATION_TIMEOUT`.
- Path B uses **NDJSON streaming** (`Content-Type: application/x-ndjson`), emitting byte chunks immediately (`{"step":"extracting"}`).
- Sending headers and chunks immediately keeps the connection alive and avoids the 10-second gateway kill.

### Q: How do I update my candidate resume?
**A:** Replace `resume/resume.pdf` with your updated PDF, or set `RESUME_PATH=/path/to/custom_resume.pdf` in your `.env`. Both the email dispatcher and WhatsApp service will automatically pick up the new document on subsequent sends.

---

## 🧪 5. Testing & Verification Checklist

Before starting any production outreach campaign:
1. [ ] Set `DRY_RUN=true` in `.env`.
2. [ ] Submit a sample LinkedIn job post via `POST /api/send-outreach`.
3. [ ] Verify generated email in `data/dry-run-drafts.json` (check tone, subject, and factual accuracy).
4. [ ] Run automated test suite: `npm test` (verifies email extraction, safety gate, and rate limiter).
5. [ ] Authenticate WhatsApp microservice and verify `GET /whatsapp/status` returns `"connected": true`.
6. [ ] Set `DRY_RUN=false` and send a single live test to your own email address to confirm SMTP deliverability.

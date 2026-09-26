# ❓ Troubleshooting & Operational FAQ

A comprehensive, field-tested troubleshooting guide for common failure modes across Gmail SMTP, Groq Cloud API, WhatsApp Baileys integration, Docker Compose, and serverless environments.

---

## 🧭 Quick Diagnostic Index

| Problem Area | Common Symptom | Root Cause |
|---|---|---|
| **Email / SMTP** | `535-5.7.8 Username and Password not accepted` | Using account password instead of Google App Password |
| **Email / SMTP** | `ETIMEDOUT` / `ECONNRESET` on port 465/587 | ISP blocking SMTP or idle socket timeout |
| **Email / SMTP** | Outreach says completed, but no email arrived | `DRY_RUN=1` or `DRY_RUN=true` is active |
| **Groq LLM** | `429 Rate Limit Exceeded` (TPM) | Token budget exhausted by long prompt template |
| **Groq LLM** | `400 Failed to validate JSON. Please adjust your prompt` | Flaky Groq json_object mode response (resolved via automatic retry) |
| **Safety Gate** | `Safety check rejected: Contains placeholder text` | Post lacks company details; LLM emitted `[Company]` |
| **Safety Gate** | `Skipped: post states an eligibility requirement...` | Role demands credentials/clearances not in profile |
| **WhatsApp** | QR code fails to render or times out | Session state corrupted or microservice port conflict |
| **WhatsApp** | Connection drops with code `401` or `515` | Multi-device session revoked or stream desynchronized |
| **Docker** | `Cannot connect to whatsapp-service:4000` | Bridge network misconfigured or container startup order |
| **Vercel** | `HTTP 429 Too Many Requests` (retryAfterMs) | Server-side cooldown (`POST_SEND_COOLDOWN_MS`) active |
| **Resume** | `ENOENT: no such file or directory './resume/resume.pdf'` | Missing resume file or misconfigured `RESUME_PATH` |

---

## 📧 1. Email & Gmail SMTP Troubleshooting

### Issue: `Invalid login: 535-5.7.8 Username and Password not accepted`
- **Explanation**: Google disabled "Less Secure Apps" access. You cannot use your standard Gmail login password to authenticate automated SMTP connections.
- **Resolution**:
  1. Open your [Google Account Security Settings](https://myaccount.google.com/security).
  2. Ensure **2-Step Verification** is turned **ON**.
  3. Under *How you sign in to Google*, select **App Passwords** (or visit [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)).
  4. Create a new password named `Job Outreach Bot`.
  5. Google will generate a 16-character code (e.g. `abcd efgh ijkl mnop`).
  6. Copy this string into `EMAIL_APP_PASSWORD` in your `.env` file (spaces are automatically handled).
  7. If using Google Workspace, ensure your Workspace administrator has enabled *Allow users to turn on 2-step verification and App Passwords*.

### Issue: `Connection timeout / ETIMEDOUT 142.250.xxx.xxx:465`
- **Explanation**: Some cloud hosts (e.g. basic VPS droplets or corporate firewalls) block outbound traffic on SMTP ports `25` and `465` by default.
- **Resolution**:
  - Test connectivity from your host terminal:
    ```bash
    curl -v telnet://smtp.gmail.com:587
    ```
  - Ensure your hosting provider or cloud security group allows outbound traffic on port `587` (STARTTLS) or port `465` (SMTPS).

### Issue: The API returns success, but no email is received
- **Explanation**: `DRY_RUN` mode is active.
- **Resolution**:
  - Check the server logs. In dry-run mode, you will see:
    ```
    [email] DRY_RUN=1 — logged draft for <email> to data/drafts.json
    ```
  - Open `data/drafts.json` to inspect the generated draft and verify tone.
  - When ready to send live outreach, update `.env` with `DRY_RUN=0` and restart the application.

---

## 🤖 2. Groq LLM & Prompt Issues

### Issue: `400 Failed to validate JSON. Please adjust your prompt. See 'failed_generation'`
- **Explanation**: Groq's native `response_format: { type: 'json_object' }` mode occasionally rejects a generation server-side before reaching your server.
- **Resolution**:
  - Starting in v1.2.0, `services/cerebrasService.js` retries automatically up to `GROQ_DRAFT_MAX_ATTEMPTS` (default `3`) with exponential jitter and strict JSON framing.
  - If you encounter repeated failures, ensure `GROQ_DRAFT_MAX_ATTEMPTS=3` or higher in your `.env`.

### Issue: `429 Rate Limit Exceeded (Tokens Per Minute)`
- **Explanation**: Groq Free Tier limits accounts to **8,000 TPM**. Because the candidate fact profile and structured instructions consume ~3,800 tokens, firing back-to-back requests will exhaust per-minute token quotas.
- **Resolution**:
  1. The built-in `groqRateLimiter.js` handles this by queueing calls until capacity resets. Do not bypass the limiter.
  2. For Path A, keep `BATCH_SIZE=3` and `BATCH_DELAY_MS=2700000` (45 min) to prevent token spikes.
  3. If you have upgraded your Groq tier, update `.env`:
     ```env
     GROQ_RPM_LIMIT=30
     GROQ_TPM_LIMIT=20000
     ```

### Issue: `Safety check rejected: Contains placeholder text`
- **Explanation**: The LinkedIn posting pasted was too brief or omitted the company name (e.g. *"Hiring React developer! DM resume"*). The LLM outputted template tokens like `[Company Name]` or `[Hiring Team]`.
- **Resolution**:
  - Prepend the company name directly to the post text:
    ```text
    Company: Stripe
    Role: Frontend Engineer
    <paste the rest of the post text here>
    ```

---

## 💬 3. WhatsApp Microservice Troubleshooting

### Issue: QR Code fails to display or repeatedly expires
- **Explanation**: Baileys generates a temporary pairing key that refreshes every 20–40 seconds. Stale session files in the data directory can lock the socket.
- **Resolution**:
  1. Stop the WhatsApp microservice (`Ctrl+C` or `docker compose stop whatsapp-service`).
  2. Remove the cached session folder:
     ```bash
     rm -rf whatsapp-service/data/wa-session
     ```
  3. Restart the service and immediately scan the newly generated QR code at `http://localhost:4000/whatsapp/qr`.

### Issue: `WhatsApp service returned HTTP 401`
- **Explanation**: The `WHATSAPP_API_KEY` configured in the root backend `.env` does not match the `WHATSAPP_API_KEY` set in `whatsapp-service/.env`.
- **Resolution**:
  - Verify that both `.env` files share the exact same string value for `WHATSAPP_API_KEY`.

---

## 🐳 4. Docker & Multi-Container Troubleshooting

### Issue: `Cannot connect to whatsapp-service:4000` from backend container
- **Explanation**: When running via `docker compose`, the backend must refer to the WhatsApp service by its Docker service name (`whatsapp-service`), not `localhost`.
- **Resolution**:
  - Ensure `docker-compose.yml` includes:
    ```yaml
    environment:
      - WHATSAPP_SERVICE_URL=http://whatsapp-service:4000
    ```

### Issue: `docker pull ghcr.io/jashan-randhawa/job-mail-automation:latest` returns `unauthorized`
- **Explanation**: The GitHub Container Registry requires authentication for package access depending on repository visibility.
- **Resolution**:
  ```bash
  echo $GITHUB_TOKEN | docker login ghcr.io -u YOUR_GITHUB_USERNAME --password-stdin
  ```

---

## ⚡ 5. Vercel Serverless (Path B) Troubleshooting

### Issue: API returns `HTTP 429` with `{"error": "Please wait X seconds before sending another outreach request."}`
- **Explanation**: Path B enforces server-side pacing via `POST_SEND_COOLDOWN_MS` (default 45s) on warm instances to protect your Gmail sender reputation.
- **Resolution**:
  - Wait the indicated number of seconds before submitting your next candidate post. The web dashboard will automatically countdown and re-enable submission.

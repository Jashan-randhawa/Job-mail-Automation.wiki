# ❓ Troubleshooting & FAQ

Comprehensive guide to diagnosing and fixing common operational issues.

---

## 📧 Email & SMTP Issues

### Error: `Invalid login: 535-5.7.8 Username and Password not accepted`
- **Cause**: Using your regular Gmail account password instead of a Google App Password.
- **Fix**:
  1. Go to your [Google Account Security Settings](https://myaccount.google.com/security).
  2. Enable **2-Step Verification** if not already enabled.
  3. Search for **App Passwords**.
  4. Create a new App Password (name it "Job Outreach").
  5. Copy the 16-character code into `GMAIL_APP_PASS` in your `.env`.

### Emails are not sending, but no error is thrown
- **Cause**: `DRY_RUN` is set to `true`.
- **Fix**: Check `data/dry-run-drafts.json` to inspect generated drafts. Once you are satisfied with the drafts, set `DRY_RUN=false` in your `.env` and restart the server.

---

## 🤖 Groq LLM Issues

### Error: `429 Rate Limit Exceeded`
- **Cause**: Exceeded Groq's RPM or TPM quota.
- **Fix**: Lower `GROQ_RPM_LIMIT` and `GROQ_TPM_LIMIT` in `.env`, or switch to a higher-capacity model like `llama-3.3-70b-versatile` or `openai/gpt-oss-20b`.

### Error: `Safety gate rejected draft: Contains placeholders`
- **Cause**: The LLM could not determine the company name or role from the pasted post and left a bracketed token like `[Company Name]`.
- **Fix**: Provide a cleaner or slightly more detailed snippet of the LinkedIn post including the company name, or pass the company name explicitly in the post text.

---

## 💬 WhatsApp Microservice Issues

### QR Code will not scan or times out
- **Fix**: Refresh the `/whatsapp/qr` page to generate a fresh QR token, or delete the `whatsapp-service/session/` directory and restart the microservice.

### Error: `Protocol error: Connection closed`
- **Cause**: Phone was unlinked from WhatsApp settings or battery-saver disconnected WhatsApp Web.
- **Fix**: Verify your mobile phone has an active internet connection and re-link the device if prompted.

# 🛡️ Safety, Pacing & Anti-Ban Architecture

Job Mail & WhatsApp Automation incorporates multi-layered safety mechanisms to protect email domain reputation, phone number status, and LLM budget limits.

---

## 📧 Email Deliverability Protections

### 1. Unpooled Fresh SMTP Connections
Standard pooled SMTP connections often freeze or drop silently during long inter-batch delays, resulting in hung processes. The dispatcher initializes fresh, unpooled Nodemailer transports with explicit timeouts for each transmission:
```javascript
const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: { user: process.env.GMAIL_USER, pass: process.env.GMAIL_APP_PASS },
  pool: false // Fresh TLS socket handshake per email
});
```

### 2. Humanized Batching & Jitter
- **Batching**: Groups emails into batches of `BATCH_SIZE` (default: 3).
- **Batch Cooldown**: Suspends the queue for `BATCH_DELAY_MS` (default: 60,000ms) between batches.
- **Randomized Jitter**: Adds randomized micro-delays between 5s and 15s between individual emails within a batch.

---

## 🤖 Groq Sliding-Window Rate Limiter

Groq Cloud enforces strict Requests Per Minute (RPM) and Tokens Per Minute (TPM) caps on free and pay-as-you-go tiers.

The engine uses `services/groqRateLimiter.js`:
- Tracks a rolling 60-second window of all executed LLM calls.
- Calculates estimated tokens for every prospective prompt.
- Pauses execution automatically if the RPM or TPM limit would be breached.

---

## 🛑 Pre-Send Safety Gate Rules

| Safety Check | Condition | Action if Violated |
|---|---|---|
| **Placeholder Guard** | Detects tokens like `[Company]`, `[Hiring Manager]`, `[Role]` | **Rejected**: Prevents sending un-rendered templates |
| **Character Length** | Body must be between 250 and 2,500 characters | **Rejected**: Discards incomplete or truncated responses |
| **Subject Integrity** | Subject line present and $le 120$ chars | **Rejected**: Ensures email headers are valid |
| **Eligibility Guard** | Post specifies mandatory criteria not met in profile | **Skipped**: Logs eligibility conflict without sending |

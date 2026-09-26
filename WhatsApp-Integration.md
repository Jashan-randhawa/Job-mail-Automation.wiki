# 💬 WhatsApp Integration

The WhatsApp outreach channel is engineered as a dedicated, lightweight microservice powered by **[@whiskeysockets/baileys](https://github.com/WhiskeySockets/Baileys)** — an open-source, pure TypeScript/JavaScript implementation of the WhatsApp Web WebSocket protocol.

---

## 🎯 Architectural Principles

Unlike mass bulk-broadcasting tools, this integration is designed for **safe, humanized, on-demand recruiter outreach**:
- **Zero Hallucinated Messages**: Uses a crisp, professional greeting paired with candidate metadata or custom input.
- **Direct PDF Resume Delivery**: The candidate's resume (`resume/resume.pdf`) is uploaded as a native WhatsApp document attachment (`Jashanpreet_Singh_Resume.pdf`) alongside the outreach greeting.
- **Pure WebSocket Protocol**: Replaced heavy headless Chromium browser instances (which previously consumed ~500MB RAM and caused OOM crashes on free tiers) with Baileys' lightweight socket client.
- **Manual, Targeted Triggers**: Fired strictly for verified hiring posts with valid phone numbers during active outreach sessions.
- **Persistent Multi-File Credentials**: Uses Baileys' `useMultiFileAuthState` to store keys on disk, surviving restarts without requiring a new QR scan every run.
- **Built-in Watchdog**: Monitors connection state progress. If the socket stalls during pairing or handshake for more than 3 minutes (`WHATSAPP_WATCHDOG_STALL_MS`), the process self-exits cleanly so container supervisors can restart it.

---

## 🛠️ Step-by-Step Setup

### Option 1: Run with Docker Compose (Recommended)

The microservice is pre-configured in `docker-compose.yml` using the official container image:

```bash
docker compose up -d whatsapp-service
```

This automatically maps:
- Port `4000:4000`
- Persistent volume: `./whatsapp-service/data` → `/app/data` (stores `./data/wa-session` and `sent-contacts.json`)
- Resume volume: `./resume` → `/app/resume`

---

### Option 2: Local Node.js Setup

#### Step 1: Install Dependencies
```bash
cd whatsapp-service
npm install
```

#### Step 2: Configure Environment
Copy and customize `.env`:
```bash
cp .env.example .env
```

Ensure variables are set:
```env
PORT=4000
WHATSAPP_API_KEY=your_secret_whatsapp_token
WHATSAPP_SESSION_DIR=./data/wa-session
WHATSAPP_PERSIST_PATH=./data/sent-contacts.json
RESUME_ATTACHMENT_FILENAME=Jashanpreet_Singh_Resume.pdf
```

#### Step 3: Launch Service & Authenticate
Start the service:
```bash
npm start
```

1. Open `http://localhost:4000/whatsapp/qr` in your browser (or check the main dashboard at `http://localhost:3000`).
2. Open WhatsApp on your mobile phone.
3. Navigate to **Menu / Settings** → **Linked Devices** → **Link a Device**.
4. Scan the QR code displayed in your browser.
5. The terminal will log: `[whatsapp] connection open (phone: <your-phone>)`.
6. Auth keys are cached in `whatsapp-service/data/wa-session/`. Subsequent restarts will reconnect automatically without needing a new scan.

---

## 📡 Microservice Endpoints

All endpoints (except `/healthz`) require an `x-api-key` header matching `WHATSAPP_API_KEY`:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/whatsapp/qr` | Get current pairing QR Data URL and raw QR string |
| `GET` | `/whatsapp/status` | Connection state, authenticated phone number, and send history |
| `POST` | `/whatsapp/send` | Send direct message and resume PDF to `{ phone, message?, attachResume? }` |
| `GET` | `/whatsapp/history` | Log of previously contacted numbers to prevent duplicate sends |
| `GET` | `/healthz` | Public liveness check returning `{"ok": true}` |

---

## 🛡️ Anti-Ban & Deliverability Guidelines

WhatsApp rigorously monitors account behaviors for spam patterns. To protect your phone number:

1. **Warm Accounts Only**: Never use a brand-new SIM card. Always use an established WhatsApp account with personal chat history.
2. **Strictly 1-on-1 Outreach**: Only send messages to recruiters whose posts explicitly provide a contact phone number or invite WhatsApp outreach.
3. **Pacing Discipline**: Conduct outreach manually or in short focused sessions (~1 hour/day), keeping total outreach under 15–20 recruiter contacts per day.
4. **Professional Document Naming**: The service sends the resume titled `Jashanpreet_Singh_Resume.pdf` to match human workplace conventions.
5. **Duplicate Prevention**: Numbers are logged in `data/sent-contacts.json`. Any repeat dispatch returns `previouslySent: true` for audit awareness.

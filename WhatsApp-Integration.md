# 💬 WhatsApp Integration

The WhatsApp outreach channel is engineered as a dedicated, lightweight microservice powered by **[@whiskeysockets/baileys](https://github.com/WhiskeySockets/Baileys)** — an open-source, pure TypeScript/JavaScript implementation of the WhatsApp Web WebSocket protocol.

---

## 🎯 Architectural Principles

Unlike mass bulk-broadcasting tools, this integration is designed for **safe, humanized, on-demand recruiter outreach**:
- **Zero Hallucinated Messages**: Uses a crisp, professional greeting paired with candidate metadata.
- **Direct PDF Resume Delivery**: The candidate's resume (`resume/resume.pdf`) is uploaded as a native WhatsApp document attachment alongside the outreach greeting.
- **Manual, Targeted Triggers**: Fired only for verified hiring posts with valid phone numbers.
- **Persistent Credentials**: Uses multi-file authentication state to survive server restarts without requiring a new QR scan every run.

---

## 🛠️ Step-by-Step Setup

### Step 1: Install WhatsApp Service Dependencies
```bash
cd whatsapp-service
npm install
```

### Step 2: Configure Environment
Create `whatsapp-service/.env`:
```env
PORT=3001
WHATSAPP_SESSION_DIR=./session
WHATSAPP_API_KEY=your_secret_whatsapp_token
RESUME_PATH=../resume/resume.pdf
```

### Step 3: Launch Service & Authenticate
Start the microservice:
```bash
npm start
```

1. Open `http://localhost:3001/whatsapp/qr` in your web browser.
2. Open WhatsApp on your primary mobile phone.
3. Tap **Menu / Settings** $	o$ **Linked Devices** $	o$ **Link a Device**.
4. Scan the QR code displayed in your browser.
5. The console will log: `[WhatsApp] Connection opened successfully!`.
6. Auth keys are cached in `whatsapp-service/session/`. Subsequent restarts will automatically reconnect without needing a new scan.

---

## 🛡️ Anti-Ban & Deliverability Guidelines

WhatsApp rigorously monitors account patterns for suspicious activity. To protect your phone number:

1. **Warm Accounts Only**: Never use a brand-new SIM card. Use an established WhatsApp account with prior chat history.
2. **Strictly 1-on-1 Outreach**: Only send messages to recruiters whose posts explicitly provide a contact phone number or invite WhatsApp outreach.
3. **No Mechanical Blasts**: Keep outreach under 15–20 recruiter contacts per day.
4. **Document Naming**: The service sends the resume with the natural file title `Jashanpreet_Singh_Resume.pdf` to ensure standard recruiter expectations.

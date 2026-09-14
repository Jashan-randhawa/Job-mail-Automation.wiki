# 🚀 Getting Started

This guide will walk you through setting up **Job Mail & WhatsApp Automation** on your local machine in under 10 minutes.

---

## 📋 Prerequisites

Before starting, ensure you have:
1. **Node.js**: v18.0.0 or higher (ES Module support required)
2. **npm**: v9.0.0 or higher
3. **Groq Cloud API Key**: Free tier available at [console.groq.com](https://console.groq.com)
4. **Gmail Account with App Password**: Required for SMTP email delivery (standard Gmail passwords will not work; 2FA must be active).
5. **Resume PDF**: Your resume saved as `resume/resume.pdf` or specified via `RESUME_PATH`.

---

## 📥 Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Jashan-randhawa/Job-mail-Automation.git
cd Job-mail-Automation

# Install root dependencies
npm install

# Optional: Install WhatsApp microservice dependencies
cd whatsapp-service
npm install
cd ..
```

---

## ⚙️ Configuration

### 1. Configure Your Candidate Profile

Copy the template profile and customize your background facts:

```bash
cp profile.example.json profile.json
```

Open `profile.json` and populate your personal information:

```json
{
  "name": "Jashanpreet Singh",
  "phone": "+91 9876543210",
  "email": "jashan@example.com",
  "linkedin": "https://linkedin.com/in/jashan-randhawa",
  "github": "https://github.com/Jashan-randhawa",
  "portfolio": "https://jashan.dev",
  "techFacts": [
    "Built real-time messaging platform using React 18, Node.js, Socket.io, and WebRTC",
    "Engineered Groq LLM integration processing recruiter postings with custom rate-limiting heuristics"
  ],
  "salesFacts": [
    "Led client discovery calls resulting in a 35% increase in pilot program conversions"
  ],
  "customerCareFacts": [
    "Maintained 98.5% CSAT score across 400+ technical customer inquiries"
  ]
}
```

### 2. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Server Configuration
PORT=3000
NODE_ENV=development
CLIENT_URL=http://localhost:3000

# Groq LLM Configuration
GROQ_API_KEY=gsk_your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-20b

# Gmail SMTP Delivery
GMAIL_USER=your.email@gmail.com
GMAIL_APP_PASS=abcd efgh ijkl mnop

# Resume Configuration
RESUME_PATH=./resume/resume.pdf

# Safety & Pacing (Path A)
DRY_RUN=true
BATCH_SIZE=3
BATCH_DELAY_MS=60000
MIN_ITEM_DELAY_MS=5000
MAX_ITEM_DELAY_MS=15000
```

> [!TIP]
> Always start with `DRY_RUN=true`! This writes generated email drafts to `data/dry-run-drafts.json` so you can verify the tone and fact accuracy before sending real emails.

---

## 🏃 Running the Application

### Option 1: Path A (Express Server with Queue)

```bash
npm start
```

Open your browser at `http://localhost:3000`. You will see the interactive outreach dashboard.

### Option 2: Run WhatsApp Microservice (Optional)

In a separate terminal window:

```bash
cd whatsapp-service
npm start
```

1. Open `http://localhost:3001/whatsapp/qr` in your browser.
2. Scan the QR code using WhatsApp on your phone (**Settings > Linked Devices > Link a Device**).
3. Once linked, WhatsApp outreach is ready for on-demand dispatch.

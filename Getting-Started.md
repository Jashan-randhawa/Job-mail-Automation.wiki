# 🚀 Getting Started

This guide will walk you through setting up **Job Mail & WhatsApp Automation** on your local machine or server in under 10 minutes.

---

## 📋 Prerequisites

Before starting, ensure you have:
1. **Node.js**: v18.0.0 or higher (Node 20+ recommended) or **Docker & Docker Compose** installed.
2. **Groq Cloud API Key**: Free tier available at [console.groq.com](https://console.groq.com).
3. **Gmail Account with App Password**: Required for SMTP email delivery (standard account passwords will not work; 2-Step Verification must be active).
4. **Resume PDF**: Your resume saved as `resume/resume.pdf` (or configured via `RESUME_PATH`).
5. **WhatsApp Account**: An active WhatsApp account on your mobile device (if utilizing the WhatsApp outreach channel).

---

## ⚙️ Configuration Setup

### 1. Configure Your Candidate Profile

Copy the starter profile template:

```bash
cp profile.example.json profile.json
```

Open `profile.json` and customize your candidate background, contacts, and achievements:

```json
{
  "name": "Alex Doe",
  "phone": "+1 555 123 4567",
  "email": "alex.doe@example.com",
  "portfolioLink": "alexdoe.dev",
  "githubLink": "github.com/alexdoe",
  "linkedinLink": "linkedin.com/in/alexdoe",
  "degree": "B.S. Computer Science",
  "graduationYear": "2025",
  "availability": "immediately",
  "techFacts": "Extensive experience with TypeScript, React, Node.js, and Distributed Systems...",
  "salesFacts": "Track record of enterprise B2B sales development and consultative client discovery...",
  "customerCareFacts": "High CSAT support experience, resolving complex technical inquiries..."
}
```

### 2. Configure Environment Variables

Create your root `.env` file (`Job-mail-Automation/.env`):

```env
# Server & Runtime Configuration
PORT=3000
NODE_ENV=development
CLIENT_URL=http://localhost:3000

# Groq LLM Configuration
GROQ_API_KEY=gsk_your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-20b
GROQ_DRAFT_MAX_ATTEMPTS=3

# Gmail SMTP Delivery
EMAIL_USER=your.email@gmail.com
EMAIL_APP_PASSWORD=abcd efgh ijkl mnop

# Resume Configuration
RESUME_PATH=./resume/resume.pdf

# Pacing, Batching & Safety (Path A)
DRY_RUN=1
BATCH_SIZE=3
BATCH_DELAY_MS=2700000
MIN_SEND_INTERVAL_MS=45000
SEND_JITTER_MAX_MS=20000

# WhatsApp Microservice Connection
WHATSAPP_SERVICE_URL=http://localhost:4000
WHATSAPP_API_KEY=super_secure_shared_secret_123
```

> [!TIP]
> **Always start with `DRY_RUN=1` (or `DRY_RUN=true`)!** In dry-run mode, drafts are validated by the safety gate and written directly to `data/drafts.json` without sending real emails or WhatsApp messages. Review the generated tone and facts before switching to live mode (`DRY_RUN=0`).

> [!IMPORTANT]
> **How to create a Gmail App Password:**
> 1. Visit your [Google Account Security](https://myaccount.google.com/security) settings.
> 2. Ensure **2-Step Verification** is turned on.
> 3. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords).
> 4. Create an entry called "Job Automation Bot" and paste the 16-character token into `EMAIL_APP_PASSWORD`.

---

## 🏃 Running the Application

### Option A: Docker Compose (Recommended for Full Stack)

The fastest and most reliable way to run both the web backend and the Baileys WhatsApp microservice is via Docker Compose:

```bash
# 1. Ensure profile.json and resume/resume.pdf are in place
# 2. Start all containers in detached mode
docker compose up -d
```

- **Web Dashboard**: Available at `http://localhost:3000`
- **WhatsApp Microservice**: Running on port `4000`
- **Persistence**: `./data`, `./whatsapp-service/data`, and `./resume` are mounted automatically as volumes.

To pair WhatsApp:
1. Open `http://localhost:3000` and view the WhatsApp QR status widget, or open `http://localhost:4000/whatsapp/qr`.
2. Scan the QR code using WhatsApp (**Linked Devices > Link a Device**).

To stop the services:
```bash
docker compose down
```

---

### Option B: Local Node.js Development

#### 1. Install Dependencies
```bash
# Clone the repository
git clone https://github.com/Jashan-randhawa/Job-mail-Automation.git
cd Job-mail-Automation

# Install root dependencies
npm install

# Install WhatsApp microservice dependencies
cd whatsapp-service
npm install
cd ..
```

#### 2. Start WhatsApp Microservice (Terminal 1)
```bash
cd whatsapp-service
cp .env.example .env
# Ensure PORT=4000 and WHATSAPP_API_KEY matches root .env
npm start
```

Visit `http://localhost:4000/whatsapp/qr` to scan the pairing QR code with your mobile phone.

#### 3. Start Backend & Web Server (Terminal 2)
```bash
# In the repository root
npm run dev
# Or for standard execution:
npm start
```

Open your browser at `http://localhost:3000`.

---

### Option C: Run via CLI Executable / NPX

The package is published as an executable command on GitHub Packages:

```bash
# Authenticate with GitHub Packages npm registry (in ~/.npmrc)
# @jashan-randhawa:registry=https://npm.pkg.github.com

# Run directly via npx
npx @jashan-randhawa/job-mail-automation

# Or install globally
npm install -g @jashan-randhawa/job-mail-automation
job-mail-automation
```

---

## 🧪 Verifying Your Setup

Run the built-in test suite to verify extraction, prompt construction, Groq retry handling, and rate limiting:

```bash
npm test
```

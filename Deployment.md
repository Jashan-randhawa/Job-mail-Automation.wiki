# 🌐 Deployment Guide

This guide covers deploying **Job Mail & WhatsApp Automation** across production environments, from multi-container Docker deployments to Vercel Serverless and PaaS platforms.

---

## 🚀 Deployment Platforms Matrix

| Deployment Strategy | Recommended For | Runtime Path | Persistent Storage |
|---|---|:---:|:---:|
| **Docker Compose / VPS** | Full stack (Web + Email Queue + WhatsApp) | Path A + WhatsApp | Host directory volume mounts |
| **GitHub Container Registry (GHCR)** | Kubernetes, Nomad, Docker Swarm, Portainer | Path A + WhatsApp | Container volume mounts |
| **Vercel Serverless** | Web dashboard + Email streaming (Path B) | Path B | Ephemeral (Stateless streaming) |
| **Render / Railway / Fly.io** | Cloud PaaS with separate web and WhatsApp service | Path A / Microservice | Cloud persistent disk volumes |
| **NPM CLI Global Run** | Local or self-hosted background worker | Path A | Native host filesystem |

---

## 🐳 1. Docker Compose Deployment (Recommended Full Stack)

The project includes an official `docker-compose.yml` configured to pull pre-built OCI images from the GitHub Container Registry.

### Step 1: Prepare Host Directories & Files
Create a deployment folder on your host:
```bash
mkdir -p outreach-deployment/data outreach-deployment/whatsapp-service/data outreach-deployment/resume
cd outreach-deployment
```

Place your candidate files:
- `profile.json` in the root folder.
- `resume.pdf` in the `resume/` directory.

### Step 2: Configure Environment (`.env`)
Create `.env` in the deployment directory:
```env
# Groq LLM
GROQ_API_KEY=gsk_your_groq_api_key

# Gmail SMTP
EMAIL_USER=your.email@gmail.com
EMAIL_APP_PASSWORD=abcd efgh ijkl mnop

# Security Secret
WHATSAPP_API_KEY=super_secure_random_key_123

# Pacing & Safety
DRY_RUN=0
```

### Step 3: Run Docker Compose
Download `docker-compose.yml` from the repository and launch:
```bash
docker compose up -d
```

Compose launches:
- `job-mail-backend` on port `3000` (mapped from `ghcr.io/jashan-randhawa/job-mail-automation:latest`).
- `job-mail-whatsapp` on port `4000` (mapped from `ghcr.io/jashan-randhawa/whatsapp-service:latest`).
- Auto-restart enabled (`unless-stopped`).
- Shared volume persistence for `./data`, `./whatsapp-service/data`, and `./resume`.

---

## 📦 2. GitHub Packages & CLI Deployment

The backend service is published as an executable package on GitHub Packages:

```bash
# Configure npm to pull @jashan-randhawa scope from GHCR
echo "@jashan-randhawa:registry=https://npm.pkg.github.com" >> ~/.npmrc
echo "//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN" >> ~/.npmrc

# Install globally or run on-demand
npm install -g @jashan-randhawa/job-mail-automation

# Execute directly in any directory containing profile.json and resume/
job-mail-automation
```

---

## ⚡ 3. Deploying to Vercel (Path B — Serverless)

Vercel provides zero-maintenance serverless hosting for the web dashboard and email outreach pipeline:

1. Import the repository into your [Vercel Dashboard](https://vercel.com/new).
2. The project contains `vercel.json` configuring:
   - Static Web UI: `public/`
   - Serverless Streaming API: `api/send-outreach.js` (60s max execution duration)
   - Analytics & Speed Insights: Automatically active via `@vercel/analytics` and `@vercel/speed-insights`.
3. Add Environment Variables in Vercel Project Settings:
   - `GROQ_API_KEY`
   - `EMAIL_USER`
   - `EMAIL_APP_PASSWORD`
   - `DRY_RUN=0`
   - `POST_SEND_COOLDOWN_MS=45000`
4. Deploy. Users can immediately submit LinkedIn postings and watch real-time NDJSON streaming progress directly in the web UI.

> [!NOTE]
> Because WhatsApp Web protocols require a persistent WebSocket connection, the WhatsApp microservice cannot run inside Vercel's ephemeral serverless functions. Run WhatsApp either via Docker or on an always-on host (Railway/Render) and point `WHATSAPP_SERVICE_URL` to it.

---

## 🚂 4. Deploying to Railway

The `whatsapp-service/` directory contains `railway.json` for seamless deployment:

1. In Railway, click **New Project** → **Deploy from GitHub repo**.
2. Set the Root Directory to `/whatsapp-service`.
3. Railway automatically detects `railway.json` and builds via Dockerfile.
4. Add a **Persistent Volume** mounted at `/app/data` to preserve the `./data/wa-session` multi-file credentials across restarts.
5. Set environment variables:
   - `PORT=4000`
   - `WHATSAPP_API_KEY=your_shared_secret`
   - `WHATSAPP_SESSION_DIR=/app/data/wa-session`
   - `WHATSAPP_PERSIST_PATH=/app/data/sent-contacts.json`

---

## ☁️ 5. Deploying to Render

The repository includes `whatsapp-service/render.yaml` for Infrastructure-as-Code deployment:

### Backend Service (Path A)
1. In Render, select **New Web Service**.
2. Select **Node** environment with build command `npm install` and start command `npm start`.
3. Add a **Persistent Disk** mounted at `/data` to persist `queue-state.json`.

### WhatsApp Microservice
1. Create a background Web Service pointing to `whatsapp-service/`.
2. Add a **Persistent Disk** mounted at `/app/data` for WhatsApp session keys.
3. Configure `WHATSAPP_API_KEY` and set the service URL in the main backend environment.

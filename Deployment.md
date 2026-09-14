# 🌐 Deployment Guide

This guide covers deploying **Job Mail & WhatsApp Automation** across cloud environments.

---

## 🚀 Deployment Options

| Platform | Recommended For | Runtime Path | Persistent State |
|---|---|:---:|:---:|
| **Render / Railway / Fly.io** | Full server with queue | Path A | Supported with persistent disk |
| **Vercel** | Serverless web dashboard | Path B | Ephemeral (Stateless streaming) |
| **Self-Hosted VPS (Ubuntu)** | Complete email + WhatsApp | Path A + Microservice | Native local filesystem |

---

## 📦 1. Deploying to Render (Path A)

1. Fork or push your repository to GitHub.
2. Go to [Render Dashboard](https://dashboard.render.com) and click **New + > Web Service**.
3. Connect your repository and select:
   - **Environment**: `Node`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
4. Configure Environment Variables in Render:
   - `PORT`: `3000`
   - `NODE_ENV`: `production`
   - `GROQ_API_KEY`: `gsk_...`
   - `GMAIL_USER`: `you@gmail.com`
   - `GMAIL_APP_PASS`: `your 16-char app pass`
   - `DRY_RUN`: `false`
5. *(Optional)* Add a Persistent Disk mounted at `/data` to retain queue history across redeploys.

---

## ⚡ 2. Deploying to Vercel (Path B)

1. Import the repository into [Vercel](https://vercel.com).
2. The project contains `vercel.json` configured to map:
   - Static frontend: `public/`
   - Serverless API route: `api/send-outreach.js`
3. Add your environment variables in Vercel Project Settings:
   - `GROQ_API_KEY`
   - `GMAIL_USER`
   - `GMAIL_APP_PASS`
   - `DRY_RUN`
4. Deploy. Submissions will stream real-time NDJSON progress updates directly to the web UI.

---

## 💬 3. Deploying WhatsApp Microservice

Because WhatsApp Web protocols require a persistent WebSocket connection, the WhatsApp microservice **cannot run on serverless platforms like Vercel**.

Recommended hosting:
- Run locally on your development machine when conducting outreach sessions.
- Or host on a **Railway / Render / VPS** service with persistent volume storage for `WHATSAPP_SESSION_DIR`.

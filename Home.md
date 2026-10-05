# ⚡ Job Mail & WhatsApp Automation — Wiki

<div align="center">

![GitHub repo size](https://img.shields.io/github/repo-size/Jashan-randhawa/Job-mail-Automation?style=flat-square&logo=github&color=blue)
![Version](https://img.shields.io/badge/version-1.4.1-blue?style=flat-square)
![Node.js Version](https://img.shields.io/badge/Node.js-v18%2B%20%7C%20ESM-339933?style=flat-square&logo=node.js&logoColor=white)
![Express Version](https://img.shields.io/badge/Express-5.x-000000?style=flat-square&logo=express&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-GHCR%20Images-2496ED?style=flat-square&logo=docker&logoColor=white)
![npm](https://img.shields.io/badge/npm-CLI%20%26%20Package-CB3837?style=flat-square&logo=npm&logoColor=white)
![Groq](https://img.shields.io/badge/Groq%20Cloud-Ultra--Fast%20LLM-F55036?style=flat-square&logo=groq&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Baileys%20WebSocket-25D366?style=flat-square&logo=whatsapp&logoColor=white)

<br />

Welcome to the official developer documentation and architecture wiki for **Job Mail & WhatsApp Automation** (Repository: [Jashan-randhawa/Job-mail-Automation](https://github.com/Jashan-randhawa/Job-mail-Automation)).

**Job Mail & WhatsApp Automation** is an autonomous, fact-grounded multichannel recruiter outreach platform powered by **Groq Cloud LLMs**, **unpooled Gmail SMTP**, and **Baileys WhatsApp Web automation**, deployable as an interactive web dashboard, standalone CLI executable, or orchestrated multi-container Docker stack.

</div>

---

## 🧭 Wiki Directory

| Page | Description |
|---|---|
| 🚀 **[[Getting Started]]** | Prerequisites, `profile.json` configuration, Gmail App Password setup, Docker Compose quickstart, and CLI usage |
| 🏗️ **[[Architecture]]** | Deep architectural breakdown: Dual execution paths, multi-container architecture, queue state machine, and data flow |
| ⚙️ **[[Environment Variables]]** | Exhaustive reference table for all configuration flags across backend server, Vercel function, and WhatsApp services |
| 🔌 **[[API Reference]]** | REST endpoint contracts, NDJSON streaming protocol, payloads, response structures, and proxy routes |
| 💬 **[[WhatsApp Integration]]** | Baileys WhatsApp microservice, QR pairing, session persistence, and PDF resume transmission |
| 🌐 **[[Deployment]]** | Production deployment strategies for Docker Compose, GHCR containers, Render, Railway, Fly.io, and Vercel |
| 🛡️ **[[Safety & Anti-Ban]]** | Pre-send safety gate, placeholder interception, Groq rate limiting with retry jitter, and deliverability safeguards |
| 🛡️ **[[Admin Portal]]** | Operational dashboard, queue invariants, stuck job detection, safe recovery workflows, and SMTP probes |
| ❓ **[[Troubleshooting & FAQ]]** | Step-by-step diagnostic solutions for SMTP, Groq, Baileys, Docker, and cooldown edge cases |
| 📜 **[[Changelog]]** | Release history, architectural evolutions, and feature progression through v1.5.0 |

---

## ⚡ System Workflow at a Glance

```mermaid
flowchart TB
    Post["LinkedIn Recruiter Post / Raw Text"] --> Extractor["Regex Email & Phone Extractor"]
    
    subgraph Core["Core Intelligence Engine"]
        Extractor --> Classifier["Role Classifier (Tech / Sales / Support / Hybrid)"]
        Profile[("Candidate Profile (profile.json)")] --> Classifier
        Classifier --> LLM["Groq High-Throughput LLM (with Retry Resilience)"]
        LLM --> Draft["Personalized Outreach Draft"]
        Draft --> Gate{"Pre-Send Safety Gate"}
    end

    Gate -->|Passed Validation| Dispatcher{"Channel Dispatcher"}
    Gate -->|Rejected / Hallucination / Placeholders| Abort["Discard & Log Failure"]

    subgraph Channels["Outreach Delivery"]
        Dispatcher -->|Email Channel| SMTP["Gmail SMTP (Unpooled Nodemailer)"]
        Dispatcher -->|WhatsApp Channel| Baileys["Baileys WhatsApp Microservice"]
    end

    SMTP --> Inbox[("Recruiter Email Inbox + Resume PDF")]
    Baileys --> WA[("Recruiter WhatsApp + Resume PDF")]
```

---

## 🌟 Core Platform Highlights

- **🤖 LLM-Drafted, Role-Aware Outreach**: Automatically classifies job descriptions into Technical, Sales, Customer Support, or Hybrid, and selects tailored bullet points from your candidate profile.
- **🔄 Fault-Tolerant Generation**: Automatically retries flaky Groq responses with exponential jitter on JSON validation failures, 429 rate limits, and 5xx server errors (`GROQ_DRAFT_MAX_ATTEMPTS`).
- **🔍 Intelligent De-obfuscation**: Extracts recruiter contact addresses even when deliberately obscured (e.g. `hr [at] company [dot] com`, spaced strings, or parenthesis) alongside international phone numbers.
- **🛡️ Pre-Send Safety Gate**: Automatically discards drafts containing unreplaced bracketed placeholders (e.g. `[Company Name]`), hallucinated claims, or unmet job eligibility criteria.
- **📎 Dual-Channel Resume Delivery**: Attaches your candidate PDF resume automatically to outbound emails and WhatsApp dispatches.
- **⚡ Dual Runtime Capabilities**:
  - **Path A (Express Server / Docker)**: Atomic JSON queue persistence, randomized human jitter, and batch pacing for sustained outreach campaigns.
  - **Path B (Vercel Serverless)**: Stateless one-shot execution with real-time NDJSON event streaming and server-side cooldown pacing.
- **🐳 Multi-Container Orchestration & Packages**:
  - Published Docker images on GitHub Container Registry: `ghcr.io/jashan-randhawa/job-mail-automation` and `whatsapp-service`.
  - Ready-to-run `docker-compose.yml` orchestrating both microservices with persistent volume mounts.
  - Executable CLI and modular library published to GitHub Packages (`@jashan-randhawa/job-mail-automation`).
- **💬 Built-in WhatsApp Microservice**: Baileys WebSocket protocol integration, persistent session authentication, QR code pairing, and instant on-demand recruiter outreach.
- **📈 Integrated Telemetry**: Built-in Vercel Web Analytics and Speed Insights instrumentation.

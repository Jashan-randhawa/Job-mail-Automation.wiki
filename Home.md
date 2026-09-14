# ⚡ Job Mail & WhatsApp Automation — Wiki

Welcome to the official developer documentation and architecture wiki for **Job Mail & WhatsApp Automation** (Repository: [Jashan-randhawa/Job-mail-Automation](https://github.com/Jashan-randhawa/Job-mail-Automation)).

Job Mail & WhatsApp Automation is an autonomous, fact-grounded multichannel recruiter outreach bot powered by **Groq Cloud LLMs**, **unpooled Gmail SMTP**, and **Baileys WhatsApp Web automation**.

---

## 🧭 Wiki Directory

| Page | Description |
|---|---|
| 🚀 **[[Getting Started]]** | Prerequisites, `profile.json` configuration, Gmail App Password setup, and local run guide |
| 🏗️ **[[Architecture]]** | Deep architectural breakdown: Dual execution paths, queue state machine, and data flow |
| ⚙️ **[[Environment Variables]]** | Exhaustive reference table for all configuration flags across backend and WhatsApp services |
| 🔌 **[[API Reference]]** | REST endpoint contracts, NDJSON streaming protocol, payloads, and response structures |
| 💬 **[[WhatsApp Integration]]** | Baileys WhatsApp microservice, QR pairing, session persistence, and PDF resume transmission |
| 🌐 **[[Deployment]]** | Production deployment strategies for Render, Railway, Fly.io, and Vercel Serverless |
| 🛡️ **[[Safety & Anti-Ban]]** | Pre-send safety gate, placeholder interception, Groq rate limiting, and email/WhatsApp deliverability |
| ❓ **[[Troubleshooting & FAQ]]** | Step-by-step diagnostic solutions for common failure modes and edge cases |
| 📜 **[[Changelog]]** | Release history, architectural evolutions, and feature progression |

---

## ⚡ System Workflow at a Glance

```mermaid
flowchart TB
    Post["LinkedIn Recruiter Post / Text"] --> Extractor["Regex Email & Phone Extractor"]
    
    subgraph Core["Core Intelligence Engine"]
        Extractor --> Classifier["Role Classifier (Tech / Sales / Support / Hybrid)"]
        Profile[("Candidate Profile (profile.json)")] --> Classifier
        Classifier --> LLM["Groq High-Throughput LLM"]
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
- **🔍 Intelligent De-obfuscation**: Extracts recruiter contact addresses even when deliberately obscured (e.g. `hr [at] company [dot] com`, spaced strings, or parenthesis).
- **🛡️ Pre-Send Safety Gate**: Automatically discards drafts containing unreplaced bracketed placeholders (e.g. `[Company Name]`), hallucinated claims, or unmet job eligibility criteria.
- **📎 Dual-Channel Resume Delivery**: Attaches your candidate PDF resume automatically to outbound emails and WhatsApp dispatches.
- **⚡ Dual Runtime Capabilities**:
  - **Path A (Express Server)**: Atomic JSON queue persistence, randomized human jitter, and batch pacing for sustained outreach campaigns.
  - **Path B (Vercel Serverless)**: Stateless one-shot execution with real-time NDJSON event streaming for low-maintenance hosting.
- **💬 Built-in WhatsApp Microservice**: Persistent session authentication, QR code pairing, and instant on-demand recruiter outreach.

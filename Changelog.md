# 📜 Changelog

All notable changes and architectural milestones for **Job Mail & WhatsApp Automation**.

---

## Phase 10 — WhatsApp Channel Integration & Dual Runtime Polish
- **WhatsApp Microservice**: Added standalone Baileys WebSocket protocol service with QR code onboarding and session persistence.
- **PDF Resume on WhatsApp**: Implemented direct document transmission for candidate resume PDF alongside introductory messages.
- **Multichannel API**: Extended `/api/send-outreach` to accept `channel: "email" | "whatsapp" | "both"`.
- **NDJSON Streaming**: Implemented real-time event streaming for serverless Vercel execution (Path B).
- **Atomic Persistence**: Stabilized queue crash-recovery via temporary file writes and POSIX renames.

---

## Phase 9 — Pre-Send Safety Gate & Placeholder Interceptor
- **Draft Safety Engine**: Built `draftSafety.js` to intercept hallucinated bracket placeholders (`[Company]`, `[Role]`).
- **Eligibility Guard**: Added heuristic checks to detect mandatory regional certifications or security clearances before sending.
- **Dry-Run Auditing**: Implemented JSON logging of candidate drafts in dry-run mode for quality verification.

---

## Phase 8 — Role Classification & Fact Mapping
- **Domain Verticals**: Implemented classification into Technical, Sales, Customer Support, and Hybrid domains.
- **Dynamic Profile Resolver**: Automatically extracts matching bullet points from candidate profile based on classified domain.
- **De-obfuscation Engine**: Extended regex parser to handle obfuscated email tokens (`[at]`, `[dot]`, spaced characters).

---

## Phase 1–7 — Core Foundation
- Initial Express server, Nodemailer integration, Groq LLM prompt pipelines, and responsive web dashboard.

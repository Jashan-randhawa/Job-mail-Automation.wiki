Visual Mermaid Architecture Flow: Added an end-to-end flowchart tracing raw post ingestion 
→
→ contact deobfuscator 
→
→ Groq sliding-window limiter 
→
→ pre-send safety gate 
→
→ unpooled SMTP / Baileys on-demand delivery.
Pre-Send Safety Gate Deep Dive (services/draftSafety.js):
Placeholder Interception: Detailed explanation of /\[[^\]]{1,40}\]/ regex scanning subject & body to catch LLM tokens like [Company Name] or [Hiring Team].
Protected Eligibility Guardrails: How eligibilityFlag catches citizenship/licensing mismatches and skips dispatches rather than applying under false pretenses.
Structural Boundary Constraints: Minimum 50-character body requirement and subject presence checks.
Groq Sliding-Window Limiter Math (services/groqRateLimiter.js):
Explains why the 8,000 TPM limit gets exhausted before the 30 RPM limit due to the ~3,800 token fixed prompt template.
Details the token reservation algorithm with 10% safety margin (SAFETY_MARGIN = 0.9), asynchronous blocking (msUntilCapacity), and post-response usage reconciliation (handle.settle()).
Gmail Deliverability & Anti-Spam Hygiene:
Why unpooled fresh TLS handshakes (pool: false) prevent frozen sockets during long idle delays.
Mathematical model of randomized inter-batch delays and intra-batch jitter: 
Δ
t
=
MIN_ITEM_DELAY_MS
+
random
(
)
×
(
MAX_ITEM_DELAY_MS
−
MIN_ITEM_DELAY_MS
)
Δt=MIN_ITEM_DELAY_MS+random()×(MAX_ITEM_DELAY_MS−MIN_ITEM_DELAY_MS)
Recommended daily volume ceilings for personal Gmail vs. Google Workspace.
The 5 Commandments of WhatsApp Safety:
On-demand targeted sending, warm account requirements, natural PDF document transmission, and credential directory isolation.
Dry-Run Safety Harness: Inspecting generated outreach in data/dry-run-drafts.json before sending live dispatches.

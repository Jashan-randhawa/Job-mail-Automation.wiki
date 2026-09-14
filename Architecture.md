# 🏗️ System Architecture

Job Mail & WhatsApp Automation is engineered with a modular, dual-runtime architecture.

---

## ⚖️ Dual Runtime Model

The application can execute in two distinct operational modes:

```
                          +------------------------------------------+
                          |        Incoming Outreach Request         |
                          +------------------------------------------+
                                               |
                                               v
                        +----------------------------------------------+
                        |           Dual Runtime Decision              |
                        +----------------------------------------------+
                                       /                \
                                      /                  \
                                     v                    v
                  +-----------------------+     +-------------------------+
                  |  Path A: server.js    |     | Path B: send-outreach.js|
                  |  (Persistent Express) |     | (Serverless Vercel)     |
                  +-----------------------+     +-------------------------+
                  | - In-memory Job Queue |     | - 100% Stateless        |
                  | - Atomic JSON Store   |     | - Real-time NDJSON Stream|
                  | - Batching & Jitter   |     | - Warm Instance Cooldown|
                  | - Pollable Job State  |     | - Auto-terminating      |
                  +-----------------------+     +-------------------------+
```

### Path A: Express Persistent Server (`server.js`)
- **Queue State Machine**: Incoming requests enter an in-memory job queue with states: `queued` $	o$ `drafting` $	o$ `drafted` $	o$ `sending` $	o$ `sent` / `failed`.
- **Atomic Persistence**: Queue state is atomically committed to disk via temporary file creation and POSIX rename in `persistence/store.js`. If the server crashes or restarts, pending jobs resume automatically.
- **Human-like Pacing**: Processes dispatches in batches of `BATCH_SIZE` separated by `BATCH_DELAY_MS`, with randomized inter-message jitter (`MIN_ITEM_DELAY_MS` to `MAX_ITEM_DELAY_MS`).

### Path B: Serverless Vercel Function (`api/send-outreach.js`)
- **Stateless Execution**: Runs as an ephemeral serverless function.
- **NDJSON Streaming**: Streams live status events (`{"step":"extracting"}`, `{"step":"drafting"}`, etc.) over HTTP chunked transfer encoding directly to the web dashboard.
- **Instance Cooldown**: Enforces `POST_SEND_COOLDOWN_MS` to prevent burst abuse on warm serverless instances.

---

## 🔍 Core Pipeline Subsystems

### 1. Contact Extraction (`services/emailExtractor.js`)
Ingests arbitrary raw text from job boards and executes multi-pattern regex extraction:
- Standard email pattern matching.
- Obfuscated syntax decoding: `name [at] domain [dot] com`, `name (at) domain . com`.
- Whitespace collapsed token extraction.
- International E.164 phone number extraction for WhatsApp channels.

### 2. Intelligence & Drafting Engine (`services/cerebrasService.js`)
- Queries Groq LLM API with customized prompt constraints.
- Categorizes the position into one of 4 domain verticals: **Technical**, **Sales & Business Development**, **Customer Support**, or **General Hybrid**.
- Injects verified facts from candidate `profile.json` matching that domain.
- Generates subject line, personalized hook, metric-backed proof paragraph, logistics availability, and call to action.

### 3. Pre-Send Safety Gate (`services/draftSafety.js`)
Every draft must pass 4 verification tests before any outbound socket handshake:
1. **Placeholder Rejection**: Detects un-interpolated brackets like `[Company]`, `[Hiring Manager]`, `[Role]`.
2. **Length Boundaries**: Verifies body length is between 250 and 2,500 characters.
3. **Subject Validation**: Ensures subject line is present and under 120 characters.
4. **Eligibility Guardrails**: Checks if the job post requires non-negotiable citizenship, clearance, or local certifications not present in the candidate profile.

---

## 🗄️ Persistence Layer (`persistence/store.js`)

To prevent JSON corruption during power loss or server restarts, state transitions are written using an atomic two-phase commit:
1. Write entire serialized state to a temporary file (`queue-state.json.tmp`).
2. Flush file descriptors to physical disk.
3. Perform atomic filesystem rename (`fs.renameSync`) over the target file (`queue-state.json`).

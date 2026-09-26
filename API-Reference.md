# 🔌 API Reference

Detailed technical documentation for all HTTP endpoints exposed by the main backend application (`server.js`), Vercel serverless streaming handler (`api/send-outreach.js`), and the standalone WhatsApp microservice (`whatsapp-service/server.js`).

---

## 🚀 Main Application API

Base URL: `http://localhost:3000` (or your deployed server domain)

### 1. Submit Outreach Dispatch
Initiates a single or dual-channel outreach request. On Path A, enqueues the job and immediately returns an HTTP 202 Accepted response. On Path B (Vercel), streams real-time NDJSON progress events.

- **Endpoint**: `POST /api/send-outreach`
- **Content-Type**: `application/json`

#### Request Payload
```json
{
  "postText": "Hiring a Senior Backend Engineer at Acme! Send your resume to hr@acme.com or ping on WhatsApp +1234567890",
  "channel": "both",
  "recipientEmail": "hr@acme.com",
  "recipientPhone": "+1234567890"
}
```

| Parameter | Type | Required | Description |
|---|---|:---:|---|
| `postText` | String | Yes | Raw text from LinkedIn post, hiring announcement, or job board |
| `channel` | String | No | Target channel: `"email"` (default), `"whatsapp"`, or `"both"` |
| `recipientEmail` | String | No | Target email address (auto-extracted from `postText` if omitted) |
| `recipientPhone` | String | No | Target phone number in E.164 international format (required for WhatsApp) |

#### Path A Response (`202 Accepted`)
```json
{
  "id": "e3f81e3a-965a-4b9b-86d3-2fcf3e680a11",
  "jobId": "e3f81e3a-965a-4b9b-86d3-2fcf3e680a11",
  "jobIds": [
    "e3f81e3a-965a-4b9b-86d3-2fcf3e680a11",
    "f4b82d1c-1234-4a5b-9c7d-3ade4f561b22"
  ],
  "channel": "both",
  "recipientEmail": "hr@acme.com",
  "recipientPhone": "+1234567890",
  "emailAutoDetected": false,
  "phase": "queued",
  "postExcerpt": "Hiring a Senior Backend Engineer at Acme!...",
  "createdAt": 1727330000000
}
```

#### Path B Response (`200 OK`, `Content-Type: application/x-ndjson`)
Emits newline-delimited JSON events over HTTP chunked streaming:
```json
{"jobId":"b49a1c...","phase":"queued","channel":"both","message":"Request received for email + WhatsApp."}
{"jobId":"b49a1c...","phase":"drafting","channel":"email","message":"Generating personalized email draft."}
{"jobId":"b49a1c...","phase":"sending","channel":"both","message":"Sending email via SMTP and WhatsApp greeting directly."}
{"jobId":"b49a1c...","phase":"sent","channel":"both","message":"Dispatched successfully to both channels."}
```

---

### 2. Poll Job Status (Path A)
Retrieves the execution state, generated draft details, error reasons, and timestamps for an individual job.

- **Endpoint**: `GET /api/status/:jobId`
- **Response (`200 OK`)**:
```json
{
  "id": "e3f81e3a-965a-4b9b-86d3-2fcf3e680a11",
  "phase": "sent",
  "channel": "email",
  "recipientEmail": "hr@acme.com",
  "subject": "Application: Senior Backend Engineer — Alex Doe",
  "concept": {
    "roleType": "tech",
    "selectedFacts": ["Built distributed microservices..."]
  },
  "draft": {
    "subject": "Application: Senior Backend Engineer — Alex Doe",
    "body": "Hi Acme Hiring Team,\n\nI noticed your opening for..."
  },
  "createdAt": 1727330000000,
  "updatedAt": 1727330045000,
  "sentAt": 1727330045000
}
```

---

### 3. List Queue Jobs & Metrics (Path A)
Returns active, queued, and historical jobs alongside aggregated state counters.

- **Endpoint**: `GET /api/jobs`
- **Response (`200 OK`)**:
```json
{
  "jobs": [
    {
      "id": "e3f81e3a-965a-4b9b-86d3-2fcf3e680a11",
      "phase": "sent",
      "channel": "email",
      "recipientEmail": "hr@acme.com",
      "createdAt": 1727330000000
    }
  ],
  "counts": {
    "total": 1,
    "queued": 0,
    "processing": 0,
    "drafting": 0,
    "waiting": 0,
    "sending": 0,
    "sent": 1,
    "rejected": 0,
    "draft_failed": 0,
    "send_failed": 0,
    "send_unknown": 0
  }
}
```

---

### 4. Retry a Failed Job (Path A)
Re-enqueues a job that previously entered `rejected`, `draft_failed`, or `send_failed`.

- **Endpoint**: `POST /api/jobs/:jobId/retry`
- **Response (`200 OK`)**:
```json
{
  "success": true,
  "jobId": "e3f81e3a-965a-4b9b-86d3-2fcf3e680a11",
  "phase": "queued",
  "message": "Job re-queued successfully"
}
```

---

### 5. WhatsApp Proxy Status & QR Endpoints (Main Server)
Proxies status inquiries and pairing QR codes from the backend server to the microservice without requiring the client to connect directly to port 4000:

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/whatsapp/status` | Proxies connection state, message counts, and microservice status |
| `GET` | `/api/whatsapp/qr` | Proxies current base64 QR code and connection state for mobile pairing |

---

## 💬 WhatsApp Microservice API

Base URL: `http://localhost:4000` (or container service `http://whatsapp-service:4000`)  
Header: `x-api-key: <WHATSAPP_API_KEY>` (required on all routes except `/healthz`)

### 1. Retrieve Pairing QR Code
Returns the active QR code string and Data URL for mobile linking.

- **Endpoint**: `GET /whatsapp/qr`
- **Response (`200 OK`)**:
```json
{
  "status": "qr",
  "qrDataUrl": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
  "qrString": "2@...==,..."
}
```
*Note: If the session is already authenticated, returns `{"status":"connected"}`.*

---

### 2. Microservice Connection Status
Checks connection health, authenticated phone number, and total send tally.

- **Endpoint**: `GET /whatsapp/status`
- **Response (`200 OK`)**:
```json
{
  "status": "connected",
  "connected": true,
  "phone": "15551234567@s.whatsapp.net",
  "totalSent": 24,
  "recentSends": [
    {
      "phone": "+1234567890",
      "sentAt": "2026-09-26T01:30:00.000Z",
      "attachmentSent": true,
      "messageId": "BAE59F2309A4"
    }
  ]
}
```

---

### 3. Send On-Demand WhatsApp Message
Dispatches a personalized or default greeting directly to a recruiter alongside the candidate resume PDF.

- **Endpoint**: `POST /whatsapp/send`
- **Content-Type**: `application/json`

#### Request Payload
```json
{
  "phone": "+1234567890",
  "message": "Hi, I saw your post regarding the Backend Engineer role and would love to connect. I've attached my resume.",
  "attachResume": true
}
```

#### Response (`200 OK`)
```json
{
  "success": true,
  "phone": "+1234567890",
  "messageId": "3EB04F18B991",
  "attachmentSent": true,
  "previouslySent": false,
  "sentAt": "2026-09-26T01:30:00.000Z"
}
```

---

### 4. Contact History
Returns the audit log of all phone numbers that have received an outreach message.

- **Endpoint**: `GET /whatsapp/history`
- **Response (`200 OK`)**:
```json
{
  "totalSent": 24,
  "sentLog": [
    {
      "phone": "+1234567890",
      "sentAt": "2026-09-26T01:30:00.000Z",
      "attachmentSent": true,
      "messageId": "3EB04F18B991"
    }
  ]
}
```

---

### 5. Public Healthcheck
Liveness endpoint for container orchestrators (Docker, Kubernetes, Render).

- **Endpoint**: `GET /healthz`
- **Headers**: None required
- **Response (`200 OK`)**:
```json
{
  "ok": true
}
```

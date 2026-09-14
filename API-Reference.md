# 🔌 API Reference

Detailed technical documentation for all HTTP endpoints across the main server and the WhatsApp microservice.

---

## 🚀 Main Application API

Base URL: `http://localhost:3000`

### 1. Submit Outreach Job
Initiates an outreach workflow. On Path A, queues the job and returns a job ID. On Path B (Vercel), streams NDJSON status events.

- **Endpoint**: `POST /api/send-outreach`
- **Content-Type**: `application/json`

#### Request Body
```json
{
  "postText": "Hiring Full Stack Engineer at Acme! Send CV to hr@acme.com or reach out on WhatsApp +919876543210",
  "channel": "both",
  "recipientEmail": "hr@acme.com",
  "recipientPhone": "+919876543210"
}
```

| Field | Type | Required | Description |
|---|---|:---:|---|
| `postText` | String | Yes | Raw text from LinkedIn post or hiring announcement |
| `channel` | String | No | Target channel: `"email"`, `"whatsapp"`, or `"both"` (default: `"email"`) |
| `recipientEmail` | String | No | Manual override for target email address |
| `recipientPhone` | String | No | Manual override for target WhatsApp phone number |

#### Path A Response (`202 Accepted`)
```json
{
  "success": true,
  "jobId": "job_1726300000000_abc123",
  "status": "queued",
  "message": "Outreach job queued successfully"
}
```

---

### 2. Check Job Status (Path A)
Polls the execution state of an asynchronous job in the persistent queue.

- **Endpoint**: `GET /api/status/:jobId`
- **Response (`200 OK`)**:
```json
{
  "jobId": "job_1726300000000_abc123",
  "status": "sent",
  "channel": "both",
  "recipientEmail": "hr@acme.com",
  "recipientPhone": "+919876543210",
  "subject": "Full Stack Engineer Application — Jashanpreet Singh",
  "createdAt": "2026-09-14T12:00:00.000Z",
  "sentAt": "2026-09-14T12:01:15.000Z"
}
```

---

### 3. Inspect Active Queue (Path A)
Returns high-level statistics and pending items in the queue.

- **Endpoint**: `GET /api/queue`
- **Response (`200 OK`)**:
```json
{
  "total": 5,
  "queued": 2,
  "processing": 1,
  "completed": 2,
  "isPaused": false
}
```

---

## 💬 WhatsApp Microservice API

Base URL: `http://localhost:3001` (or configured microservice port)

### 1. Retrieve QR Code for Pairing
Returns the active pairing QR code to establish a WhatsApp session.

- **Endpoint**: `GET /whatsapp/qr`
- **Headers**: `x-api-key: your_api_key`
- **Response (`200 OK`)**:
```json
{
  "success": true,
  "status": "qr_ready",
  "qr": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA...",
  "message": "Scan with WhatsApp > Linked Devices"
}
```

---

### 2. Session Status
Checks whether the WhatsApp microservice is authenticated and ready to send messages.

- **Endpoint**: `GET /whatsapp/status`
- **Response (`200 OK`)**:
```json
{
  "connected": true,
  "phoneNumber": "919876543210",
  "totalSent": 18,
  "uptime": 3600
}
```

---

### 3. Send On-Demand Outreach Message
Transmits a direct message and attaches the candidate's PDF resume.

- **Endpoint**: `POST /whatsapp/send`
- **Headers**: `x-api-key: your_api_key`, `Content-Type: application/json`

#### Request Body
```json
{
  "phone": "+919876543210",
  "message": "Hi, I noticed your post regarding the Engineering position at Acme. I have attached my resume for your consideration.",
  "attachResume": true
}
```

#### Response (`200 OK`)
```json
{
  "success": true,
  "phone": "919876543210@s.whatsapp.net",
  "messageId": "BAE59F2309A4",
  "sentAt": "2026-09-14T12:00:00.000Z"
}
```

# SENTRIX — API Reference

> FastAPI backend | Base URL: `http://localhost:8000`

All endpoints (except `/login` and `/logout`) require a valid `session_token` cookie.

---

## Authentication

### `GET /login`
Renders the login page.

**Response:** HTML (login.html template)

---

### `POST /login`
Authenticate and issue a session cookie.

**Form data:**
- `password` (string) — must match `SENTRIX_PASSWORD` env var

**Success:** Redirects to `/dashboard` with `session_token` cookie (12h, httponly)
**Failure:** Re-renders login page with error message

---

### `GET /logout`
Destroys the session cookie.

**Response:** Redirect to `/login`

---

## Page Routes (HTML, auth required)

| Method | Path | Template | Description |
|---|---|---|---|
| GET | `/` | — | Redirects to `/dashboard` |
| GET | `/dashboard` | `dashboard.html` | Main command center |
| GET | `/live` | `live.html` | MJPEG camera stream view |
| GET | `/events` | `events.html` | Event history log |
| GET | `/alerts` | `alerts.html` | Alert snapshot gallery |
| GET | `/evidence` | `evidence.html` | Encrypted evidence vault |
| GET | `/dispatch` | `dispatch.html` | Emergency dispatch center |
| GET | `/authorized` | `authorized.html` | Face enrollment management |

---

## API Routes (JSON, auth required)

### `GET /api/metrics`
Returns the current system state.

**Response:**
```json
{
  "tci": 0.42,
  "level": 2,
  "status": "SUSPICIOUS",
  "reason": "Unusual activity detected",
  "incident_type": "intrusion",
  "scores": {
    "vision": 0.6, "audio": 0.1, "motion": 0.5,
    "behaviour": 0.3, "identity": 0.4, "weapon": 0.0, "fire": 0.0,
    "theft": 0.0, "harmful": 0.0, "intrusion": 0.45
  },
  "top_factors": [
    {"name": "vision", "score": 0.6, "weight": 0.2, "contribution": 0.12}
  ],
  "uncertainty": 0.38,
  "confidence_band": [0.34, 0.50],
  "cloud_online": true,
  "latency_avg": 0.031,
  "latency_p95": 0.052,
  "fps": 28.7,
  "queue_depth": 0
}
```

---

### `GET /api/health`
Returns the health status of all subsystems.

**Response:**
```json
{
  "camera_available": true,
  "mic_available": true,
  "yolo_available": true,
  "face_available": true,
  "cloud_available": true
}
```

---

### `GET /api/dispatch/latest`
Returns the most recent PENDING dispatch package, or `{}`.

**Response:**
```json
{
  "id": "dispatch-uuid4",
  "incident_type": "weapon",
  "level": 5,
  "tci": 0.91,
  "user_name": "Kartik Garg",
  "user_address": "123 Main St",
  "user_phone": "+911234567890",
  "camera_location": "Living Room",
  "snapshot_url": "http://localhost:8000/static/alerts/alert_20261004.jpg",
  "evidence_hash": "abc123...",
  "recommended_authority": "POLICE",
  "status": "PENDING",
  "created_at": "2026-10-04 16:45:22"
}
```

---

### `POST /api/dispatch/{dispatch_id}/send/{authority}`
Send a dispatch package to emergency services.

**Path parameters:**
- `dispatch_id` (string) — UUID of the dispatch package
- `authority` (string) — `POLICE` or `FIRE`

**Response:**
```json
{"status": "sent"}
// or
{"status": "error"}
```

---

### `POST /authorized/upload`
Upload a face image for enrollment.

**Form data:** `file` (image/jpeg or image/png, max 10MB)

**Response:**
```json
{"status": "ok", "filename": "resident_kartik.jpg"}
// or
{"status": "error", "detail": "Only JPEG and PNG image files are allowed."}
```

---

### `DELETE /api/authorized/{filename}`
Remove an enrolled face.

**Path parameter:** `filename` (string) — sanitized filename

**Response:**
```json
{"status": "success", "message": "Face deleted"}
// or 404 if not found
```

---

## Streaming Routes

### `GET /video`
MJPEG live camera stream with HUD overlay.

**Auth required:** Yes (session cookie)
**Content-Type:** `multipart/x-mixed-replace; boundary=frame`
**Usage:** `<img src="/video">` in HTML

---

## WebSocket

### `WS /ws/threat`
Real-time threat state push channel.

**Auth:** Validates `session_token` cookie before accepting (closes with code 1008 if invalid)
**Push frequency:** Every 0.5 seconds
**Payload:** Same schema as `GET /api/metrics`

```javascript
// Client-side example
const ws = new WebSocket('ws://localhost:8000/ws/threat');
ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log(data.tci, data.level, data.status);
};
```

---

## Error Handling

| HTTP Code | Meaning |
|---|---|
| 200 | Success |
| 302 | Redirect (login success) |
| 307 | Redirect to `/login` (unauthenticated) |
| 400 | Bad request (invalid file type, invalid params) |
| 404 | Resource not found |
| 500 | Server error (configuration issue) |
| 1008 | WebSocket policy violation (invalid auth) |

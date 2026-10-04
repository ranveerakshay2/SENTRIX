# SENTRIX — User Flow & Interaction Design

> Complete end-to-end user journey documentation

---

## User Flow Diagram

![SENTRIX User Flow](./images/user_flow.jpg)

---

## 1. Authentication Flow

### Entry Point
All routes redirect unauthenticated users to `/login`.

```
Browser visits any URL
        │
        ▼
    session_token cookie present?
       /          \
     NO            YES (valid HMAC token)
      │                    │
      ▼                    ▼
  /login page         Resource served
  (GET /login)
        │
  User enters password
        │
        ▼
  POST /login
        │
  Password == SENTRIX_PASSWORD?
       /          \
     NO            YES
      │                    │
      ▼                    ▼
  Login page         Generate HMAC-SHA256
  "Invalid           session token
  password"               │
                     Set httponly cookie
                     (max_age=12h)
                          │
                          ▼
                     Redirect → /dashboard
```

### Session Security
- Session tokens are **HMAC-SHA256 signed**, not raw passwords
- Tokens stored as `httponly` cookies (12-hour lifetime)
- All sensitive endpoints verify the token before serving
- WebSocket (`/ws/threat`) validates the cookie before accepting the connection

### Logout
```
GET /logout → delete session_token cookie → redirect /login
```

---

## 2. Dashboard Page (`/dashboard`)

The main command center. Updated in real time via WebSocket.

### Components

| Component | Data Source | Update Frequency |
|---|---|---|
| TCI Gauge | WebSocket `/ws/threat` | 0.5s |
| Threat Level Badge (L1-L5) | WebSocket | 0.5s |
| Status Label (NORMAL/CRITICAL) | WebSocket | 0.5s |
| Score Bars (vision, audio, motion, etc.) | WebSocket | 0.5s |
| Top 3 Factors panel | WebSocket | 0.5s |
| Uncertainty / Confidence Band | WebSocket | 0.5s |
| System Health indicators | WebSocket | 0.5s |
| Cloud online badge | WebSocket | 0.5s |
| Latency (avg, P95) / FPS | WebSocket | 0.5s |

### WebSocket Payload (`/ws/threat`)
```json
{
  "tci": 0.42,
  "level": 2,
  "status": "SUSPICIOUS",
  "reason": "Unusual activity detected",
  "incident_type": "intrusion",
  "scores": {
    "vision": 0.6, "audio": 0.1, "motion": 0.5,
    "behaviour": 0.3, "identity": 0.4, "weapon": 0.0, "fire": 0.0
  },
  "top_factors": [
    {"name": "vision", "score": 0.6, "weight": 0.2, "contribution": 0.12},
    {"name": "motion", "score": 0.5, "weight": 0.15, "contribution": 0.075},
    {"name": "identity", "score": 0.4, "weight": 0.15, "contribution": 0.06}
  ],
  "uncertainty": 0.38,
  "confidence_band": [0.34, 0.50],
  "cloud_online": true,
  "latency_avg": 0.031,
  "latency_p95": 0.052,
  "fps": 28.7
}
```

---

## 3. Live Video Page (`/live`)

Shows the real-time MJPEG stream from all cameras (tiled 2×2).

### HUD Overlay Elements
```
┌─────────────────────────────────────────────────────────────┐
│ SENTRIX  TCI: 0.42        │  WPN:0.00  FIRE:0.00           │
│ L2 SUSPICIOUS  [normal]   │  UNAUTH    P95: 0.052s | 28.7 │
│                                                             │
│  [Bounding boxes around detected persons]                   │
│  GID-1 (global identity label per tracked person)          │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Events Log (`/events`)

Displays the last 100 security events from the database.

### Columns Shown
- Timestamp, TCI score, Level, Status, Incident Type, Reason, Camera ID

### Database Source
`SELECT * FROM event_log ORDER BY created_at DESC LIMIT 100`

---

## 5. Alerts Gallery (`/alerts`)

Shows saved alert snapshots (JPEG images) from `static/alerts/`.

- Snapshots are taken at **Level 2+** threat detections
- Named `alert_YYYYMMDD_HHMMSS.jpg`
- Auto-pruned after `RETENTION_DAYS` (default: 30 days) for L1–L3; L4–L5 preserved

---

## 6. Evidence Vault (`/evidence`)

Lists AES-256-GCM encrypted evidence bundles from `static/alerts/evidence/`.

### Evidence Bundle (per alert)
- `.enc` — binary: `[12-byte nonce][AES-GCM ciphertext]`
- `.json` — metadata sidecar:
  ```json
  {
    "timestamp": "2026-10-04T16:45:22",
    "tci": 0.72,
    "level": 4,
    "status": "HIGH",
    "sha256": "abc123...",
    "key_version": "v2-hkdf",
    "scores": {...},
    "detections": [...]
  }
  ```

Evidence is **never auto-deleted** regardless of retention settings.

---

## 7. Dispatch Center (`/dispatch`)

Shows emergency dispatch packages ready to be sent to Police or Fire.

### Dispatch Package Contents
- Incident type, TCI level, user contact details (name, address, phone)
- Camera location, snapshot URL, evidence hash
- Recommended authority (POLICE / FIRE)
- Status: PENDING → SENT / FAILED

### Send Action
```
POST /api/dispatch/{dispatch_id}/send/{authority}
→ DispatchService.dispatch(dispatch_id, authority)
→ Updates status in DB
→ Sends SMS to authority (via Twilio)
```

---

## 8. Face Enrollment (`/authorized`)

Register authorized residents so the system recognizes them and suppresses false alerts.

### Enrollment Flow

```
User on /authorized page
        │
  Clicks "Upload Face Photo"
        │
  Select JPEG/PNG image file
        │
        ▼
  POST /authorized/upload
        │
  validate_image_upload()
  → MIME type check (image/jpeg or image/png)
  → File extension check
  → Max size check (10 MB)
        │
  sanitize_filename() → prevent path traversal
        │
  Save to static/authorized_faces/<filename>
        │
  FaceEngine.reload_encodings() (hot reload — no restart needed)
        │
        ▼
  Face is now enrolled — system recognizes user as AUTHORIZED
  → TCI forced to L1 (0.15) while authorized user is in frame
  → No snapshots, SMS, evidence, or DB events generated
     (Exception: weapon_score >= 0.50 overrides authorization)
```

### Delete Face
```
DELETE /api/authorized/{filename}
→ Remove file from authorized_faces/
→ FaceEngine.reload_encodings()
```

---

## 9. Alert Escalation User Experience

When a threat is detected, the user experiences these automated actions:

| Level | Automated Actions | User Sees |
|---|---|---|
| L1 NORMAL | Log only | Dashboard green gauge |
| L2 SUSPICIOUS | Snapshot saved, SMS sent | Dashboard yellow, phone notification |
| L3 ELEVATED | Snapshot, SMS, **siren activated**, encrypted evidence | Siren sound, phone notification |
| L4 HIGH | All L3 + **dispatch form** pre-populated | Dispatch Center shows PENDING package |
| L5 CRITICAL | All L4 + **automated voice call** | Phone rings with alert message |

### Voice SOS Override
Users can also say **"emergency"** aloud — VOSK offline speech recognition detects the keyword and immediately escalates to L5.

Saying **"siren"** directly activates the siren hardware.

---

## 10. Page Navigation Map

```
/login
    └──► [POST /login] ──► /dashboard
                                ├──► /live          (MJPEG camera stream)
                                ├──► /events        (event history log)
                                ├──► /alerts        (snapshot gallery)
                                ├──► /evidence      (encrypted bundles)
                                ├──► /dispatch      (emergency packages)
                                ├──► /authorized    (face enrollment)
                                └──► /logout ──► /login
```

All pages require a valid session cookie. Unauthenticated requests are redirected to `/login`.

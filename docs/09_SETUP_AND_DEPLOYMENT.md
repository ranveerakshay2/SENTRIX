# SENTRIX — Setup & Deployment Guide

> Step-by-step installation and configuration instructions

---

## Prerequisites

| Requirement | Version |
|---|---|
| Python | 3.11+ |
| pip | 23+ |
| OS | macOS 13+, Ubuntu 22.04+, Windows 10+ |
| RAM | 8GB minimum (16GB recommended) |
| Storage | 10GB free (for evidence vault) |

---

## 1. Clone & Setup Virtual Environment

```bash
git clone https://github.com/kg3478/SENTRIX.git
cd SENTRIX

# Create virtual environment
python -m venv .venv
source .venv/bin/activate       # macOS/Linux
# .venv\Scripts\activate        # Windows

# Install dependencies
pip install -r requirements.txt
```

---

## 2. Download Required Models

### VOSK Offline Speech Model
```bash
# Download the small English model (~50MB)
wget https://alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip
unzip vosk-model-small-en-us-0.15.zip
mv vosk-model-small-en-us-0.15 models/vosk-model
```

### YOLOv8 Model
The `yolov8n.pt` file is included in the repo. Alternatively download:
```bash
pip install ultralytics
python -c "from ultralytics import YOLO; YOLO('yolov8n.pt')"
```

### XGBoost TCI Model
The `models/tci_xgboost.json` file is included in the repo.

---

## 3. Configure Environment Variables

Copy the example env file and fill in your values:
```bash
cp .env.example .env
```

### Required Variables

| Variable | Description | Example |
|---|---|---|
| `SENTRIX_PASSWORD` | Dashboard login password | `mysecurepassword123` |
| `EVIDENCE_AES_KEY` | 64-char hex key for AES-256-GCM evidence encryption | `a1b2c3...` (64 chars) |

### Optional — Twilio Alerts

| Variable | Description |
|---|---|
| `TWILIO_ACCOUNT_SID` | Twilio account SID |
| `TWILIO_AUTH_TOKEN` | Twilio auth token |
| `TWILIO_PHONE_NUMBER` | Your Twilio phone number (from) |
| `ALERT_PHONE_NUMBER` | Phone number to receive alerts (to) |
| `PUBLIC_SERVER_URL` | Public URL for snapshot links in SMS (e.g., `https://your-domain.com`) |

### Optional — Cloud Threat Engine

| Variable | Description |
|---|---|
| `ROBOFLOW_API_KEY` | Roboflow API key for weapon/fire detection |
| `ROBOFLOW_WORKSPACE` | Roboflow workspace ID |
| `ROBOFLOW_PROJECT` | Roboflow project ID |
| `ROBOFLOW_VERSION` | Roboflow model version |

### Optional — Dispatch & User Info

| Variable | Description |
|---|---|
| `USER_NAME` | Resident name (appears in dispatch packages) |
| `USER_ADDRESS` | Resident address |
| `USER_PHONE` | Resident phone |
| `CAMERA_LOCATION` | Camera installation location description |

### Optional — Camera

| Variable | Description | Default |
|---|---|---|
| `CAMERA_RTSP_URL` | RTSP URL for secondary IP camera | None |
| `RETENTION_DAYS` | Days to keep events/snapshots (L1–L3) | `30` |

### Generate a Secure `EVIDENCE_AES_KEY`
```bash
python -c "import os; print(os.urandom(32).hex())"
```

---

## 4. Enroll Authorized Faces (Optional)

Place face images in `static/authorized_faces/` before starting:
```bash
mkdir -p static/authorized_faces
cp /path/to/your_photo.jpg static/authorized_faces/resident_name.jpg
```

Or enroll via the web interface after startup at `/authorized`.

---

## 5. Run the Application

```bash
# Activate virtual environment first
source .venv/bin/activate

# Start SENTRIX
python app.py
```

The dashboard will be available at: **http://127.0.0.1:8000/dashboard**

---

## 6. Verify Installation

Run the smoke test before first use:
```bash
python smoke_test.py
```

Expected output:
```
[PASS] Database initializes correctly
[PASS] SystemEngine initializes
[PASS] Vision engine available
[PASS] Face engine available
...
All smoke tests passed!
```

---

## 7. Running in Production

### Systemd Service (Linux)

Create `/etc/systemd/system/sentrix.service`:
```ini
[Unit]
Description=SENTRIX Security System
After=network.target

[Service]
Type=simple
User=sentrix
WorkingDirectory=/opt/sentrix
ExecStart=/opt/sentrix/.venv/bin/python app.py
EnvironmentFile=/opt/sentrix/.env
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable sentrix
sudo systemctl start sentrix
sudo systemctl status sentrix
```

### Behind Nginx (HTTPS recommended)

```nginx
server {
    listen 443 ssl;
    server_name your-domain.com;

    ssl_certificate     /etc/ssl/sentrix.crt;
    ssl_certificate_key /etc/ssl/sentrix.key;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /video {
        # MJPEG stream — increase proxy buffer sizes
        proxy_pass http://127.0.0.1:8000;
        proxy_buffering off;
    }
}
```

> **Important:** When behind HTTPS, set `secure=True` in the `set_cookie` call in `web/routes.py`.

---

## 8. Directory Structure After First Run

```
sentrix/
├── sentrix.db              ← Auto-created SQLite database
├── static/
│   ├── alerts/
│   │   ├── alert_*.jpg     ← Auto-saved alert snapshots (L2+)
│   │   └── evidence/
│   │       ├── ev_*.enc    ← AES-256-GCM encrypted evidence (L3+)
│   │       └── ev_*.json   ← Metadata + SHA-256 hash
│   └── authorized_faces/
│       └── *.jpg           ← Enrolled face images
└── logs/                   ← Uvicorn access logs (if configured)
```

---

## 9. Troubleshooting

| Problem | Solution |
|---|---|
| "No camera signal" | Check `cv2.VideoCapture(0)` index; try index 1 or 2 |
| RTSP camera not connecting | Verify IP, port, credentials in `CAMERA_RTSP_URL` |
| Face not recognized | Ensure face image is clear, frontal, good lighting; re-upload via `/authorized` |
| SMS not sending | Check Twilio credentials in `.env`; verify `ALERT_PHONE_NUMBER` format (`+1...`) |
| VOSK not loading | Verify `models/vosk-model/` exists and is properly extracted |
| XGBoost model missing | Check `models/tci_xgboost.json` exists; system falls back to naive weights |
| High CPU usage | Increase `inference_skip` in `core/system_engine.py` (default: 6) |
| Evidence key error | Set `EVIDENCE_AES_KEY` to a valid 64-char hex string |

---

## 10. Dependencies (`requirements.txt`)

```
fastapi
uvicorn[standard]
python-dotenv
python-multipart
jinja2
sqlalchemy
opencv-python
numpy
face-recognition
ultralytics
xgboost
cryptography
twilio
vosk
sounddevice
scipy
```

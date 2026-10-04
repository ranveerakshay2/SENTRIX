# SENTRIX — Security Model

> Zero-trust session authentication, AES-256-GCM evidence encryption, and upload sanitization

---

## 1. Session Authentication (Zero-Trust HMAC)

### Design Principle
SENTRIX uses **HMAC-SHA256 signed session tokens** — the raw password is never stored or transmitted after initial login. This is a Zero-Trust approach: even if the cookie is intercepted, it cannot be forged without knowing the secret key.

### Token Generation
```python
# core/security.py
import hmac
import hashlib
import time

def generate_token(password: str) -> str:
    """Create HMAC-SHA256 signed token with timestamp."""
    timestamp = str(int(time.time()))
    signature = hmac.new(
        password.encode(), 
        timestamp.encode(), 
        hashlib.sha256
    ).hexdigest()
    return f"{timestamp}.{signature}"
```

### Token Verification
```python
def verify_token(token: str, password: str) -> bool:
    """Verify HMAC signature and check token is not expired (12h)."""
    try:
        timestamp, signature = token.split(".")
        # Check expiry
        if time.time() - int(timestamp) > 43200:  # 12 hours
            return False
        # Constant-time comparison (prevents timing attacks)
        expected = hmac.new(password.encode(), timestamp.encode(), hashlib.sha256).hexdigest()
        return hmac.compare_digest(signature, expected)
    except Exception:
        return False
```

### Cookie Security
| Attribute | Value | Rationale |
|---|---|---|
| `httponly` | `True` | Prevents JavaScript access (XSS protection) |
| `samesite` | `lax` | CSRF protection |
| `secure` | `False` (dev) | Set `True` behind HTTPS in production |
| `max_age` | `43200` (12h) | Auto-expires after 12 hours |

---

## 2. AES-256-GCM Evidence Encryption

### Purpose
All Level 3–5 alert frames are encrypted and stored as tamper-evident evidence bundles.

### Key Derivation (HKDF-SHA256)
```python
# HKDF derives a stable 32-byte AES key from EVIDENCE_AES_KEY env var
from cryptography.hazmat.primitives.kdf.hkdf import HKDF
from cryptography.hazmat.primitives import hashes

hkdf = HKDF(
    algorithm=hashes.SHA256(),
    length=32,                    # 256-bit AES key
    salt=None,
    info=b"sentrix-evidence-v2",  # Context binding
)
aes_key = hkdf.derive(raw_bytes_from_env)
```

If `EVIDENCE_AES_KEY` is not set, a **random session key** is generated at startup (evidence is unreadable across restarts but the system functions for demos).

### Encryption Process
```python
# AES-256-GCM encryption
aesgcm = AESGCM(aes_key)
nonce = os.urandom(12)           # 96-bit random nonce
jpeg_bytes = cv2.imencode('.jpg', frame)[1].tobytes()
ciphertext = aesgcm.encrypt(nonce, jpeg_bytes, None)

# Storage format: nonce (12 bytes) || ciphertext
with open(enc_path, 'wb') as f:
    f.write(nonce + ciphertext)
```

### Tamper Detection (SHA-256)
```python
# SHA-256 of (nonce + ciphertext) stored in sidecar JSON
raw_data = nonce + ciphertext
sha256_hash = hashlib.sha256(raw_data).hexdigest()
```

`verify_evidence(enc_path, meta_path)` recomputes the hash and compares against the stored value. Any modification to the `.enc` file will be detected.

### Evidence Bundle Files
```
static/alerts/evidence/
├── ev_20261004_163200.enc    # Binary: [12-byte nonce][ciphertext]
└── ev_20261004_163200.json   # Metadata sidecar:
                              # {
                              #   "timestamp": "...",
                              #   "tci": 0.72,
                              #   "level": 4,
                              #   "status": "HIGH",
                              #   "sha256": "abc123...",
                              #   "key_version": "v2-hkdf",
                              #   "scores": {...},
                              #   "detections": [...]
                              # }
```

---

## 3. Upload Sanitization

### File Type Validation
```python
ALLOWED_MIME = {"image/jpeg", "image/png"}
ALLOWED_EXT  = {".jpg", ".jpeg", ".png"}

def validate_image_upload(filename: str, content_type: str) -> bool:
    ext = os.path.splitext(filename)[1].lower()
    return content_type in ALLOWED_MIME and ext in ALLOWED_EXT
```

### Path Traversal Prevention
```python
def sanitize_filename(filename: str) -> str:
    """Strip path components, dots, and dangerous characters."""
    filename = os.path.basename(filename)           # Remove directory components
    filename = filename.replace("..", "").strip(".")  # Strip double dots
    filename = re.sub(r'[^\w\-_\.]', '_', filename) # Only allow safe chars
    return filename[:200]                           # Truncate to 200 chars
```

### File Size Guard
- Maximum upload size: **10 MB**
- Checked after reading file content:
```python
if len(content) > 10 * 1024 * 1024:
    raise HTTPException(status_code=400, detail="File too large. Maximum 10MB.")
```

---

## 4. Endpoint Authorization Matrix

| Endpoint | Auth Required | Method |
|---|---|---|
| `GET /login` | ❌ No | — |
| `POST /login` | ❌ No | Password check |
| `GET /logout` | ❌ No | Clears cookie |
| `GET /dashboard` | ✅ Yes | HMAC cookie |
| `GET /live` | ✅ Yes | HMAC cookie |
| `GET /events` | ✅ Yes | HMAC cookie |
| `GET /alerts` | ✅ Yes | HMAC cookie |
| `GET /evidence` | ✅ Yes | HMAC cookie |
| `GET /dispatch` | ✅ Yes | HMAC cookie |
| `GET /authorized` | ✅ Yes | HMAC cookie |
| `POST /authorized/upload` | ✅ Yes | HMAC cookie |
| `DELETE /api/authorized/{f}` | ✅ Yes | HMAC cookie |
| `GET /api/metrics` | ✅ Yes | HMAC cookie |
| `GET /api/health` | ✅ Yes | HMAC cookie |
| `GET /api/dispatch/latest` | ✅ Yes | HMAC cookie |
| `POST /api/dispatch/*/send/*` | ✅ Yes | HMAC cookie |
| `GET /video` | ✅ Yes | HMAC cookie |
| `WS /ws/threat` | ✅ Yes | HMAC cookie (before accept) |

---

## 5. Authorization Override Logic (Face Recognition)

The face-based authorization system directly influences the threat level:

```
Authorized user detected + weapon_score < 0.50
    → TCI forced to 0.15 (L1 NORMAL)
    → NO snapshot, NO SMS, NO evidence, NO DB event
    
Authorized user detected + weapon_score >= 0.50
    → Authorization OVERRIDDEN
    → Full escalation proceeds (even for known residents)
```

This "weapon exception" ensures that even an authorized user carrying a firearm triggers the full alert chain.

---

## 6. Security Recommendations for Production

| Item | Recommendation |
|---|---|
| HTTPS | Run behind Nginx/Caddy with TLS; set `secure=True` on cookie |
| `SENTRIX_PASSWORD` | Use a strong, randomly generated password (≥16 chars) |
| `EVIDENCE_AES_KEY` | Set to a 64-char hex string; store in secrets manager |
| `TWILIO_*` credentials | Store in `.env` or environment secrets, never in code |
| Database file | Restrict filesystem permissions on `sentrix.db` |
| Evidence files | Restrict access to `static/alerts/evidence/` |
| Network | Place on isolated VLAN; block public internet access |

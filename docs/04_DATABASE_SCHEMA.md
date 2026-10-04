# SENTRIX — Database Schema & Data Model

> SQLite via SQLAlchemy ORM | File: `sentrix.db`

---

## Tables

### 1. `event_log` — Security Event History

Stores a record for every Level 2+ threat event detected.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INTEGER | PK, autoincrement | Unique event ID |
| `created_at` | DATETIME | indexed, default=now | Event timestamp (UTC) |
| `tci` | FLOAT | — | Threat Confidence Index (0.0–1.0) |
| `level` | INTEGER | indexed | Threat level (1–5) |
| `status` | VARCHAR | — | NORMAL / SUSPICIOUS / ELEVATED / HIGH / CRITICAL |
| `incident_type` | VARCHAR | — | normal / intrusion / weapon / fire / assault |
| `reason` | TEXT | — | Human-readable explanation from FusionEngine |
| `is_authorized` | BOOLEAN | — | Whether an authorized user was present |
| `snapshot_path` | VARCHAR | nullable | Path to alert JPEG snapshot |
| `evidence_file` | VARCHAR | nullable | Path to `.enc` evidence bundle |
| `evidence_hash` | VARCHAR | nullable | SHA-256 hash for tamper detection |
| `engine_scores_json` | TEXT | — | JSON blob of all engine scores |
| `camera_id` | VARCHAR | — | Camera identifier (e.g., `CAM_COMBINED`) |

**Indexes:** `created_at`, `level`

---

### 2. `dispatch_package` — Emergency Dispatch Records

Stores pre-populated emergency dispatch packages generated at Level 4–5.

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | VARCHAR | PK | UUID string (e.g., `dispatch-<uuid4>`) |
| `created_at` | DATETIME | — | Package creation timestamp |
| `incident_type` | VARCHAR | — | weapon / fire / intrusion |
| `level` | INTEGER | — | Threat level at dispatch time |
| `tci` | FLOAT | — | TCI at dispatch time |
| `user_name` | VARCHAR | — | From `USER_NAME` env var |
| `user_address` | VARCHAR | — | From `USER_ADDRESS` env var |
| `user_phone` | VARCHAR | — | From `USER_PHONE` env var |
| `camera_location` | VARCHAR | — | From `CAMERA_LOCATION` env var |
| `snapshot_url` | VARCHAR | nullable | Public URL to alert snapshot |
| `evidence_hash` | VARCHAR | nullable | SHA-256 hash of evidence |
| `recommended_authority` | VARCHAR | — | POLICE / FIRE |
| `status` | VARCHAR | — | PENDING / SENT / FAILED |
| `payload_json` | TEXT | — | Full package JSON for transmission |

---

## Entity Relationship

```
┌─────────────────────┐         ┌──────────────────────────┐
│      event_log      │         │    dispatch_package       │
│─────────────────────│         │──────────────────────────│
│ id (PK)             │         │ id (PK, UUID)             │
│ created_at (indexed)│         │ created_at                │
│ tci                 │         │ incident_type             │
│ level (indexed)     │         │ level                     │
│ status              │         │ tci                       │
│ incident_type       │         │ user_name                 │
│ reason              │         │ user_address              │
│ is_authorized       │         │ user_phone                │
│ snapshot_path       │         │ camera_location           │
│ evidence_file       │         │ snapshot_url              │
│ evidence_hash       │         │ evidence_hash             │
│ engine_scores_json  │         │ recommended_authority     │
│ camera_id           │         │ status                    │
└─────────────────────┘         │ payload_json              │
                                 └──────────────────────────┘
```

*(No foreign key relationship — events and dispatch packages are independently created)*

---

## CRUD Operations

### `database.py` — Helper Functions

| Function | Description |
|---|---|
| `init_db()` | Create all tables (`Base.metadata.create_all`) |
| `log_event(result, scores, snapshot_path, evidence_meta)` | Insert EventLog row |
| `save_dispatch_package(pkg)` | Insert DispatchPackageModel row |
| `get_dispatch_package(package_id)` | Retrieve single dispatch package |
| `update_dispatch_status(package_id, new_status)` | Update status field |
| `get_latest_pending_dispatch()` | Most recent PENDING package as dict |
| `get_recent_events(limit=50)` | Recent events as list of dicts |
| `get_all_dispatch_packages()` | All packages as list of dicts |
| `prune_old_events(days)` | Delete L1–L3 events older than N days |
| `prune_old_snapshots(days)` | Delete JPEG snapshots older than N days |

### Session Management
```python
@contextmanager
def get_session():
    session = SessionLocal()
    try:
        yield session
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()
```

---

## Retention Policy

| Data Type | Retention Rule |
|---|---|
| EventLog (L1–L3) | Pruned after `RETENTION_DAYS` (default: 30 days) |
| EventLog (L4–L5) | **Preserved indefinitely** — critical incidents |
| JPEG Snapshots | Pruned after `RETENTION_DAYS` |
| Encrypted Evidence (`.enc` + `.json`) | **Never auto-deleted** |
| Dispatch Packages | **Never auto-deleted** |

Retention pruning runs once at boot via:
```python
database.prune_old_events()
database.prune_old_snapshots()
```

Override with environment variable: `RETENTION_DAYS=30`

---

## SQLite Configuration

```python
DATABASE_URL = "sqlite:///./sentrix.db"
engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},  # Required for multi-thread access
    echo=False
)
```

`check_same_thread=False` is required because SENTRIX accesses the database from multiple threads (main FastAPI thread + task worker thread). Thread safety is ensured by SQLAlchemy's session scoping — each request/task gets its own session via `get_session()`.

---

## File Storage (alongside DB)

```
sentrix.db                          # SQLite database file
static/
├── alerts/
│   ├── alert_20261004_163200.jpg   # Level 2+ snapshots
│   └── evidence/
│       ├── ev_20261004_163200.enc  # AES-256-GCM encrypted frame
│       └── ev_20261004_163200.json # Metadata + SHA-256 hash
└── authorized_faces/
    └── resident_kartik.jpg         # Enrolled face images
```

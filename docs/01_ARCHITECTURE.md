# SENTRIX — System Architecture

> Version 2.0.0 | Edge-First Multimodal Security Platform

---

## Overview

SENTRIX is an **edge-first multimodal physical security and threat orchestration platform** that fuses:
- Multi-camera video (YOLOv8 object detection + motion scoring)
- Acoustic telemetry (16 kHz audio anomaly detection)
- Dual-mode face recognition (128-d deep embeddings + 512-bin HSV color descriptors)
- Trajectory behaviour analysis (velocity + aspect-ratio + loitering model)
- Cloud threat intelligence (Roboflow weapon/fire detection)

All inputs are fused into a unified **5-level Threat Confidence Index (TCI ∈ [0.0, 1.0])** using an XGBoost late-fusion model with Exponential Moving Average (EMA) temporal smoothing.

---

## System Architecture Diagram

![SENTRIX Architecture](./images/architecture.jpg)

---

## Module Map

```
sentrix/
├── app.py                    # FastAPI entry point, lifespan, bg thread
├── core/
│   ├── system_engine.py      # Master orchestrator (per-frame pipeline)
│   ├── engine_instance.py    # Singleton accessors
│   ├── escalation.py         # TCI level → action policy (declarative)
│   ├── alert_service.py      # Twilio SMS + voice call alerts
│   ├── dispatch_service.py   # Emergency dispatch package builder
│   ├── encrypted_evidence.py # AES-256-GCM evidence vault
│   ├── security.py           # HMAC session tokens, upload sanitization
│   ├── state.py              # Thread-safe shared state (WebSocket payload)
│   └── health_monitor.py     # Subsystem availability tracker
├── ai/
│   ├── vision_engine.py      # YOLOv8 detection + frame-diff motion
│   ├── behaviour_engine.py   # Centroid trajectory classifier
│   ├── audio_engine.py       # 16 kHz background audio analysis
│   ├── face_engine.py        # Dual-mode face authorization
│   ├── reid_engine.py        # DeepSORT appearance gallery
│   ├── tracking_engine.py    # Multi-object track management
│   ├── cloud_engines.py      # Roboflow weapon/fire/theft API
│   ├── local_fallback_engine.py # OpenCV heuristic fallback
│   ├── fusion_engine.py      # XGBoost + EMA TCI fusion
│   └── voice_sos_engine.py   # VOSK offline speech recognition
├── hardware/
│   ├── camera.py             # USB + RTSP camera abstraction
│   ├── camera_manager.py     # Multi-camera lifecycle management
│   └── siren.py              # GPIO/relay siren activation
├── web/
│   ├── routes.py             # FastAPI router (pages + API + WebSocket)
│   └── streaming.py          # MJPEG video stream endpoint
├── db/
│   ├── database.py           # SQLAlchemy sync SQLite CRUD
│   └── models.py             # ORM models: EventLog, DispatchPackageModel
├── models/
│   ├── tci_xgboost.json      # Trained XGBoost late-fusion model
│   └── vosk-model/           # VOSK offline speech model
├── templates/                # Jinja2 HTML templates
│   ├── base.html, dashboard.html, live.html, events.html
│   ├── alerts.html, evidence.html, dispatch.html, authorized.html, login.html
└── static/
    ├── alerts/               # JPEG snapshots + AES evidence bundles
    └── authorized_faces/     # Enrolled face images
```

---

## Concurrency Model

SENTRIX uses three concurrent threads:

```
┌─────────────────────────────────────────────────────────────────┐
│                    FastAPI Main Thread                           │
│         (Uvicorn event loop — HTTP + WebSocket serving)         │
└──────────────────────────┬──────────────────────────────────────┘
                           │ lifespan startup
          ┌────────────────▼──────────────────────┐
          │      Background Processing Thread      │  ~30 fps
          │       SystemEngine.process()           │  (daemon=True)
          │  Hot path: capture→AI→fusion→state     │
          └─────────────────┬─────────────────────┘
                            │ _enqueue() (non-blocking, <0.05ms)
          ┌─────────────────▼─────────────────────┐
          │        Async Task Worker Thread        │  (daemon=True)
          │   Bounded FIFO queue (maxsize=50)      │
          │   Disk/network I/O off the hot path:   │
          │   snapshot / evidence / SMS / DB log   │
          └────────────────────────────────────────┘
```

### Key Design Decisions

| Decision | Rationale |
|---|---|
| Synchronous SQLite | Avoids async/sync bridge complexity; DB ops are fast enough for the task queue |
| Bounded task queue (50) | Prevents memory buildup during alert storms |
| Inference skip every 6th frame | Runs full ML at ~5 FPS effective, returns cached frame at 30 FPS |
| Daemon threads | Auto-killed on Python exit; lifespan does explicit join/shutdown |
| EMA temporal smoothing (α=0.3) | Prevents TCI flickering between frames |
| TemporalSmoother (mode, window=5) | Statistical mode of last 5 levels suppresses transient spikes |

---

## Data Flow

```
Camera Frames
    │
    ▼
CameraManager.get_all_frames()
    │  tile 2×2 grid
    ▼
combined_frame (numpy ndarray)
    │
    ├──► VisionEngine.detect()       → vision_score, detections[]
    │    VisionEngine.motion_score() → motion_score
    │
    ├──► BehaviourEngine.classify()  → behaviour_score, behaviour_label
    │
    ├──► AudioEngine.detect_safe()   → audio_score, audio_label (cached)
    │
    ├──► FaceEngine.is_authorized()  → authorized (bool), identity_score
    │
    ├──► CloudThreatEngine.process_safe() → weapon, fire, theft, harmful scores
    │
    ├──► TrackingEngine.update()     → tracks[]
    │    ReIDEngine.extract/match()  → global_id per track
    │
    ▼
scores = {vision, audio, motion, behaviour, identity, weapon, fire, theft, harmful, ...}
    │
    ▼
FusionEngine.compute(scores)
    │  hard overrides → XGBoost → contextual boosters → EMA → level mapping
    ▼
TCIResult(tci, level, status, reason, incident_type, top_factors, uncertainty)
    │
    ├──► VoiceSosEngine override (EMERGENCY → L5, SIREN → activate)
    │
    ├──► EscalationEngine.evaluate(level)
    │       → EscalationAction(log, snapshot, sms, siren, evidence, form, call)
    │
    ├──► [sync]  Siren.activate()
    ├──► [queue] AlertService.save_snapshot()
    ├──► [queue] EncryptedEvidence.save_encrypted_frame()
    ├──► [queue] AlertService.send_sms_safe()
    ├──► [queue] DispatchService.create_package()
    ├──► [queue] AlertService.make_call_safe()
    └──► [queue] Database.log_event()
    │
    ▼
State.update() → WebSocket broadcast every 0.5s → Dashboard
    │
    ▼
HUD overlay drawn on frame → MJPEG stream → /video endpoint
```

---

## Threat Confidence Index (TCI)

The TCI is a single float in **[0.0, 1.0]** representing the fused threat probability across all modalities.

### Hard Override Rules (bypass fusion)

| Condition | TCI | Level | Status |
|---|---|---|---|
| `fire_score >= 0.70` | 0.95 | 5 | CRITICAL |
| `weapon_score >= 0.70` | 0.90 | 5 | CRITICAL |
| `weapon_score >= 0.50` or `intrusion >= 0.75` | 0.78 | 4 | HIGH |
| `authorized == True` and `weapon_score < 0.50` | 0.15 | 1 | NORMAL |

### Fusion Weights (fallback when XGBoost unavailable)

| Signal | Weight |
|---|---|
| Vision (YOLO) | 20% |
| Audio | 15% |
| Motion | 15% |
| Behaviour | 15% |
| Identity | 15% |
| Weapon | 15% |
| Fire | 5% |

### Contextual Boosters

| Condition | TCI Boost |
|---|---|
| Unauthorized person detected | +0.18 |
| Behaviour: running / crawling / loitering | +0.12 |

### Level Thresholds

| TCI Range | Level | Status |
|---|---|---|
| 0.00 – 0.25 | 1 | NORMAL |
| 0.26 – 0.50 | 2 | SUSPICIOUS |
| 0.51 – 0.70 | 3 | ELEVATED |
| 0.71 – 0.85 | 4 | HIGH |
| 0.86 – 1.00 | 5 | CRITICAL |

---

## Subsystem Health Monitoring

`HealthMonitor` tracks the availability of each subsystem:

| Subsystem | Monitored Attribute |
|---|---|
| Camera | Any camera `available == True` |
| Microphone | `AudioEngine.available` |
| YOLO Model | `VisionEngine._available` |
| Face Engine | `FaceEngine._available` |
| Cloud API | `CloudThreatEngine.cloud_online` |

Available via `GET /api/health`.

---

## Startup & Shutdown Sequence

### Startup
1. `load_dotenv()` — load `.env`
2. `database.init_db()` — create SQLite tables
3. `engine_instance.initialize_all()` — create `SystemEngine` singleton (init all AI engines)
4. `database.prune_old_events()` / `prune_old_snapshots()` — retention cleanup
5. Start `sentrix-processor` daemon thread (~30 fps)
6. Serve FastAPI app on `0.0.0.0:8000`

### Shutdown
1. `_stop_event.set()` — signal processing thread to exit
2. `bg_thread.join(timeout=3.0)` — wait up to 3s for clean exit
3. `SystemEngine.shutdown()`:
   - Stop task worker (drain queue, 3s timeout)
   - `AudioEngine.stop()` — kill mic background thread
   - `VoiceSosEngine.stop()` — kill speech recognition thread
   - `CameraManager.release_all()` — release OpenCV capture handles

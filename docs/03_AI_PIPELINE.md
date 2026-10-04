# SENTRIX — AI Processing Pipeline

> 13-Step Per-Frame Pipeline running at ~30 FPS

---

## Pipeline Diagram

![AI Pipeline](./images/ai_pipeline.jpg)

---

## Overview

The pipeline runs inside `SystemEngine.process()`, called in a daemon background thread by `app.py` at ~30 FPS. To preserve frame rate, ML inference is only executed every **6th frame** (`inference_skip = 6`). All other frames return the cached annotated frame immediately.

---

## Step-by-Step Breakdown

### Step 1: Camera Capture & Frame Tiling

**Module:** `hardware/camera.py`, `hardware/camera_manager.py`

- `CameraManager.get_all_frames()` — retrieves the latest frame from each registered camera
- Frames are tiled into a 2×2 grid: `_tile_frames(frames) → combined_frame`
  - 1 camera → single frame
  - 2 cameras → horizontal concat
  - 3–4 cameras → 2×2 grid (blank pad if needed)
- Supports: USB UVC cameras (OpenCV `VideoCapture`) + RTSP IP cameras (H.264)

---

### Step 2: Vision Detection + Motion Scoring

**Module:** `ai/vision_engine.py`

**Object Detection:**
- `VisionEngine.detect(frame)` → `(vision_score, detections[])`
- Model: YOLOv8-nano (`yolov8n.pt`) via `ultralytics`
- Filters by person class; returns bounding boxes + confidence scores
- `vision_score` = max confidence across all person detections (0.0–1.0)

**Motion Scoring:**
- `VisionEngine.motion_score(frame)` → `motion_score`
- Vectorized frame-differencing: absolute pixel difference between current and previous frame
- Normalized to [0.0, 1.0] based on pixel shift energy
- Fast: pure NumPy operations, no ML inference

---

### Step 3: Behaviour Classification

**Module:** `ai/behaviour_engine.py`

- `BehaviourEngine.classify(tracks, detections)` → `(behaviour_score, behaviour_label)`
- Input: previous frame's tracks + current detections
- Derives centroid velocity, bounding box aspect ratio, dwell time
- Classifies into: **normal**, **running**, **loitering**, **crawling**
- `behaviour_score`: float in [0.0, 1.0] (higher = more threatening behaviour)

---

### Step 4: Audio Anomaly Detection

**Module:** `ai/audio_engine.py`

- `AudioEngine.detect_safe()` → `(audio_score, audio_label)` (cached result from background thread)
- Background mic thread continuously captures 16 kHz 16-bit PCM mono audio
- Features extracted per chunk: **RMS** (energy), **ZCR** (zero-crossing rate), **FFT** (spectral content)
- Non-blocking: always returns the latest cached result without waiting for I/O
- Labels: `silence`, `normal`, `noise`, `anomaly`

---

### Step 5: Face Authorization

**Module:** `ai/face_engine.py`

- `FaceEngine.is_authorized(frame)` → `bool`
- Dual-mode recognition:
  1. **128-d deep embeddings** (face_recognition library, dlib-based)
  2. **512-bin HSV color histogram** descriptor fallback
- Encodes all images in `static/authorized_faces/` at startup
- Hot-reload via `FaceEngine.reload_encodings()` (called on face upload/delete)
- If authorized: sets `identity_score = 0.0`, triggers Authorized Override in FusionEngine
- If unauthorized + persons detected: `identity_score = 0.6`

---

### Step 6: Cloud Threat Detection

**Module:** `ai/cloud_engines.py`

- `CloudThreatEngine.process_safe(frame)` → `CloudResult(weapon, fire, theft, harmful, cloud_online)`
- Calls **Roboflow API** with the combined frame
- Result is cached — API is only called every `FRAME_SKIP` frames
- Gracefully degrades: if API fails 5+ consecutive times, switches to local OpenCV heuristic fallback (`ai/local_fallback_engine.py`)
- `LocalFallbackEngine.detect_weapon_heuristic(frame)` — color + shape heuristic

---

### Step 7: Re-Identification (ReID) Tracking

**Module:** `ai/reid_engine.py`, `ai/tracking_engine.py`

- `TrackingEngine.update(detections, frame)` → `tracks[]` (DeepSORT-based)
- For each track:
  - Crop bounding box from frame
  - `ReIDEngine.extract_embedding(crop)` → appearance feature vector
  - `ReIDEngine.match_or_register(embedding)` → `global_id`
  - Gallery: FIFO capped at 200 identities
- Draws `GID-<id>` label on frame per tracked person

---

### Step 8: Score Dictionary Assembly

```python
scores = {
    "vision":          vision_score,       # 0.0-1.0 (YOLO confidence)
    "audio":           audio_score,        # 0.0-1.0 (audio anomaly)
    "motion":          motion_score,       # 0.0-1.0 (pixel shift energy)
    "behaviour":       behaviour_score,    # 0.0-1.0 (trajectory classification)
    "behaviour_label": behaviour_label,    # "normal"|"running"|"loitering"|"crawling"
    "identity":        identity_score,     # 0.0 (auth) | 0.6 (unauth+detected)
    "weapon":          weapon_score,       # 0.0-1.0 (Roboflow)
    "fire":            fire_score,         # 0.0-1.0 (Roboflow)
    "theft":           theft_score,        # 0.0-1.0 (Roboflow)
    "harmful":         harmful_score,      # 0.0-1.0 (Roboflow)
    "intrusion":       motion*0.5 + identity*0.5,
    "unauthorized":    bool,
    "authorized":      bool,
}
```

---

### Step 9: Fusion + Temporal Smoothing

**Module:** `ai/fusion_engine.py`

**9a. Hard Overrides** (checked first, bypass ML fusion):
- `fire >= 0.70` → TCI=0.95, L5 CRITICAL
- `weapon >= 0.70` → TCI=0.90, L5 CRITICAL
- `weapon >= 0.50` or `intrusion >= 0.75` → TCI=0.78, L4 HIGH
- `authorized and weapon < 0.50` → TCI=0.15, L1 NORMAL

**9b. XGBoost Late Fusion:**
```python
# Platt scaling (calibration)
cal_vision   = 1 / (1 + exp(-1.5 * vision + 0.5))
cal_audio    = 1 / (1 + exp(-1.5 * audio + 0.5))
cal_motion   = 1 / (1 + exp(-1.5 * motion + 0.5))
cal_identity = 1 / (1 + exp(-1.5 * identity + 0.5))

# XGBoost prediction
x_input = [cal_vision, cal_audio, cal_motion, cal_identity, is_night]
base_tci = xgb_model.predict(x_input)
```
Falls back to naive weighted sum if model unavailable.

**9c. Contextual Boosters:**
- `unauthorized`: base += 0.18
- `behaviour in ("running", "crawling", "loitering")`: base += 0.12

**9d. EMA Temporal Smoothing:**
```python
tci = 0.3 * raw_tci + 0.7 * previous_tci
```

**9e. Level & Incident Type Mapping** (see Architecture doc for thresholds)

**9f. Explainability:**
- `uncertainty` = normalized std dev of input signals (0=confident, 1=uncertain)
- `confidence_band` = (tci ± uncertainty * 0.2)
- `top_factors` = top 3 score × weight contributions

---

### Step 10: Voice SOS Override

**Module:** `ai/voice_sos_engine.py`

- VOSK offline speech recognition running in a background thread
- Captures microphone audio, recognizes keywords
- `VoiceSosEngine.get_command_safe()` → `"EMERGENCY"` | `"SIREN"` | `None`
- `"EMERGENCY"` → forces TCI=1.0, level=5, status="CRITICAL"
- `"SIREN"` → directly activates siren hardware

---

### Step 11: Escalation Actions

**Module:** `core/escalation.py`, `core/system_engine.py`

- `EscalationEngine.evaluate(level)` → `EscalationAction` dataclass
- Actions with cooldowns:
  - **Siren**: 60-second cooldown (synchronous — hardware must fire immediately)
  - **Voice Call**: 120-second cooldown

| Action | Queue/Sync | Notes |
|---|---|---|
| `siren.activate()` | **Sync** | Hardware must fire without delay |
| `alert_service.save_snapshot()` | Queue | Disk I/O |
| `encrypted_evidence.save_encrypted_frame()` | Queue | AES encryption + disk |
| `alert_service.send_sms_safe()` | Queue | Twilio network call |
| `dispatch_service.create_package()` | Queue | DB write + SMS |
| `alert_service.make_call_safe()` | Queue | Twilio voice call |
| `database.log_event()` | Queue | SQLite write |

**Authorization Guard:** Authorized users never trigger snapshots, SMS, evidence, DB events — **unless weapon_score >= 0.50**.

---

### Step 12: Shared State Update

**Module:** `core/state.py`

- `state.update(...)` — thread-safe update of the global shared state object
- Includes: tci, level, status, reason, scores, top_factors, uncertainty, latency, fps, queue_depth
- WebSocket handler reads `state.get_ws_payload()` every 0.5s and pushes to all connected dashboard clients

---

### Step 13: HUD Overlay

- `_draw_hud(frame, ...)` — draws semi-transparent overlay on the combined camera frame
- **Top banner**: TCI score, level, status, behaviour label
- **Right strip**: weapon/fire scores, auth status, P95 latency, FPS
- **Bounding boxes**: YOLO detections in level-appropriate color
  - L1: Green | L2: Yellow | L3: Orange | L4: Red-orange | L5: Red
- Annotated frame saved as `cached_annotated_frame` → served via MJPEG `/video` stream

---

## Performance Characteristics

| Metric | Value |
|---|---|
| Target FPS | ~30 fps |
| ML inference rate | ~5 FPS (every 6th frame) |
| Fast-path latency | <2ms (cached frame return) |
| Full ML pass latency | ~30–100ms |
| Task queue capacity | 50 items |
| Audio capture rate | 16 kHz, 16-bit mono |
| Video resolution | 640×480 per camera (1280×480 for 2-cam, 1280×960 for 4-cam) |
| ReID gallery size | 200 identities (FIFO) |
| Face encodings | In-memory, hot-reloadable |

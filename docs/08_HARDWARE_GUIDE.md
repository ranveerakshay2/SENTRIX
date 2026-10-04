# SENTRIX — Hardware Guide

> Physical deployment architecture, bill of materials, and wiring guide

---

## System Overview

SENTRIX is designed for **edge deployment** on local hardware with:
- Complete electrical isolation from cloud infrastructure
- Multi-sensor coverage (video + audio + GPIO actuation)
- Battery-backed power continuity (UPS)
- Local VLAN isolation (no public internet required for core functions)

---

## Hardware Block Diagram

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    SENTRIX EDGE COMPUTE HOST                                  │
│               Intel NUC / Apple Silicon (8-Core CPU, 8GB+ RAM)               │
│                                                                              │
│  [USB 3.0 Host Controller] ◄── Primary Camera (UVC, 1080p)                  │
│  [Gigabit Ethernet RJ45]   ◄── Secondary Camera (RTSP, H.264, Port 554)     │
│  [3.5mm / USB Audio ADC]   ◄── Omnidirectional Microphone (16 kHz)          │
│  [GPIO Header / USB-Relay] ──► Optocoupler Relay (5V TTL) → Siren           │
│  [Internal NVMe M.2 SSD]   ──► AES Evidence + SQLite WAL                   │
│  [Gigabit Ethernet RJ45]   ──► Local Subnet VLAN 10 (192.168.1.x)          │
└──────────────────────┬───────────────────────────────────────────────────────┘
                       │
         ┌─────────────┼──────────────────────┐
         ▼             ▼                      ▼
  Primary Camera  Secondary Camera     Siren Actuator
  (USB 3.0 UVC)   (RTSP IP Camera)   (via Optocoupler)
  1080p @ 30fps   1080p, IR Night     PC817 + Flyback
                  Vision              Diode + 12V Siren
```

---

## Bill of Materials (BOM)

### Computing Platform

| Component | Specification | Notes |
|---|---|---|
| Edge Computer | Intel NUC or Apple Mac Mini (M1/M2) | Min 8-core CPU, 8GB RAM |
| Storage | NVMe M.2 SSD, ≥256GB | For SQLite DB + evidence vault |
| OS | Ubuntu 22.04 LTS or macOS 14+ | Python 3.11+ required |

### Cameras

| Component | Specification | Interface |
|---|---|---|
| Primary Camera | 1080p USB UVC wide-angle | USB 3.0 |
| Secondary Camera | 1080p RTSP IP Camera, IR Night Vision | Gigabit Ethernet |
| Cable | USB 3.0 Type-A, ≤5m | — |

### Audio

| Component | Specification | Notes |
|---|---|---|
| Microphone | Omnidirectional USB or 3.5mm | SNR ≥ 58dB, 16 kHz capable |
| ADC | USB Audio Adapter (if 3.5mm mic) | UAC-compliant |

### Siren Actuator

| Component | Specification | Notes |
|---|---|---|
| Optocoupler Module | PC817 + protective diode | Electrical isolation |
| USB Relay / GPIO | 5V TTL relay module | Triggers on GPIO HIGH signal |
| Siren/Buzzer | 12V DC piezoelectric or magnetic siren | 85–120 dB |
| Wiring | 18 AWG, properly rated for current draw | — |

### Power Distribution

| Component | Specification | Notes |
|---|---|---|
| UPS | 600VA line-interactive | Min 15-min battery backup |
| SMPS | 12V 5A regulated | Powers siren + relay |
| Buck Converter | 5V 3A step-down | For relay module logic level |
| Mains Input | 230V AC (India) / 120V AC (US) | Fused |

### Networking

| Component | Specification | Notes |
|---|---|---|
| Router/Switch | Gigabit managed switch | VLAN support for isolation |
| Network Cables | Cat6 Ethernet | For IP camera and host |
| VLAN | VLAN 10 (192.168.1.x) | Isolated from internet |

---

## Camera Configuration

### Primary USB Camera
```python
# hardware/camera.py
cap = cv2.VideoCapture(0)          # USB camera index
cap.set(cv2.CAP_PROP_FRAME_WIDTH,  1280)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 720)
cap.set(cv2.CAP_PROP_FPS, 30)
```

### Secondary RTSP IP Camera
```
RTSP URL format: rtsp://admin:password@192.168.1.50:554/stream
```

Set in `.env`:
```
CAMERA_RTSP_URL=rtsp://admin:password@192.168.1.50:554/stream
```

---

## Siren Wiring

```
Edge Computer USB Port
    │
    └──► USB-Relay Module
              │ 5V TTL signal
              ▼
         Optocoupler (PC817)
              │ Isolated output
              ▼
         12V Relay Coil
              │
              ▼
         12V Siren ←──── 12V SMPS Power Supply
         (N.O. contact)
```

**Activation trigger in code:**
```python
# hardware/siren.py
def activate(self):
    # Set GPIO pin HIGH / send relay command via USB
    ...
```

---

## Power Wiring Diagram

```
230V AC Mains
    │
    ▼
600VA UPS (Line-Interactive)
    │
    ├──► 12V 5A SMPS ──► 12V Distribution Bus
    │                         ├──► IP Camera (PoE injector optional)
    │                         ├──► Siren + Relay
    │                         └──► 5V Buck Converter ──► Relay Logic
    │
    └──► Edge Computer (via UPS outlet)
              ├──► USB Cameras (bus-powered)
              └──► USB Audio Adapter
```

---

## Deployment Checklist

- [ ] Edge computer on UPS power
- [ ] Primary USB camera connected, index 0
- [ ] Secondary RTSP camera on 192.168.1.50 (or configured URL)
- [ ] Microphone on USB/3.5mm ADC
- [ ] Siren wired via relay/optocoupler
- [ ] Network: VLAN 10 isolated subnet
- [ ] VOSK model downloaded to `models/vosk-model/`
- [ ] YOLOv8 weights: `yolov8n.pt` in root and `models/`
- [ ] XGBoost model: `models/tci_xgboost.json`
- [ ] `.env` file populated (see Setup guide)
- [ ] `python -m pytest smoke_test.py` passes
- [ ] Dashboard accessible at `http://192.168.1.x:8000/dashboard`

---

## Physical Placement Recommendations

| Location | Sensor | Coverage |
|---|---|---|
| Entry/hallway | Primary camera | Wide-angle, covers door |
| Living room | Secondary IP camera | IR night vision for low-light |
| Central location | Microphone | Omni pickup for entire space |
| Near breaker box | Siren | Maximum acoustic coverage |
| Locked cabinet | Edge computer | Tamper resistance |

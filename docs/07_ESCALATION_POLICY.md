# SENTRIX — Escalation Policy

> 5-Level TCI Threat Escalation Matrix

---

## Overview

The Escalation Engine is **fully declarative** — it maps a TCI level integer (1–5) to a structured `EscalationAction` dataclass. It has no side effects of its own; `SystemEngine` reads the action plan and executes each step.

---

## Threat Level Definitions

| Level | TCI Range | Status | Color | Description |
|---|---|---|---|---|
| **L1** | 0.00 – 0.25 | NORMAL | 🟢 Green | Routine activity — no anomalies |
| **L2** | 0.26 – 0.50 | SUSPICIOUS | 🟡 Yellow | Unusual activity detected (motion, unauth, audio) |
| **L3** | 0.51 – 0.70 | ELEVATED | 🟠 Orange | Multiple risk factors converging |
| **L4** | 0.71 – 0.85 | HIGH | 🔴 Red-Orange | Confirmed threat indicators (weapon, intrusion) |
| **L5** | 0.86 – 1.00 | CRITICAL | 🔴 Red | Critical threat confirmed — all assets at risk |

---

## Action Matrix

| Action | L1 | L2 | L3 | L4 | L5 |
|---|:---:|:---:|:---:|:---:|:---:|
| **Event logged to DB** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Snapshot saved** (JPEG) | ❌ | ✅ | ✅ | ✅ | ✅ |
| **SMS alert** (Twilio) | ❌ | ✅ | ✅ | ✅ | ✅ |
| **Siren activated** (60s cooldown) | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Encrypted evidence** (AES-256-GCM) | ❌ | ❌ | ✅ | ✅ | ✅ |
| **Dispatch form** (Police/Fire) | ❌ | ❌ | ❌ | ✅ | ✅ |
| **Automated voice call** (120s cooldown) | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## Hard Override Rules (Pre-Fusion)

These bypass the XGBoost fusion model entirely and jump directly to a level:

```
fire_score >= 0.70     → Immediate L5 CRITICAL (TCI=0.95)
weapon_score >= 0.70   → Immediate L5 CRITICAL (TCI=0.90)
weapon_score >= 0.50   → Immediate L4 HIGH (TCI=0.78)
  or intrusion >= 0.75
authorized user + no weapon → Force L1 NORMAL (TCI=0.15)
```

**Authorization Exception:**
- Authorized user with `weapon_score >= 0.50` → authorization is **overridden** → full escalation proceeds

---

## Cooldown System

| Action | Cooldown | Rationale |
|---|---|---|
| Siren | **60 seconds** | Prevents continuous siren activation between frames |
| Voice Call | **120 seconds** | Prevents repeated calls per incident |
| SMS | **300 seconds** (5 min) | Twilio rate limits + user experience |

Special case: **L5 CRITICAL SMS** always sends, even if cooldown hasn't expired (if last SMS was not already L5).

---

## Task Queue Safety Valve

All side-effect actions (except siren) are enqueued to a bounded task worker:
```python
_task_queue = queue.Queue(maxsize=50)
```

If the queue is full (alert storm scenario), tasks are **silently dropped** — the system prefers to continue processing frames over buffering an unbounded backlog.

---

## Authorization Guard

For every escalation action:
```python
authorized_no_weapon = authorized and (weapon_score < 0.50)

if not authorized_no_weapon:
    # Execute snapshot, evidence, SMS, dispatch, DB log
```

An authorized resident never generates:
- Alert snapshots
- Encrypted evidence bundles  
- SMS notifications
- Database event logs
- Dispatch packages

Unless they're carrying a weapon (weapon_score ≥ 0.50).

---

## Voice SOS Override

Speaking **"emergency"** triggers an immediate L5 override:
```python
if voice_cmd == "EMERGENCY":
    result.level  = 5
    result.tci    = 1.0
    result.status = "CRITICAL"
    result.reason = "Voice SOS emergency triggered by user"
```

Speaking **"siren"** directly activates the siren hardware without escalating the level.

---

## Escalation Flow Diagram

```
TCI Result from FusionEngine
           │
    ┌──────▼──────┐
    │  Level 1?   │ → Log only
    │  Level 2?   │ → Log + Snapshot + SMS
    │  Level 3?   │ → Log + Snapshot + SMS + Siren + Evidence
    │  Level 4?   │ → All L3 + Dispatch Form
    │  Level 5?   │ → All L4 + Voice Call
    └──────┬──────┘
           │
    ┌──────▼──────────────────────────┐
    │ authorized_no_weapon?           │
    │ (authorized AND weapon < 0.50)  │
    └────────┬──────────────┬─────────┘
             │ YES          │ NO
             ▼              ▼
         Skip all       Execute all
         side-effects   side-effects
         (Log suppressed too)
```

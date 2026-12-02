<div align="center">

![StrideLab Banner](assets/banner.jpg)

# StrideLab

**Adaptive Endurance, Strength & Recovery Coaching — Built Offline-First for Android.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%C2%B7%20AMOLED-00E5FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Private%20Alpha-FF9100?style=for-the-badge)
![License](https://img.shields.io/badge/License-Closed%20Source-1F242D?style=for-the-badge)

*This repository is a public product & architecture showcase. Source code and installable APKs are **not** publicly distributed.*

</div>

---

## Overview

**StrideLab** is a native Android training platform built for runners, hybrid athletes, and strength-focused athletes who want structured, physiologically sound programming without cloud lock-in.

Designed around a pitch-black **Material 3 AMOLED** interface, StrideLab pairs a deterministic multi-engine coaching system with recovery biometrics, guided workout execution, and optional Garmin Connect syncing—while keeping 100% of core planning, logging, and analysis functional **offline in Local Mode**.

---

## How StrideLab Generates Training Plans

Rather than pulling static templates from a server, StrideLab generates plans **on-device** through a deterministic, multi-stage pipeline before anything touches your calendar:

1. **Capacity & History Calibration**
   Evaluates your recent completed weeks, longest recent run, and available equipment—without fabricating synthetic mileage for true beginners (who receive progressive time-only run/walk cycles instead of arbitrary distance targets).
2. **Periodization & Volume Budgeting**
   Builds structured **3:1 loading/recovery macrocycles** and goal-specific race tapers (5K, 10K, Half Marathon, Marathon) while enforcing strict weekly mileage budgets and safe week-to-week long-run progression caps.
3. **Cross-Discipline Scheduling & Interference Checks**
   Places quality sessions, long runs, strength days, plyometrics, and conditioning with hard-day recovery spacing, optional daily time-budget limits, and priority-ranked placement when stacking multiple disciplines.
4. **Day-to-Day Recovery Shaping**
   Automatically tapers easy/recovery session volume before long runs, after hard workouts, and when a session is sandwiched between demanding days.
5. **Pure Blueprint Preview & Explicit Approval**
   Every generated plan opens as an in-memory **Blueprint Preview** where you can inspect weekly structure, session doses, and targeted muscle groups—nothing is persisted until you explicitly approve it.
6. **Post-Generation Adaptation & Local Undo**
   Once active, individual workouts can be scaled (`-2` Much Easier to `+2` Much Harder) or swapped to easier/harder movement regressions without pushing "catch-up" mileage onto other days, with every adaptation backed by a local rollback revision.

```mermaid
flowchart LR
    A["Athlete Profile, History & Gear"] --> B["Periodization & Volume Budget"]
    B --> C["Specialized Discipline Engines"]
    C --> D["Interference & Recovery Shaping"]
    D --> E["In-Memory Blueprint Preview"]
    E -->|User Approves| F["Active Calendar & Guided Execution"]
    F --> G["Feedback, Health Holds & Dynamic Adaptation"]
    G -->|Reversible Local Diffs| F
```

---

## Multi-Engine Coaching Architecture

StrideLab routes each training goal to a dedicated coaching engine while coordinating recovery and readiness across all active plans:

| Engine | Focus | What It Does |
| :--- | :--- | :--- |
| **Running Engine (1.5)** | Endurance & Race Prep | Weekly volume budgeting, 3:1 deloads, race tapers, time-only beginner run/walk onboarding, pace/HR zone calibration, and quality workout construction. |
| **Strength Engine (1.6)** | Hypertrophy & Force | 1–6 day splits, progressive overload, equipment-matched exercise selection, and target RIR/effort cues. |
| **Calisthenics Engine (1.7)** | Bodyweight & Skills | 1–6 day skill progressions and bodyweight programming with deterministic easier/harder movement alternatives. |
| **Hybrid & Conditioning Engine (1.8)** | Multi-Sport & Metabolic | Coordinates combined multi-discipline plans (up to 6 tracks), balancing hard lower-body, plyometric, and interval exposures against daily time caps. |
| **Supporting Coach Engine** | Mobility, Plyo & Iso | Builds complementary plyometrics, isometrics, and mobility/recovery tracks that respect your primary running or strength calendar. |
| **Coaching Intelligence (1.9) & Adaptive Engine (2.0)** | Readiness & Progression | Monitors fatigue, soreness, and health holds; proposes opt-in aerobic-efficiency progressions; and adjusts non-running recovery doses after missed or high-effort sessions. |

---

## Key Capabilities

- **Workout Hub & Guided Execution** — 45+ guided sessions, progressive multi-week challenges, and a flexible empty set logger with local checkpointing for timers, EMOMs, and confirmed sets.
- **Session Debrief & Running Analysis** — On-device read-only analyzers surface telemetry-backed observations on effort, pacing, terrain, and running dynamics without altering raw source recordings.
- **Recovery & Biometrics Dashboard** — Tracks **RHR**, **HRV (overnight rMSSD)**, and **Sleep** baselines on the Today view.
- **Garmin Connect & Offline FIT Support** — Optional Garmin Personal API sync plus offline Garmin FIT workout export—all core training and activity views work offline and signed-out.
- **Local Backup & Recovery** — Encrypted local persistence, activity backup/restore, and offline maps with zero mandatory cloud dependency.

---

## Screenshots

*Captured live on an Android Virtual Device (`Pixel 9`, Android 15).*

<div align="center">

| Today & Biometrics | Plan Builder | Train & Plan |
| :---: | :---: | :---: |
| <img src="assets/screenshots/screen_01_launch.png" width="240" alt="Today Dashboard" /> | <img src="assets/screenshots/screen_07_plan_builder.png" width="240" alt="Adaptive Plan Builder" /> | <img src="assets/screenshots/screen_03_quick_add.png" width="240" alt="Train & Plan Sheet" /> |

| Workout Hub | Training Calendar | Activity & Settings |
| :---: | :---: | :---: |
| <img src="assets/screenshots/screen_06_workout_hub.png" width="240" alt="Workout Hub" /> | <img src="assets/screenshots/screen_02_training.png" width="240" alt="Training Calendar" /> | <img src="assets/screenshots/screen_05_more.png" width="240" alt="More & Offline Settings" /> |

</div>

---

## Closed-Source & Distribution Notice

- **Closed Source:** StrideLab is proprietary software. No source code is hosted in or linked from this repository.
- **No Public APK:** Installable builds (`.apk` / `.aab`) are not available for download here.
- **Showcase Purpose:** This repository exists solely to present the product design, coaching architecture, and feature overview.

---

<div align="center">
<sub>© 2026 StrideLab. All rights reserved.</sub>
</div>

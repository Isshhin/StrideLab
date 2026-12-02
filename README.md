<div align="center">

![StrideLab Banner](assets/banner.jpg)

# StrideLab

**An offline-first Android coaching app for runners, lifters, and hybrid athletes.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%C2%B7%20AMOLED-00E5FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Private%20Alpha-FF9100?style=for-the-badge)
![License](https://img.shields.io/badge/License-Closed%20Source-1F242D?style=for-the-badge)

*Public product and architecture showcase. Source code and installable APKs are not distributed here.*

</div>

---

## Why StrideLab Exists

Training across running, strength, and conditioning usually means juggling separate apps that know nothing about each other. A running app pushes mileage without knowing you squatted heavy yesterday. A lifting app ignores your Sunday long run. And most of them lock basic planning behind cloud accounts or subscriptions.

StrideLab was built to fix four concrete problems:

| The Problem | How StrideLab Solves It |
| :--- | :--- |
| Cookie-cutter templates hand beginners arbitrary daily mileage targets and give experienced runners recycled PDFs. | Plans generate on-device from your recent completed weeks, longest recent run, and available gear. True beginners get progressive time-only run/walk cycles instead of made-up distance goals. |
| Single-sport apps ignore fatigue from other training. | Separate engines for Running, Strength, Calisthenics, Conditioning, and Mobility coordinate around shared recovery spacing, hard-day limits, and optional daily time caps. |
| Aggressive auto-adjustments silently rewrite your week or dump missed mileage onto the next day. | Every plan opens as an in-memory Blueprint Preview first. Scaling a session (`-2` to `+2`) or swapping an exercise happens deterministically without pushing catch-up mileage onto other days, and every change keeps a local undo revision. |
| Cloud lock-in breaks the app when you lose signal or skip creating an account. | Local Mode runs offline end to end. Plan generation, guided workouts, FIT export, encrypted backups, and Garmin Personal API syncing all work without a cloud account. |

---

## Key Strengths

- Structured around **3:1 loading and recovery macrocycles** with goal-specific race tapers (5K, 10K, Half Marathon, Marathon) and strict weekly volume budgets.
- Coordinates **up to six stacked training tracks** (such as marathon prep alongside strength, calisthenics, and mobility) using priority-ranked placement so your primary goal keeps its schedule.
- Shapes day-to-day recovery load automatically, easing volume before long runs, after hard sessions, and on days sandwiched between demanding workouts.
- Native Jetpack Compose interface on a pitch-black AMOLED theme, keeping screens fast to scan without social-feed clutter.

---

## How StrideLab Generates a Plan

```mermaid
flowchart LR
    A["Your History, Gear & Time Budget"] --> B["Periodization & Volume Budget"]
    B --> C["Specialized Discipline Engines"]
    C --> D["Interference & Recovery Shaping"]
    D --> E["In-Memory Blueprint Preview"]
    E -->|You Approve| F["Active Calendar & Guided Execution"]
    F --> G["Readiness, Health Holds & Dynamic Adaptation"]
    G -->|Reversible Local Diffs| F
```

1. **Calibrate to your baseline.** Evaluates recent training volume, longest run, and equipment on-device.
2. **Shape the macrocycle.** Enforces weekly mileage budgets, 3:1 deload weeks, and race tapers.
3. **Coordinate across disciplines.** Places quality sessions, long runs, strength splits, and supporting work with hard-day spacing and daily time-budget guards.
4. **Shape day-to-day recovery.** Scales easy and recovery volume around hard days and long runs so fatigue stays manageable.
5. **Preview before committing.** Lets you inspect every week, session dose, and targeted muscle group in the Blueprint Preview before anything is saved.
6. **Adapt with rollback.** Supports `-2` to `+2` difficulty scaling, easier/harder movement swaps, and opt-in aerobic-efficiency progressions, each backed by local undo revisions.

---

## Multi-Engine Coaching Architecture

Each training goal routes to a specialized coaching engine while a central intelligence layer tracks readiness and health holds across your calendar:

| Engine | Focus | What It Handles |
| :--- | :--- | :--- |
| Running Engine (1.5) | Endurance and race prep | Weekly volume budgeting, 3:1 deloads, race tapers, time-only beginner run/walk onboarding, pace and HR zone calibration, and quality session construction. |
| Strength Engine (1.6) | Hypertrophy and force | 1 to 6 day splits, progressive overload, equipment-matched exercise selection, and target RIR/effort cues. |
| Calisthenics Engine (1.7) | Bodyweight and skills | 1 to 6 day bodyweight and skill progressions with deterministic easier/harder movement swaps. |
| Hybrid and Conditioning Engine (1.8) | Multi-sport and metabolic | Coordinates combined multi-discipline plans (up to 6 tracks), balancing hard lower-body, plyometric, and interval exposures against daily time caps. |
| Supporting Coach Engine | Mobility, plyo, and iso | Builds complementary plyometrics, isometrics, and mobility/recovery tracks that fit around your primary calendar. |
| Coaching Intelligence (1.9) and Adaptive Engine (2.0) | Readiness and progression | Tracks fatigue, soreness, and health holds; proposes opt-in aerobic-efficiency progressions; and adjusts recovery doses after missed or high-effort sessions. |

---

## Execution, Telemetry, and Privacy

- **Workout Hub and Guided Execution:** Includes 45+ guided sessions, multi-week challenges, and a flexible empty set logger with local checkpointing for timers, EMOMs, and confirmed sets.
- **Read-Only Session Debriefs:** On-device analyzers surface observations on effort, pacing, terrain, and running dynamics without altering raw source recordings.
- **Recovery and Biometrics:** Tracks RHR, HRV (overnight rMSSD), and Sleep baselines on the Today view.
- **Garmin Connect and Offline FIT Export:** Supports optional Garmin Personal API sync and offline Garmin FIT workout export while keeping all core views functional offline and signed out.

---

## Screenshots

*Captured live on a Pixel 9 Android Virtual Device (Android 15).*

<div align="center">

| Today & Biometrics | Plan Builder | Train & Plan |
| :---: | :---: | :---: |
| <img src="assets/screenshots/screen_01_launch.png" width="240" alt="Today Dashboard" /> | <img src="assets/screenshots/screen_07_plan_builder.png" width="240" alt="Adaptive Plan Builder" /> | <img src="assets/screenshots/screen_03_quick_add.png" width="240" alt="Train & Plan Sheet" /> |

| Workout Hub | Training Calendar | Activity & Settings |
| :---: | :---: | :---: |
| <img src="assets/screenshots/screen_06_workout_hub.png" width="240" alt="Workout Hub" /> | <img src="assets/screenshots/screen_02_training.png" width="240" alt="Training Calendar" /> | <img src="assets/screenshots/screen_05_more.png" width="240" alt="More & Offline Settings" /> |

</div>

---

## Closed-Source and Distribution Notice

StrideLab is proprietary software. No source code is hosted in or linked from this repository, and no installable builds (`.apk` or `.aab`) are available here. This repository exists solely as a product and architecture overview.

---

<div align="center">
<sub>© 2026 StrideLab. All rights reserved.</sub>
</div>

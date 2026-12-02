<div align="center">

![StrideLab Banner](assets/banner.jpg)

# StrideLab

### Most training apps treat athletes like spreadsheets—and lock their data in the cloud. StrideLab doesn't.

**An offline-first, multi-discipline coaching engine for Android—built for runners, lifters, and hybrid athletes who want real periodization without cloud lock-in.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![UI](https://img.shields.io/badge/UI-Jetpack%20Compose%20%C2%B7%20AMOLED-00E5FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Private%20Alpha-FF9100?style=for-the-badge)
![License](https://img.shields.io/badge/License-Closed%20Source-1F242D?style=for-the-badge)

*Public product & architecture showcase. Source code and installable APKs are **not** publicly distributed.*

</div>

---

## Why StrideLab Exists

If you train seriously—especially across more than one discipline—you already know how broken modern fitness apps are:

| The Problem | What StrideLab Did About It |
| :--- | :--- |
| **Cookie-cutter templates** that hand every beginner arbitrary 4 km/day targets and every intermediate runner the same recycled PDF. | **History-calibrated, on-device generation.** StrideLab reads your actual completed weeks, longest recent run, and available equipment—giving true beginners progressive *time-only* run/walk cycles instead of fabricated mileage. |
| **Siloed single-sport apps.** Your running app has no idea you did heavy squats yesterday; your lifting app doesn't care you have a 22 km long run on Sunday. | **Cross-discipline interference awareness.** Separate engines for Running, Strength, Calisthenics, Conditioning, and Mobility coordinate around shared recovery spacing, hard-day limits, and optional daily time caps. |
| **Reckless "AI" auto-adjustments** that silently overwrite your week or pile missed mileage onto tomorrow. | **Blueprint Preview + Reversible Adaptation.** Every plan opens as an in-memory preview first. When you scale a session (`-2` to `+2`) or swap a movement, StrideLab adapts deterministically—never pushing "catch-up" mileage—with full local undo. |
| **Cloud lock-in & paywalled telemetry.** Lose signal on a trail or skip an account sign-up, and half the app stops working. | **100% Offline-First in Local Mode.** Plan generation, guided execution, FIT workout export, encrypted backups, and Garmin Personal API syncing all work locally—even signed out. |

---

## What Makes StrideLab Different

- **Real Periodization, Not Random Workouts** — Every plan is structured around **3:1 loading/recovery macrocycles**, goal-specific race tapers (5K to Marathon), strict weekly volume budgets, and day-to-day load shaping that automatically eases sessions before long runs or after hard efforts.
- **Six Specialized Engines Working as One** — Instead of one generic prompt trying to do everything, StrideLab routes each goal to a dedicated, deterministic coaching engine while a central intelligence layer watches readiness, fatigue, and health holds across your whole calendar.
- **Built for Hybrid Reality** — Stack up to six training tracks (e.g., Marathon prep + 2-day Strength + Mobility/Plyo support) with priority-ranked placement so your primary goal never gets crowded out.
- **Zero Fluff, Pure AMOLED Focus** — Native Jetpack Compose UI designed for pitch-black OLED screens: fast, quiet, battery-friendly, and free of social-feed clutter.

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

1. **Calibrate to Reality** — Evaluates recent training volume, longest run, and equipment on-device.
2. **Shape the Macrocycle** — Enforces weekly mileage budgets, 3:1 deload weeks, and race tapers.
3. **Coordinate Across Disciplines** — Places quality sessions, long runs, strength splits, and supporting work with hard-day spacing and daily time-budget guards.
4. **Shape Day-to-Day Recovery** — Scales easy/recovery volume around hard days and long runs so fatigue doesn't compound silently.
5. **Preview Before Committing** — Inspect every week, dose, and targeted muscle group in the **Blueprint Preview** before a single session is saved.
6. **Adapt Without Breaking the Week** — Adjust difficulty (`-2` to `+2`), swap movements easier/harder, or accept opt-in aerobic-efficiency progressions—all backed by local rollback revisions.

---

## Inside the Multi-Engine Architecture

| Engine | Role | How It Helps You |
| :--- | :--- | :--- |
| **Running Engine (1.5)** | Endurance & Race Prep | Weekly volume budgeting, 3:1 deloads, race tapers, time-only beginner run/walk onboarding, pace/HR zone calibration, and quality session construction. |
| **Strength Engine (1.6)** | Hypertrophy & Force | 1–6 day splits, progressive overload, equipment-matched exercise selection, and target RIR/effort cues. |
| **Calisthenics Engine (1.7)** | Bodyweight & Skills | 1–6 day bodyweight & skill progressions with deterministic easier/harder movement alternatives. |
| **Hybrid & Conditioning Engine (1.8)** | Multi-Sport & Metabolic | Coordinates combined multi-discipline plans (up to 6 tracks), balancing hard lower-body, plyometric, and interval exposures against daily time caps. |
| **Supporting Coach Engine** | Mobility, Plyo & Iso | Builds complementary plyometrics, isometrics, and mobility/recovery tracks that fit around your primary calendar. |
| **Coaching Intelligence (1.9) & Adaptive Engine (2.0)** | Readiness & Progression | Tracks fatigue, soreness, and health holds; proposes opt-in aerobic-efficiency progressions; and adjusts recovery doses after missed or high-effort sessions. |

---

## Execution, Telemetry & Privacy

- **Workout Hub & Guided Execution** — 45+ guided sessions, progressive multi-week challenges, and a flexible empty set logger with local checkpointing for timers, EMOMs, and confirmed sets.
- **Read-Only Session Debriefs** — On-device analyzers surface telemetry-backed insights on effort, pacing, terrain, and running dynamics without ever mutating your raw recordings.
- **Recovery & Biometrics** — Tracks **RHR**, **HRV (overnight rMSSD)**, and **Sleep** baselines right on the Today view.
- **Garmin Connect & Offline FIT Export** — Optional Garmin Personal API sync plus offline Garmin FIT workout export—all core views work offline and signed-out.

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
- **Showcase Purpose:** This repository exists solely to present the product vision, coaching architecture, and UI/UX.

---

<div align="center">
<sub>© 2026 StrideLab. All rights reserved.</sub>
</div>

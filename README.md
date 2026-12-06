# Cause-Aware ECU Fault Diagnosis and Autonomous Recovery on STM32 & ESP32

> **Start Here:** New to the project? Read **[docs/teammate_briefing.md](docs/teammate_briefing.md)** first for the 1-page summary, setup checklist, and interview Q&A, then check your weekly tasks in **[docs/team_workstreams.md](docs/team_workstreams.md)**.

---

## Problem Statement

1. Modern cars rely on dozens of small computers called Electronic Control Units (ECUs) that talk over a shared vehicle network called the Controller Area Network (CAN) bus, which has no built-in message encryption or sender authentication.
2. When a sensor reading arriving at an ECU looks wrong, existing safety checks usually cannot tell whether a real hardware sensor broke (for example, a stuck potentiometer, wiring drift, or noise) or a compromised node is forging or flooding CAN frames (a spoofing or Denial of Service [DoS] attack).
3. As Ayat et al. (2026) explicitly warn, treating a CAN attack like a physical wiring failure pushes legitimate ECUs into permanent fail-safe lockout, shutting down vehicle control completely.
4. Conversely, most academic CAN Intrusion Detection Systems (IDS) run on expensive, high-memory computers (like a Raspberry Pi or NVIDIA Jetson), stop after raising a warning alert, and leave real-time recovery completely unimplemented.
5. Our project solves both problems on cheap microcontrollers (STM32 and ESP32): the ECU uses software-only timing and physics-model checks to separate normal driving, physical sensor faults, and CAN attacks in real time, then automatically executes the right recovery action for each cause using a software backup called a virtual sensor.

## One-Sentence Novelty Claim

> *"Unlike 2025–2026 automotive fault papers that either run offline on high-RAM computers or treat every CAN anomaly identically and lock down the ECU, our system runs a lightweight physics-and-timing disambiguator directly on an STM32/ESP32 microcontroller to separate physical sensor failures from CAN spoofing or DoS attacks in real time—and autonomously recovers each cause differently using an observer-based virtual sensor within a bounded Fault-Tolerant Time Interval."*

---

## System Overview Diagram

```mermaid
flowchart LR
    subgraph PhysicalPlant["Physical Plant or Simulator"]
        PLANT["Plant / Sensor Simulator (DC Motor + Encoder or Simulink)"]
        SENS_ECU["Sensor Node (ESP32 #1 - Reads Throttle/Speed + Fault Injector)"]
        PLANT -->|"Measured Speed & Torque"| SENS_ECU
    end

    subgraph Threat["Adversarial / Bus Stress Node"]
        ATK["Attacker Node (ESP32 #3 - Inject, Replay, DoS, Slow-Ramp Spoof)"]
    end

    CAN(("CAN Bus 500 kbps (CAN_H / CAN_L + 120 Ohm)"))

    SENS_ECU -->|"TX CAN 0x100, 0x110 (SN65HVD230)"| CAN
    ATK -->|"Injected / Flooded Frames (SN65HVD230)"| CAN

    subgraph MainECU["Main ECU (STM32F4/G4 or ESP32 #2)"]
        direction TB
        RX["CAN RX Buffer & Bus-Off Monitor"]
        FEAT["Feature Extraction (Residual, Residual Rate, Delta-t, Counters)"]
        OBS["Virtual Sensor / Luenberger Observer (Software Estimate)"]
        RES["Residual Generator (y_CAN - y_hat)"]
        CLF["3-Way Classifier (Rule Baseline -> Tiny Tree / INT8 MLP)"]
        DEB["Decision & Debounce Logic (Up/Down Hysteresis Counters)"]
        REC["Recovery Manager FSM (Normal / Suspect / Sensor Fault / Spoofing / Limp Home / Recovered)"]
        SAFE["Safe State & Actuator Driver (PWM Throttle/Motor Clamp)"]
        LOG["UART Telemetry Logger (115200/921600 baud)"]

        RX -->|"Raw Frames + Timestamps"| FEAT
        RX -->|"y_CAN + Alive/DLC"| RES
        OBS -->|"y_hat Estimate"| RES
        RES -->|"r(k), dr/dt"| FEAT
        FEAT -->|"Feature Vector"| CLF
        CLF -->|"Normal / Fault / Spoof"| DEB
        DEB -->|"Confirmed Event"| REC
        REC -->|"Nominal / Quarantine + y_hat / Limp Home"| SAFE
        REC -->|"Control Input u(k)"| OBS
        REC -->|"State + Metrics"| LOG
        FEAT -->|"Residuals & Timing"| LOG
    end

    CAN -->|"CAN Frames"| RX
    SAFE -->|"Actuator Command (PWM)"| PLANT
    LOG -->|"UART CSV Stream"| PC["PC Analysis & Live Plotter (Python)"]
```

---

## Documentation Table of Contents (`docs/`)

| Document | What It Covers |
| :--- | :--- |
| **[docs/teammate_briefing.md](docs/teammate_briefing.md)** | **Read First:** 1-page overview, software/hardware setup checklist, and 10 interview Q&A answers. |
| **[docs/architecture.md](docs/architecture.md)** | Problem statement, prior-art comparison, hardware wiring plan, 5-layer firmware layout, 10 ms timing budget, and Recovery FSM. |
| **[docs/block_diagram.mermaid](docs/block_diagram.mermaid)** | Standalone Mermaid source for the end-to-end system block diagram. |
| **[docs/interfaces.md](docs/interfaces.md)** | Frozen `500 kbps` CAN ID dictionary (`0x000`, `0x100`, `0x110`, `0x200`, `0x7F0`), byte layouts, `ecu_diag_if.h` C structs, and CSV/CLI formats. |
| **[docs/algorithms.md](docs/algorithms.md)** | Fault/attack parameters, Luenberger virtual sensor math, 7 lightweight features, baseline rules vs. `emlearn` C tree, and cause-specific recovery logic. |
| **[docs/evaluation_plan.md](docs/evaluation_plan.md)** | Metrics (Macro-F1, 3×3 confusion, FAR, TTD/TTR vs. FTTI, False Lockout Rate, RMSE, SRAM/CPU), `S1`–`S10` test matrix, baselines, and result tables. |
| **[docs/team_workstreams.md](docs/team_workstreams.md)** | Detailed 12-week plan, inputs/outputs, and done checklists for Workstreams A, B, and C, plus fallback plans. |
| **[docs/glossary.md](docs/glossary.md)** | Plain-language definitions for all acronyms (`ECU`, `CAN`, `TWAI`, `bxCAN`, `FTTI`, `DoS`, `DEM`, `UDS`, etc.). |

---

## Workstream Ownership (3 Students, 10–12 Weeks)

| Workstream | Core Responsibilities | Owner |
| :---: | :--- | :--- |
| **Workstream A** | Fault & attack injection (`S1`–`S10`), MATLAB/Simulink motor plant, `SimBus` Python runner, `trace_v1.csv` datasets, and bench automation scripts. | |
| **Workstream B** | Luenberger virtual-sensor calibration, 7-feature extractor, Rule baseline + `emlearn` C classifier, debounce tuning, and `core_c/` unit tests. | |
| **Workstream C** | 3-node STM32/ESP32 CAN hardware (`SN65HVD230`), DC motor + encoder bench, 6-state Recovery FSM, Bus-Off recovery, UART logging, and live demo. | |

---

## Git Workflow for Beginners

Follow these five rules so nobody overwrites a teammate's work:

1. **Never push straight to `main`:** `main` is always kept in a clean, building state.
2. **Create a branch per task:** Before editing files, create a short-lived branch from `main` (for example, `git checkout -b ws-a/simulink-plant` or `git checkout -b ws-c/can-pingpong`).
3. **Make small, clear commits:** Commit one logical change at a time with a clear message (e.g., `git commit -m "Add Luenberger observer step and freeze rule"`).
4. **Pull before push:** Sync the latest `main` into your branch (`git pull origin main`) before pushing (`git push -u origin <your-branch>`).
5. **Open a Pull Request (PR):** Open a PR on GitHub, have a teammate quickly review it (and run `gcc` host unit tests on `core_c/`), then merge into `main`.

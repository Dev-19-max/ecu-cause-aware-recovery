# System Architecture: Cause-Aware ECU Fault Diagnosis and Autonomous Recovery

*(Prepared for a 3-student, 4th-semester Electrical and Computer Engineering [ECE] team over 10–12 weeks. Written so a new teammate can understand the design and start building immediately without prior context.)*

---

## PART 1 — Problem Statement and Novelty in Plain Words

### 1. The Problem in Five Sentences
1. Modern cars rely on dozens of small computers called Electronic Control Units (ECUs) that talk over a shared vehicle network called the Controller Area Network (CAN) bus, which has no built-in message encryption or sender authentication.
2. When a sensor reading arriving at an ECU looks wrong, existing safety checks usually cannot tell whether a real hardware sensor broke (for example, a stuck potentiometer, wiring drift, or noise) or a compromised node is forging or flooding CAN frames (a spoofing or Denial of Service [DoS] attack).
3. As Ayat et al. (2026) explicitly warn, treating a CAN attack like a physical wiring failure pushes legitimate ECUs into permanent fail-safe lockout, shutting down vehicle control completely.
4. Conversely, most academic CAN Intrusion Detection Systems (IDS) run on expensive, high-memory computers (like a Raspberry Pi or NVIDIA Jetson), stop after raising a warning alert, and leave real-time recovery completely unimplemented.
5. Our project solves both problems on cheap microcontrollers (STM32 and ESP32): the ECU uses software-only timing and physics-model checks to separate normal driving, physical sensor faults, and CAN attacks in real time, then automatically executes the right recovery action for each cause using a software backup called a virtual sensor.

### 2. What Already Exists vs. What We Are Adding
Based on our 10-source prior-art audit in `novelty_check.md`, individual pieces of this puzzle already exist, so we must be honest about them:
* **Cyber-vs-physical classification already exists offline:** *Das, Griffith, & Rathore* (IEEE CCNC 2026) separate sensor faults from malicious attacks offline in Vehicle-to-Everything (V2X) Basic Safety Messages, and *Zanoon et al.* (Cybernetics and Information Technologies 2026) separate cyber attacks from sensor faults offline on `TON_IoT` IP/DNS datasets. Neither uses CAN frames, a virtual sensor, microcontroller firmware, or autonomous recovery.
* **Physics checks on CAN without analog hardware exist as detection-only:** Intel Patent `US11999364B2` (2024) compares ECU CAN streams against a physics reachable set for intrusion detection, and *PhyScout* (Xu et al., ACM CCS 2024) checks spatio-temporal perception consistency in autonomous vehicles. Neither isolates physical hardware degradation vs. spoofing to control an actuator on bare microcontrollers.
* **Voltage fingerprinting exists as detection-only hardware:** *CAN-LOC* (Levy et al., IEEE TIFS 2023) detects CAN spoofing using physical bus voltage waveforms, which requires high-rate Analog-to-Digital Converter (ADC) sampling and cannot distinguish a broken physical sensor wired to a genuine ECU from compromised ECU software.
* **ESP32/STM32 CAN safe-state and limp-mode firmware already exist on GitHub:** Repositories such as `imtuaz/can-gesture-network` (Nov 2026, ESP32 + STM32 CAN with TinyML gestures, End-to-End [E2E] cyclic redundancy checks, Bus-Off recovery, and safe state) and `pratik8815/STM32-CAN-Based-Automotive-ECU-Simulator` (STM32F429 Limp Mode + Diagnostic Trouble Codes [DTCs]) demonstrate microcontroller CAN fault handling, while *Gautham et al.* (`arXiv:1812.03377`) built a cyber/safety monitor on STM32F407 using an external Field-Programmable Gate Array (FPGA) and Raspberry Pi crossbar switch. None of them perform 3-way cyber-vs-physical CAN disambiguation or keep control alive with an analytical virtual sensor.
* **Recent 2025–2026 CAN IDSs lack closed-loop ECU recovery:** Papers such as `IDS_XGB` (Ayat et al., 2026, Springer) and `MKF-ADS` (Cheng et al., 2025, IEEE TVT) run on Raspberry Pi (150 MB RAM) or Jetson Xavier GPUs and stop at alerts; `Abboush et al.` (2025, Nature *Scientific Reports*) diagnose physical accelerator pedal and engine speed faults offline after Hardware-in-the-Loop (HIL) testing with no cyber attacks or recovery.

**What exactly we are adding:**
We unify **digital-only 3-way disambiguation** (`Normal` vs. `Physical Sensor Fault` vs. `CAN Spoofing/DoS`) **directly inside bare-metal/Real-Time Operating System (RTOS) STM32/ESP32 firmware** (zero FPGA, Raspberry Pi, or analog voltage ADC) with **cause-specific closed-loop autonomous recovery** driven by a lightweight analytical virtual sensor (observer) and counter-based debounce hysteresis, measuring **avoided permanent lockouts** and **sub-Fault-Tolerant Time Interval (FTTI) recovery latency**.

### 3. Our One-Sentence Claim (Interview Version)
> *"Unlike 2025–2026 automotive fault papers that either run offline on high-RAM computers or treat every CAN anomaly identically and lock down the ECU, our system runs a lightweight physics-and-timing disambiguator directly on an STM32/ESP32 microcontroller to separate physical sensor failures from CAN spoofing or DoS attacks in real time—and autonomously recovers each cause differently using an observer-based virtual sensor within a bounded Fault-Tolerant Time Interval."*

### 4. What We Must NOT Claim
To survive skeptical reviewers and technical interviews, every team member must avoid these false or exaggerated claims:
1. **Do NOT claim** *"we invented cyber-vs-physical fault classification"* (Das/Rathore 2026 and Zanoon 2026 already published that concept in other network domains).
2. **Do NOT claim** *"we invented virtual sensors, Luenberger/Kalman observers, or limp-home mode"* (standard control theory and automotive engineering).
3. **Do NOT claim** *"we are the first to put TinyML or CAN Bus-Off safe states on STM32/ESP32"* (public GitHub repos like `imtuaz/can-gesture-network` already do that).
4. **Do NOT claim** *"our software fixes all stealthy spoofing attacks"* — as explained in `algorithms.md`, a perfectly crafted slow-ramp spoof that obeys plant physics *and* mimics exact CAN arrival timing/alive counters cannot be cleanly separated from slow sensor drift without extra physical channels or cryptography; we document this boundary honestly.
5. **Do NOT cite** arbitrary target latency or accuracy numbers as achieved facts until measured on our own bench logs. All budget targets below are marked `[Design Target]`.

---

## PART 2 — System Architecture

### 1. System Block Diagram
The full system architecture diagram is maintained in [block_diagram.mermaid](file:///c:/Users/mahad/Downloads/Systolic%20Array/block_diagram.mermaid) and rendered below:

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

### 2. Hardware Plan (With Simpler & Simulation-Only Fallbacks)

#### Primary Mixed-Board Hardware Plan (Recommended for Resume Breadth: STM32 + ESP32)
| Hardware Role | Recommended Board | CAN Peripheral & Transceiver | Physical I/O | Why This Board? |
| :--- | :--- | :--- | :--- | :--- |
| **Sensor + Plant Interface Node (`Node A`)** | **ESP32 DevKit v1** (`ESP-IDF` / Arduino TWAI driver) | Built-in Two-Wire Automotive Interface (**TWAI**, CAN 2.0B) + **SN65HVD230** (3.3 V) | Potentiometer (throttle pedal `APP`, ADC) + optical/Hall speed encoder from DC motor (or Simulink-over-UART plant feed); UART/button physical fault injector | Cheap, native 3.3 V TWAI controller, dual cores allow clean sensor reading + CAN TX. |
| **Main Control & Diagnostic ECU (`Node B`)** | **STM32F446RE Nucleo** or **STM32F407 / STM32G431** (`STM32CubeIDE`, HAL + CMSIS) | Built-in **bxCAN** or **FDCAN** + **SN65HVD230** (3.3 V) + external 8 MHz HSE crystal | Pulse-Width Modulation (**PWM**) output to L298N/TB6612FNG DC motor driver; GPIO debug pin for oscilloscope timing; USB-UART (`115200`/`921600` baud) to PC | Matches real automotive Cortex-M4 ECUs (`bxCAN`, hardware acceptance filters, deterministic timer interrupts, hardware Auto-Bus-Off Management [ABOM]). |
| **Attacker & Stress Node (`Node C`)** | **ESP32 DevKit v1** (or second STM32F4) | Built-in **TWAI** + **SN65HVD230** (3.3 V) | USB-Serial command terminal from PC to trigger DoS flood (`0x000`), ID `0x110` spoofing, replay burst, or slow-ramp spoofing | Completely isolated physical node on the same CAN bus wire, proving real bus arbitration and Bus-Off behavior. |
| **Physical Plant Actuator** | **12 V / 6 V Geared DC Motor + Quadrature/Hall Encoder + L298N/TB6612 Driver** | Driven by `Node B` PWM, sensed by `Node A` encoder | Common ground shared carefully between motor driver logic and MCUs | Closed-loop mechanical inertia gives realistic observer dynamics ($\tau_m \approx 0.1\text{–}0.3\text{ s}$) instead of fake LED blinking. |

> **Critical Wiring Rules (3.3 V Safety & Bus Integrity):**
> 1. Use **SN65HVD230** (3.3 V native) transceivers—do **not** wire 5 V `MCP2551`/`TJA1050` TX/RX pins straight into 3.3 V ESP32 GPIOs without level shifting. If you only have `TJA1050` or `MCP2515` modules, power `VCC` at 5 V and put a resistor divider or level shifter on `RXD/MISO`.
> 2. Connect all three transceivers' `CANH` lines together and `CANL` lines together (twisted pair if >20 cm), plus a shared signal `GND`.
> 3. Place **two `120 Ω` termination resistors** at the two physical ends of the CAN bus (`60 Ω` measured between `CANH` and `CANL` with power off).
> 4. On **STM32**, configure CAN timing from the **external crystal oscillator (HSE)**, not the internal RC oscillator (HSI), so clock drift does not cause spurious Bus-Off errors at `500 kbps` (`87.5%` sample point).

#### Simpler 4th-Semester Alternative (Uniform Hardware)
* **If STM32 CAN bring-up stalls by Week 3:** Run **3× identical ESP32 DevKit boards + 3× SN65HVD230 transceivers** using ESP-IDF's `driver/twai.h`. You keep 100% of the architecture (3 physical nodes, 500 kbps CAN, Core 0 for CAN RX/TX, Core 1 for Observer + ML + Recovery) with one unified toolchain, eliminating cross-IDE friction while still delivering dual-core embedded bare-RTOS execution. *(Recommendation: Try STM32 as Main ECU first for embedded resume value; switch Main ECU to ESP32 #2 at Week 3 if `bxCAN` cube configuration blocks progress.)*

#### Cheaper Simulation-Only Fallback (If No Boards Arrive)
* **Level 1 (Software HIL-Lite):** Run the exact **same C source code** (`observer.c`, `features.c`, `classifier.c`, `recovery_fsm.c`) compiled with `gcc` / MinGW on your laptop fed by Python `vcan` (Linux SocketCAN) or a Python in-process CAN bus queue (`SimBus`) reading Simulink CSV exports. Only `hal_can.c` and `hal_pwm.c` swap between PC and STM32/ESP32!
* **Level 2 (Circuit/Firmware Sim):** Use Wokwi (ESP32) or STM32Cube simulator + Python virtual UART bridge to verify firmware timing logic before boards arrive.

---

### 3. Software Layers and Shared Repository Structure

#### Five-Layer ECU Software Architecture (Main ECU — `Node B`)
1. **Layer 1 — Board Support & Hardware Drivers (`bsp/`):** `bxCAN`/`TWAI` driver (`500 kbps`), `10 ms` hardware timer interrupt, PWM motor output driver, UART DMA/non-blocking ring-buffer TX, GPIO timing probe (`D_PROBE` toggles high during diagnostic compute).
2. **Layer 2 — CAN Framing, Timing & Integrity (`net/`):** Non-blocking RX ring buffer recording microsecond arrival timestamp (`rx_ts_us`), `TEC`/`REC` error-counter polling, Auto-Bus-Off recovery handler, and optional End-to-End (`E2E`) 4-bit alive counter + CRC-8 validation.
3. **Layer 3 — Estimation & Feature Extraction (`diag_core/`):** Fixed-step **Luenberger Observer** (`observer_step()`) computing estimated speed $\hat{\omega}(k)$, residual generator $r(k) = \omega_{\text{CAN}}(k) - \hat{\omega}(k)$, residual rate $\dot{r}(k)$, and sliding-window CAN inter-arrival statistics ($\Delta t$, jitter, frame burst count).
4. **Layer 4 — Cause-Aware Classifier & Debounce (`ml_decision/`):** Baseline rule table and compact C decision tree (via `emlearn`) or INT8 MLP outputting `{0: NORMAL, 1: PHYSICAL_FAULT, 2: CAN_ATTACK}`, smoothed by AUTOSAR-DEM-inspired up/down hysteresis counters.
5. **Layer 5 — Recovery Manager & Telemetry (`safety/`):** 6-state deterministic FSM (`NORMAL`, `SUSPECT`, `SENSOR_FAULT`, `SPOOFING`, `LIMP_HOME`, `RECOVERED`), virtual-sensor signal multiplexer, PWM clamp/derating logic, and post-loop UART CSV telemetry emitter.

#### Shared Git Repository Layout
```text
ecu-cause-aware-recovery/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── block_diagram.mermaid
│   ├── interfaces.md
│   ├── algorithms.md
│   ├── evaluation_plan.md
│   ├── team_workstreams.md
│   ├── teammate_briefing.md
│   └── glossary.md
├── sim/                          # Workstream A: Simulink plant, fault/attack injectors, datasets
│   ├── plant_motor_model.slx
│   ├── inject_faults_attacks.py
│   ├── sim_bus_runner.py         # Pure-Python closed-loop fallback simulator
│   └── data/                     # Generated & HCRL-derived CSV traces
├── ml/                           # Workstream B: Python observer tuning, training, C codegen
│   ├── train_observer.py
│   ├── extract_features.py
│   ├── train_classifier.py       # Rule baseline + DecisionTree + TFLite INT8 MLP
│   ├── export_c_model.py         # Generates core_c/include/model_weights.h
│   └── eval_metrics.py
├── core_c/                       # Shared platform-independent C (runs on PC, STM32, AND ESP32!)
│   ├── include/
│   │   ├── ecu_diag_if.h         # Frozen interface contract (Workstreams B <-> C)
│   │   ├── observer.h
│   │   ├── features.h
│   │   ├── classifier.h
│   │   ├── recovery_fsm.h
│   │   └── model_weights.h
│   ├── src/
│   │   ├── observer.c
│   │   ├── features.c
│   │   ├── classifier.c
│   │   └── recovery_fsm.c
│   └── tests/                    # Host unit tests compiled with gcc (no board needed)
│       └── test_core_pipeline.c
├── firmware/                     # Workstream C: Hardware MCU projects
│   ├── nodeA_sensor_esp32/       # ESP-IDF/Arduino TWAI sensor + physical fault injector
│   ├── nodeB_ecu_stm32/          # STM32CubeIDE main ECU wrapping core_c/
│   ├── nodeB_ecu_esp32_alt/      # Simpler fallback if using 3x ESP32
│   └── nodeC_attacker_esp32/     # ESP32 CAN DoS / Spoof / Replay injector
└── tools/
    ├── uart_logger.py            # Captures Node B telemetry CSV + live plots
    └── run_bench_suite.py        # Automates fault scenarios via Node A/C serial commands
```

---

### 4. Data Flow for One Control Cycle & Timing Budget
The control and diagnostic loop executes deterministically every **`10.0 ms` (`100 Hz`)** on `Node B`. Incoming CAN frames are timestamped immediately inside the `CAN RX` interrupt (`ISR`) and drained safely at the start of each `10 ms` tick (with critical checks bounded inside an overall **`20 ms` Fault-Tolerant Time Interval (`FTTI`)** target `[Design Target — unverified until measured with GPIO/oscilloscope]`).

| Step | Stage | Action Performed in One `10 ms` Cycle | Target Time Budget |
| :---: | :--- | :--- | :---: |
| **1** | **CAN RX Interrupt (Async)** | Hardware filter accepts `0x100`, `0x110`, `0x200`; stores payload + `micros()` timestamp in ring buffer; updates `rx_count` and `dt_us`. | `< 0.03 ms` / frame |
| **2** | **Drain & Decode** | Unpack latest pedal reference $r_{\text{APP}}(k)$ (`0x100`) and CAN sensor speed $\omega_{\text{CAN}}(k)$ (`0x110`); verify alive counter, CRC-8, and timeout age. | `0.08 ms` |
| **3** | **Virtual Sensor Update** | Run discrete Luenberger observer `observer_step(u(k-1), omega_trusted(k-1))` to predict current speed $\hat{\omega}(k)$. | `0.05 ms` |
| **4** | **Residual & Feature Build** | Compute residual $r(k) = \omega_{\text{CAN}}(k) - \hat{\omega}(k)$, derivative $\dot{r}(k)$, sliding window stats (inter-arrival $\Delta t$, jitter, burst ratio, CRC/alive error rate). | `0.15 ms` |
| **5** | **3-Way Classification** | Run exported fixed-depth C Decision Tree (`emlearn`) or INT8 MLP to get `raw_pred` (`NORMAL`, `PHYSICAL_FAULT`, `CAN_ATTACK`). | `0.05–0.80 ms` |
| **6** | **Debounce & Recovery FSM** | Update up/down fault & attack confidence counters; execute state transition (`Normal` $\rightarrow$ `Suspect` $\rightarrow$ `Spoofing Mode` / `Sensor Fault Mode` / `Limp Home` / `Recovered`). | `0.05 ms` |
| **7** | **Actuation (`PID` + Clamp)** | Compute PWM command $u(k)$ from selected feedback ($\omega_{\text{CAN}}$ if `NORMAL`, $\hat{\omega}$ if `SPOOFING`/`SENSOR_FAULT`), apply torque/speed cap if `LIMP_HOME`. | `0.10 ms` |
| **8** | **Non-Blocking UART Telemetry** | Enqueue compact 1-line CSV packet into DMA/TX ring buffer (never `printf` synchronously before actuation!). | `< 0.20 ms` enqueue |
| **Total** | **Total Active MCU Compute** | **Total active CPU time inside a `10.0 ms` cycle (`< 15%` CPU load target).** | **`~0.7–1.4 ms` / `10 ms`** |

*(Warning learned from `imtuaz/can-gesture-network`: never run blocking `printf` over UART inside the control/CAN critical path, because a 60-byte UART string at `115200 baud` stalls execution for `~5.2 ms` and breaks deterministic timing! Use non-blocking DMA or log after actuation at `921600 baud`.)*

---

### 5. Recovery Manager State Machine
To ensure noisy single-frame misclassifications do not slap the motor into fail-safe mode mid-drive, the Recovery Manager wraps raw classifier predictions inside an **AUTOSAR Diagnostic Event Manager (DEM)-inspired debounce filter** before switching operational modes.

```mermaid
stateDiagram-v2
    [*] --> NORMAL
    NORMAL --> SUSPECT : "raw_pred != NORMAL OR dt_violation OR crc_err"
    SUSPECT --> NORMAL : "N_clear consecutive NORMAL ticks (cnt == 0)"
    SUSPECT --> SENSOR_FAULT : "fault_cnt >= T_fault (Physical Fault confirmed)"
    SUSPECT --> SPOOFING_MODE : "spoof_cnt >= T_spoof OR DoS bus_flood / Bus-Off"
    SENSOR_FAULT --> LIMP_HOME : "Immediate or after T_limp_confirm (1 tick) - Cap PWM <= 40%"
    SPOOFING_MODE --> NORMAL : "Quarantine timeout expired AND N_clean clean frames"
    SPOOFING_MODE --> RECOVERED : "Attack stops & K_ok valid frames + low residual"
    LIMP_HOME --> RECOVERED : "Physical fault cleared & |r(k)| < eps_ok for K_ok ticks"
    RECOVERED --> NORMAL : "Hold-stable timer complete (100 ticks / 1 s)"
    RECOVERED --> SUSPECT : "New anomaly detected"
```

#### Exact State Behaviors, Transitions & Debounce Rules
| State | Control Signal Source | Actuator Limit | CAN Behavior | Transition Out Conditions |
| :--- | :--- | :--- | :--- | :--- |
| **`NORMAL`** | Physical CAN reading $\omega_{\text{CAN}}(k)$ | `100%` PWM cap | Accept `0x110`, emit heartbeat `0x200` every `20 ms`. | If any tick yields `raw_pred != NORMAL`, timeout `> 25 ms`, or burst `> 2` frames/10 ms $\rightarrow$ enter **`SUSPECT`**, increment `suspect_cnt` (`+2`). |
| **`SUSPECT`** | Hold last clean value / weighted blend `(0.5 * y_CAN + 0.5 * y_hat)` | `100%` PWM cap (prevent sudden jerk) | Log frames; increment `fault_cnt` (`+2`/`-1`) if `PHYSICAL_FAULT`, `spoof_cnt` (`+3`/`-1`) if `CAN_ATTACK`, or `bus_err_cnt` if DoS/Bus-Off. | • All counters decay to `0` $\rightarrow$ **`NORMAL`**.<br>• `fault_cnt >= T_fault` (e.g., `6` = 3 ticks = `30 ms` or tuned threshold) $\rightarrow$ **`SENSOR_FAULT`**.<br>• `spoof_cnt >= T_spoof` (e.g., `4` = 2 ticks = `20 ms`) OR DoS flood/Bus-Off $\rightarrow$ **`SPOOFING_MODE`**. |
| **`SENSOR_FAULT`** | Switch feedback to Virtual Sensor $\hat{\omega}(k)$ | Ramp down smoothly (`ramp_rate` max `-10%/10ms`) | Set DTC `P0500-PHYS`; do *not* drop CAN bus; keep `0x200` status active. | Immediately transitions on next tick (or after `2` confirm ticks) to **`LIMP_HOME`** for bounded safe driving. |
| **`SPOOFING_MODE`** | **Virtual Sensor $\hat{\omega}(k)$** (observer runs open-loop on trusted pedal $u(k)$ + last trusted state) | `80%`–`100%` safe cap (vehicle stays drivable! No permanent lockout) | **Quarantine `0x110`**: reject corrupted frames from control loop, drain/reset RX FIFO on DoS, run Bus-Off recovery (`twai_initiate_recovery()` / STM32 `ABOM`) if TEC > 255, log `U0100-SPOOF`. | If suspicious frames vanish (`dt_us` normal, alive/CRC valid, and residual $\| \omega_{\text{CAN}} - \hat{\omega} \| < \epsilon_{\text{ok}}$) for `K_ok = 30` consecutive ticks (`300 ms`) $\rightarrow$ **`RECOVERED`**. |
| **`LIMP_HOME`** | **Virtual Sensor $\hat{\omega}(k)$** | **Hard Clamp `PWM <= 40%` (Limp-Home Speed Cap)** | Broadcast `fsm_state = LIMP_HOME` on `0x200`, hold DTC `P0500-PHYS` for technician service. | Only if physical fault clears (`\|r(k)\| < eps_ok` and physical signal no longer stuck/noisy for `K_ok = 50` ticks = `500 ms`) $\rightarrow$ **`RECOVERED`** (or optionally latch until manual reset if configured for strict ISO-style safety). |
| **`RECOVERED`** | Smooth linear crossfade from $\hat{\omega}(k) \rightarrow \omega_{\text{CAN}}(k)$ over `20` ticks (`200 ms`) | Gradually lift PWM clamp back to `100%` | Emit `fsm_state = RECOVERED`, mark DTC historical/healed. | Hold `1.0 s` (`100` clean ticks) $\rightarrow$ **`NORMAL`**; if anomaly recurs during crossfade $\rightarrow$ **`SUSPECT`**. |

> **Why Two Different Recovery Actions?**
> * In **`SPOOFING_MODE`**, your physical motor and encoder are actually fine—only the CAN wire is being lied to. Quarantining bad CAN frames and trusting your local virtual sensor lets the ECU **avoid permanent failsafe lockout** while retaining near-normal control (`80%–100%`).
> * In **`SENSOR_FAULT` $\rightarrow$ `LIMP_HOME`**, the hardware sensor itself has broken (open wire, drift, stuck ADC), so trusting CAN timing isn't enough—without closed-loop feedback correction, an open-loop virtual sensor can drift over long drives. Therefore the ECU clamps output to a safe **`<= 40%` Limp-Home ceiling** and raises a physical maintenance DTC.

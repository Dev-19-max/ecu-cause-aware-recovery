# Teammate Briefing & Onboarding Guide (`teammate_briefing.md`)

---

## 1. Read This First (1-Page Project Summary)

Welcome to the project! If you haven't been in any earlier discussions, here is everything you need to know in two minutes:

**What are we building?**
We are building an **Intelligent Electronic Control Unit (ECU) Fault Diagnosis and Autonomous Recovery System** on real microcontrollers (**STM32** and **ESP32**) wired over a **`500 kbps` Controller Area Network (CAN) bus**.

**Why does it matter?**
In a real car, sensors (like wheel speed or throttle position) send readings to the main control computer (ECU) over the CAN bus. Standard CAN has **zero encryption or authentication**, so an attacker can inject fake sensor messages ("spoofing") or flood the bus (Denial of Service, **DoS**). Meanwhile, real physical sensors also fail (broken wires, calibration drift, stuck readings).
* If an ECU blindly trusts the bad number, the motor/car goes out of control.
* If an ECU immediately hits emergency shutdown ("fail-safe lockout") on *any* anomaly, then a simple cyber spoofing attack paralyzes a completely healthy car—a real flaw explicitly warned about in recent 2026 automotive research (*Ayat et al., 2026*).
* And almost all recent research papers (2025–2026) either run heavy AI offline on 150 MB+ computers (Raspberry Pi / Jetson) or stop at printing an alert without fixing control.

**What makes our project special?**
Instead of buying extra analog hardware (like voltage-fingerprinting ADCs) or running on a Raspberry Pi, our Main ECU runs **directly on a bare microcontroller** and performs **three jobs every `10 milliseconds`**:
1. Runs a **Virtual Sensor** (a lightweight physics math model called a *Luenberger observer*) predicting what speed the motor *should* be running at given the current throttle command.
2. Checks both the **physics error (residual)** *and* **CAN message timing/counters** to classify the situation into **3 causes**:
   * **Normal** $\rightarrow$ Drive motor normally (`100%` power).
   * **Physical Sensor Fault** (CAN timing looks healthy, physics reading drifted/stuck/noisy) $\rightarrow$ Switch feedback to the Virtual Sensor and drop safely into **Limp-Home Mode** (`<= 40%` power cap).
   * **CAN Spoofing / DoS Attack** (extra/jittery/flooded frames + physics mismatch) $\rightarrow$ **Quarantine** the suspicious CAN frames and keep driving smoothly using the Virtual Sensor (`85%–100%` power—**zero permanent lockout!**).

**Who owns what?**
* **Workstream A (Simulation & Faults):** Models the motor in MATLAB/Simulink, injects faults & attacks, generates `trace_v1.csv` datasets, owns automated bench test scripts.
* **Workstream B (Observer & ML):** Calibrates the virtual sensor, designs the 7 lightweight features, trains the small classifier (`emlearn` Decision Tree + rule baseline), writes `core_c/` math in clean C99.
* **Workstream C (Firmware & Hardware):** Wires the 3-node CAN bench (`ESP32` Sensor, `STM32` or `ESP32` Main ECU, `ESP32` Attacker + DC motor), implements the 6-state Recovery Manager & Bus-Off handling, and records all bench benchmarks.

**Where to read next:** [architecture.md](file:///c:/Users/mahad/Downloads/Systolic%20Array/architecture.md) (system design) $\rightarrow$ [interfaces.md](file:///c:/Users/mahad/Downloads/Systolic%20Array/interfaces.md) (CAN IDs & C structs) $\rightarrow$ [team_workstreams.md](file:///c:/Users/mahad/Downloads/Systolic%20Array/team_workstreams.md) (your exact weekly tasks).

---

## 2. Practical Setup Checklist

### A. Software & Compilers
* **Git** + GitHub account access to the shared repo.
* **Python 3.10+** (`venv` recommended):
  ```bash
  pip install numpy pandas scikit-learn emlearn matplotlib pyserial
  ```
  *(Optional for Week 7 neural ablation only: `pip install tensorflow` + `tflite-micro`)*
* **C Compiler on Laptop (Required by ALL 3 teammates to run `core_c` unit tests without boards):**
  * Windows: Install **MSYS2 / MinGW-w64 (`gcc`)** or WSL Ubuntu (`sudo apt install build-essential`). Verify `gcc --version`.
* **MATLAB & Simulink** (R2022b+ or whatever campus license is installed — Workstream A primary, B helpful).
* **Microcontroller Toolchains (Workstream C + shared flashing):**
  * **STM32:** Install **STM32CubeIDE** (includes STM32CubeMX, `arm-none-eabi-gcc`, and ST-Link debugger).
  * **ESP32:** Install **VS Code + ESP-IDF v5.x extension** (recommended for clean `driver/twai.h` access) OR **Arduino IDE 2.x** with official Espressif `esp32` board package (`driver/twai.h` is built in).

### B. Bill of Materials & Pre-Power Bench Check
* **Boards:** 2× ESP32 DevKit v1 + 1× STM32F446RE Nucleo *(or 3× ESP32 DevKit v1 if using uniform fallback)*.
* **Transceivers:** **5× `SN65HVD230` (3.3 V CAN transceiver boards)** — order 2 extra spares!
* **Bus Termination:** **4× `120 Ω` resistors** (use 2 on bus ends; measure **`~60 Ω`** across `CANH`–`CANL` with multimeter *before* powering boards!).
* **Plant:** 1× 6V/12V Geared DC Motor with Hall/quadrature encoder + 1× `L298N` or `TB6612FNG` driver + 1× `10 kΩ` potentiometer + bench 6V–12V supply.
* **Board Flashing Test (Day 1 Sanity Check):**
  1. Flash STM32 blink + UART `"Hello"` via ST-Link (`115200 8N1`).
  2. Flash ESP32 TWAI self-test (`TWAI_MODE_NO_ACK` loopback) via USB-CP2102/CH340.

### C. Shared Git Workflow Rules
1. Never push untested firmware straight to `main`.
2. Use feature branches per workstream: `ws-a/...`, `ws-b/...`, `ws-c/...`.
3. **Golden Rule for `core_c/`:** Any pull request modifying `core_c/` must first pass:
   ```bash
   gcc -Wall -Wextra -Werror core_c/src/*.c core_c/tests/test_core_pipeline.c -lm -o test_core && ./test_core
   ```
4. Never commit large binary logs (>10 MB) or IDE build folders (`build/`, `Debug/`)—put `.csv` bench logs under `sim/data/` only if `< 5 MB` or store compressed samples.

---

## 3. Ten Reviewer & Interviewer Questions (With Honest Answers)

**Q1. *"Isn't distinguishing cyber attacks from sensor faults already solved in literature?"***
> **Honest Answer:** Yes, in *other* network settings and offline pipelines—for example, Das et al. (IEEE CCNC 2026) separate sensor faults from V2X Basic Safety Message attacks offline, and Zanoon et al. (2026) separate attacks from sensor faults on `TON_IoT` IP/DNS traffic. What wasn't done in our 10-source review was combining **digital-only CAN bus + analytical virtual-sensor disambiguation** with **cause-specific autonomous actuator recovery directly on bare STM32/ESP32 microcontrollers**.

**Q2. *"What about GitHub projects like `imtuaz/can-gesture-network` that already run TinyML + Safe State + UDS on ESP32 + STM32?"***
> **Honest Answer:** We audited that repo explicitly in `novelty_check.md`. It is great dual-MCU CAN firmware for E2E CRC/timeout safe-state transitions, but it does **not** run CAN spoofing/DoS intrusion classification, does **not** separate physical sensor faults from cyber attacks, and has **no** analytical virtual sensor to keep the actuator running instead of dropping to `SAFE` (LED off).

**Q3. *"Why didn't you just run XGBoost on a Raspberry Pi like `IDS_XGB` (Ayat et al., 2026)?"***
> **Honest Answer:** `IDS_XGB` needs ~150 MB of RAM on a Raspberry Pi Linux OS just to update a Tkinter alert screen—and the authors themselves admit in Section 6.1 that legacy ECUs still risk confusing bus anomalies with wiring shorts and entering permanent lockout. Our detector and virtual sensor fit inside tens of kilobytes of SRAM right inside the control MCU with deterministic `10 ms` real-time recovery.

**Q4. *"Why not use analog CAN voltage fingerprinting like `CAN-LOC` (IEEE TIFS 2023) to catch spoofing?"***
> **Honest Answer:** Voltage fingerprinting requires dedicated high-speed ADC sampling of CAN differential transients and extra analog calibration per harness. Even more importantly, if a sensor *hardware failure* occurs before a legitimate ECU transmits, the ECU's voltage fingerprint still looks 100% authentic! Our physics residual + digital CAN timing approach detects both physical faults and bus injections without any extra analog hardware.

**Q5. *"Why use a Luenberger observer instead of a Kalman filter or an LSTM digital twin?"***
> **Honest Answer:** For a single mechanical speed state on an STM32/ESP32 running at `100 Hz`, a fixed-gain Luenberger observer costs `< 20 µs` (`3` multiplications, `2` additions), never suffers covariance matrix blowup during open-loop isolation, and is trivial to tune from a single motor step test. We explicitly recommend it over a heavier filter for a 10–12 week 4th-semester schedule.

**Q6. *"What if an attacker knocks out the real sensor node completely (`Bus-Off`) and injects a slow, physically plausible ramp spoof at exact `10 ms` spacing?"***
> **Honest Answer:** That is our documented failure boundary (`Scenario S9`). Without analog voltage fingerprinting or cryptographic MACs, a silenced sensor + exact `10 ms` slow-ramp spoof mimics slow physical sensor drift digitally. However, two safety nets still protect the vehicle: (1) Bus-Off / TEC spikes on the wire expose aggressive node takeovers, and (2) even if mislabeled as `SENSOR_FAULT`, the ECU **still isolates the compromised CAN signal and transitions safely onto the virtual sensor in `LIMP_HOME`** rather than accelerating out of control.

**Q7. *"Won't a sudden mechanical load (like driving uphill or grabbing the motor shaft) fool the physics residual into thinking a sensor broke?"***
> **Honest Answer:** A sudden unmodeled load torque does create a transient residual $r(k)$ while CAN timing stays healthy. That is why we enforce (a) our `SUSPECT` debounce counter (`30 ms` verification before switching modes) so brief transients decay back to `NORMAL`, (b) conservative residual thresholds, and (c) optional motor-current sensing (`motor_curr_ma` in `0x110`) if available on the driver board.

**Q8. *"ML classifiers always have false alarms (2%–10% FPR in the papers you read). Won't that make your motor stutter nonstop?"***
> **Honest Answer:** Yes—if you wire a raw classifier straight to an actuator. That is why our Recovery Manager puts an AUTOSAR-DEM-style **up/down hysteresis debounce counter** between the classifier and mode switching (`+2` / `+3` on anomaly, `-1` on normal), and uses a smooth `200 ms` linear crossfade in `RECOVERED` when handing control back to the physical sensor.

**Q9. *"If the CAN value is spoofed to `2800 RPM`, doesn't that corrupt your virtual sensor too?"***
> **Honest Answer:** Not if we gate the observer gain! The instant the ECU enters `SUSPECT`, `SPOOFING_MODE`, or `SENSOR_FAULT`, we set the observer feedback gain $L_{\text{eff}} = 0$. The virtual sensor disconnects from $\omega_{\text{CAN}}$ and integrates purely from our trusted local throttle/PWM output $u(k)$, keeping $\hat{\omega}(k)$ completely uncorrupted.

**Q10. *"Why use a small Decision Tree (`emlearn`) instead of an LSTM or Transformer?"***
> **Honest Answer:** A Transformer or Bi-LSTM (`P2`, `P3`, `P6`) needs hundreds of KB to gigabytes of RAM or GPUs, and takes milliseconds per inference. Our `emlearn` C Decision Tree uses `< 4 KB` Flash, `< 25 µs` runtime, requires zero heap allocation, and every branch rule (`if dt_norm_err > 0.35 && residual > 150...`) can be inspected and formally defended in a safety audit.

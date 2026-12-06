# Team Workstreams & 12-Week Execution Plan (`team_workstreams.md`)

This guide splits the project into **3 parallel workstreams** for a **3-student, 4th-semester ECE team** over **10–12 weeks**, using the shared repository structure and frozen interface contracts defined in [interfaces.md](file:///c:/Users/mahad/Downloads/Systolic%20Array/interfaces.md).

---

## 1. Workstream Breakdown

### Workstream A — Fault & Attack Injection, Simulation & Data Collection
* **Goal:** Build a physically accurate motor/throttle plant simulator (`MATLAB/Simulink` + `Python`), implement reproducible physical sensor faults (`S2`–`S5`) and CAN cyber attacks (`S6`–`S10`), generate labeled training/testing CSV datasets (`trace_v1.csv`), and own `Node A` (Sensor + Fault Injector) and `Node C` (Attacker) injection scripts.
* **Weekly Deliverables:**
  * **W1–W2:** `sim/plant_motor_model.slx` closed-loop DC motor + step-response exporter matching `trace_v1.csv` schema; examine HCRL Car-Hacking ID/inter-arrival patterns as sanity check.
  * **W3–W4:** `sim/inject_faults_attacks.py` covering all physical faults (stuck, drift, bias, noise, dropout) and cyber attacks (step spoof, replay, DoS, slow ramp, compound fault+attack); `sim/sim_bus_runner.py` pure-Python `SimBus` harness.
  * **W5–W6:** `Node A` (`FAULT ...`) and `Node C` (`ATK ...`) injection firmware handlers/serial scripts; capture real motor step-response data for Workstream B calibration.
  * **W7–W9:** Automated Python test runner (`tools/run_bench_suite.py`) executing 5× repeated trials per scenario `S1`–`S10` and computing confusion matrices & RMSE plots.
  * **W10–W12:** Clean evaluation plots, confusion matrices, and reproducible dataset/script documentation.
* **Inputs Needed from Others:**
  * Initial CAN byte map (`interfaces.md` — Week 1, joint freeze).
  * From **Workstream C** (Week 5): Real DC motor open-loop PWM step CSV (`PWM 0% -> 50% -> 80%`) so Simulink plant matches bench inertia $\tau_m$ and gain $K_m$.
  * From **Workstream B** (Week 6): Final feature definitions (`F1..F7`) to verify simulated CSV logs match on-chip `core_c` math.
* **Outputs Handed Over:**
  * To **Workstream B:** `sim/data/train_hybrid.csv` & `sim/data/test_scenarios.csv` conforming strictly to `trace_v1.csv`; motor plant constants $(\tau_m, K_m, u_{\text{dead}})$.
  * To **Workstream C:** Automated fault/attack UART command scripts (`FAULT ...`, `ATK ...`) and Node A/C injector logic.
* **Tools to Install:** `MATLAB & Simulink` (with Simscape/Control Toolbox optional; plain Simulink blocks suffice), `Python 3.10+`, `numpy`, `pandas`, `matplotlib`, `pyserial`, `gcc` (MinGW-w64 on Windows for compiling `sim_bus_runner` against `core_c`).
* **Done Criteria Checklist:**
  * [ ] Simulink motor response tracks real bench motor within `< 10%` steady-state error.
  * [ ] All 10 test scenarios (`S1`–`S10`, including simultaneous fault+attack) run reproducibly via single Python/CLI script.
  * [ ] Training and held-out test CSVs strictly separate recording sessions (no train/test leakage).
  * [ ] Baselines B1 (static lockout) and B2 (detection-only) evaluated on exact same runs as ours.

---

### Workstream B — Virtual Sensor Observer, Feature Extraction & Classifier
* **Goal:** Design, calibrate, and validate the discrete Luenberger observer, residual/CAN-timing feature extractor, Stage-1 rule baseline, and Stage-2 lightweight C classifier (`emlearn` Decision Tree/Forest + optional INT8 MLP), packaged into hardware-independent `core_c/` C modules with zero dynamic allocation (`malloc`-free).
* **Weekly Deliverables:**
  * **W1–W2:** Co-sign `core_c/include/ecu_diag_if.h` struct contract; write `ml/train_observer.py` skeleton.
  * **W3–W4:** Implement `core_c/src/observer.c` and `core_c/src/features.c` + Stage-1 `classify_rule_baseline()`; pass `gcc` unit tests (`test_core_pipeline.c`) on Workstream A's `train_hybrid.csv`.
  * **W5–W6:** Re-calibrate $(a, b, L)$ on real hardware motor logs; train Stage-2 `DecisionTreeClassifier` / small Random Forest in `scikit-learn`; export static C model via `emlearn` into `model_weights.h`.
  * **W7–W8:** Sweep AUTOSAR-DEM-style debounce up/down thresholds in simulation (`nuisance trips` vs. `TTR`); optionally train INT8 MLP (`TFLite-Micro`) for comparison; verify PC C output matches MCU output bit-for-bit on test vectors.
  * **W9–W12:** Run ablation study (Rule vs. `emlearn` Tree vs. INT8 MLP, feature importance, slow-ramp failure analysis) and freeze `core_c/` release tag.
* **Inputs Needed from Others:**
  * From **Workstream A** (Week 3, Week 5): Synthetic `trace_v1.csv` traces + real bench calibration logs.
  * From **Workstream C** (Week 6): Captured real `Node B` hardware logs (`uart_telemetry.csv`) to refine sim-to-real threshold drift and deadband compensation.
* **Outputs Handed Over:**
  * To **Workstream C:** Self-contained C99 source modules `core_c/include/*.h` and `core_c/src/*.c` compiling cleanly under `arm-none-eabi-gcc` (STM32) and `xtensa-esp32-elf-gcc` (ESP32) with zero external heap dependencies.
  * To **Workstream A:** `core_c` shared library test build for `SimBus` validation.
* **Tools to Install:** `Python 3.10+`, `scikit-learn`, `numpy`, `pandas`, `emlearn`, `matplotlib`, `gcc` / `MinGW-w64`, optional `tensorflow` + `tflite-micro` (only for optional MLP ablation).
* **Done Criteria Checklist:**
  * [ ] `core_c/` compiles with zero warnings under `-Wall -Wextra -Werror` on PC `gcc` and MCU toolchain.
  * [ ] Virtual sensor tracks healthy motor speed within `< 5%` RMSE (`~50–75 RPM`) during `100`–`500 ms` open-loop hold ($L = 0$).
  * [ ] Rule baseline + `emlearn` tree exported to static C; no `malloc` calls; fits inside `< 15 KB` Flash / `< 4 KB` RAM.
  * [ ] PC `test_core_pipeline.c` regression test passes on golden vectors before every firmware merge.

---

### Workstream C — Recovery Manager, CAN Hardware Integration & Live Demo
* **Goal:** Wire the 3-node `500 kbps` CAN hardware testbed (`ESP32 #1` Sensor, `STM32F4` or `ESP32 #2` Main ECU, `ESP32 #3` Attacker + DC Motor/Encoder plant), implement the 6-state Recovery Manager (`core_c/src/recovery_fsm.c`), enforce Bus-Off/FTTI timing budgets, log non-blocking UART CSVs, and run the live hardware demo + Baselines B1/B2 comparisons.
* **Weekly Deliverables:**
  * **W1–W2:** Wire 2 nodes + `SN65HVD230` transceivers + `120 Ω` terminators; pass `500 kbps` ping-pong (`0x100`, `0x110`) check; capture logic-analyzer/UART confirmation. *(Decision Gate: switch `Node B` to `ESP32 #2` if STM32 `bxCAN` fails bring-up by end of Week 3.)*
  * **W3–W4:** Wire DC motor + driver + Hall/quadrature encoder + potentiometer; implement `10 ms` hardware PID control loop on `Node B` receiving speed over CAN; record step-response calibration log for Workstream A/B.
  * **W5–W6:** Implement `core_c/src/recovery_fsm.c` (6 states + debounce counters + smooth crossfade + PWM clamp + CAN Bus-Off recovery); integrate `core_c/` from Workstream B into `Node B` firmware + non-blocking UART logger (`tools/uart_logger.py`).
  * **W7–W8:** Measure execution timing (`compute_us` & `TTR`) via DWT cycle counter / `micros()` / GPIO probe; verify `Node C` `0x000` DoS Bus-Off auto-recovery; test Baselines B1 (lockout) and B2 (detection-only).
  * **W9–W12:** Collect final 5× repeated hardware trials across `S1`–`S10`; clean bench wiring onto perfboard/mount with manual kill switch; record backup demo video + prepare live dashboard demo.
* **Inputs Needed from Others:**
  * From **Workstream B** (Week 4, Week 6): Verified `core_c/` modules (`observer.c`, `features.c`, `classifier.c`, `model_weights.h`).
  * From **Workstream A** (Week 4, Week 6): Exact injection trigger specs (`FAULT ...`, `ATK ...`) and calibrated `(a, b, L)` constants.
* **Outputs Handed Over:**
  * To **Workstream A & B:** Raw bench step-response CSV (`Week 4`), real hardware CAN attack/fault logs (`uart_telemetry.csv`, `Week 6–9`), SRAM/Flash `.map` size numbers, and `TTR`/`compute_us` timing measurements.
* **Tools to Install:** `STM32CubeIDE` + `STM32CubeMX` + `ST-Link` drivers (for STM32 Main ECU), `ESP-IDF v5.x` or `Arduino IDE 2.x` (`esp32` board core with `driver/twai.h`), `PuTTY`/`TeraTerm`, `Python` (`pyserial` + `matplotlib` for `uart_logger.py`), optional USB logic analyzer (`PulseView` / `sigrok`).
* **Done Criteria Checklist:**
  * [ ] Clean `500 kbps` CAN communication across 3 physical nodes with `TEC = 0`, `REC = 0` under `S1`.
  * [ ] Physical motor keeps spinning smoothly under `S6` (`Step Spoof`) and `S8` (`DoS Flood`), proving `0%` false fail-safe lockout vs. Baseline B1.
  * [ ] Physical fault (`S2`/`S5` encoder unplug) transitions smoothly to `<= 40%` `LIMP_HOME` without runaway.
  * [ ] `TTR < FTTI` (`< 40 ms`) and active CPU load `< 25%` measured via hardware timers/GPIO and `.map` linker report.

---

## 2. Combined 12-Week Timeline & Integration Milestones

| Week | Workstream A (Sim & Faults) | Workstream B (Observer & ML) | Workstream C (MCU & Hardware) | Milestone / Gate |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Build motor Simulink plant; freeze CAN schema. | Define `ecu_diag_if.h`; set up Python ML pipeline. | Wire 2 MCUs + `SN65HVD230`; pass `500 kbps` loopback & TX/RX. | Repo live; `interfaces.md` signed off. |
| **2** | Add fault & attack generators in Simulink/Python. | Prototype observer & feature extraction on dummy CSV. | Bring up 3rd node + motor/encoder + PID speed loop over CAN. | **M1 (Week 2): Interfaces Frozen & CAN Ping-Pong Working.** |
| **3** | Export `train_hybrid.csv` (`S1`–`S10`). | Write `observer.c`, `features.c`, Stage-1 Rule Classifier. | Hardware bring-up check *(STM32 `bxCAN` OK or pivot Main ECU to ESP32)*; log motor step response. | Healthy closed-loop motor over CAN; `core_c` passes host `gcc` tests. |
| **4** | Run closed-loop `SimBus` SIL with Workstream B's C code. | Train & evaluate `Rule` vs. `emlearn` Tree on hybrid sim data. | Wire `Node A` physical fault CLI + `Node C` attacker CLI; implement Baseline B1/B2 toggles. | **M2 (Week 4): Full Software-in-the-Loop (SIL) Demo Passing in Python+C.** |
| **5** | Calibrate Simulink model to real motor step logs. | Recalibrate `(a, b, L)` on hardware data; export `model_weights.h`. | Integrate `recovery_fsm.c` + `observer.c` + `features.c` on `Node B`; verify `uart_logger.py`. | Live hardware virtual-sensor tracking verified (`r ≈ 0` on healthy motor). |
| **6** | Design noisy transient & compound stress tests (`S1`, `S9`, `S10`). | Retrain `emlearn` tree with real bench trace calibration; tune debounce `(T_fault, T_spoof)`. | Integrate `emlearn` classifier on `Node B`; optimize non-blocking UART TX (`921600` baud). | First live `Node B` 3-way classification running at `100 Hz`. |
| **7** | Validate `LIMP_HOME` vs. `SPOOFING_MODE` tracking bounds. | Compare Stage-1 Rules vs. `emlearn` Tree vs. optional INT8 MLP; freeze `core_c/`. | Tune Bus-Off recovery (`ABOM` / `TWAI`) + `RECOVERED` crossfade; measure `compute_us` & GPIO `TTR`. | **M3 (Week 7): End-to-End Closed-Loop Recovery Live on Physical Hardware.** |
| **8** | Automate 5× multi-trial Python test suite (`run_bench_suite.py`). | Generate offline ablation figures & confusion matrices. | Run full hardware comparison against Baseline B1 (lockout) & B2 (detection-only). | Complete hardware dataset logged (`5` trials × `10` scenarios × `3` architectures). |
| **9** | Compute final statistical metrics (`Macro-F1`, `FAR`, `TTR`, `RMSE`). | Record final `.map` Flash/SRAM footprint & CPU utilization tables. | Finalize neat wiring, safety power switch, and live Python serial dashboard plots. | Populate all `[TBD]` tables in `evaluation_plan.md`. |
| **10** | Draft Problem, Dataset & Plant Model report sections. | Draft Observer, Features & Classifier report sections. | Record crisp backup video of live fault + spoof injections; test cold-boot robustness. | **M4 (Week 10): Feature & Hardware Freeze (All Results Locked).** |
| **11** | Review numbers & plots for internal consistency. | Prepare interview Q&A cheat sheet + slide diagrams. | Run full live demo rehearsal (include accidental cable-unplug test!). | **Mock Viva / Dress Rehearsal.** |
| **12** | Final report & repo tag `v1.0-capstone`. | Final report & artifact cleanup. | Live capstone demo & presentation. | **Final Capstone Defense.** |

---

## 3. Project Risks & Concrete Fallbacks

| Risk | Likelihood | Early Warning Sign | Immediate Fallback Action |
| :--- | :---: | :--- | :--- |
| **STM32 `bxCAN` clock / filter setup stalls hardware progress** | High | `Node B` stays in `TEC/REC` error passive or misses frames by **end of Week 3**. | **Switch Main ECU (`Node B`) to `ESP32 #2` (`TWAI`)** using identical `core_c/` code. Preserve identical novelty and 3-MCU CAN hardware without losing 2 weeks on CubeMX registers. |
| **Transceivers (`SN65HVD230`) damaged / 5 V `TJA1050` mismatch** | Medium | Bus stays stuck dominant, or ESP32 browns out/resets on bus TX. | Verify `60 Ω` bus resistance, swap spare transceiver (`buy 5× transceivers for 3 nodes!`), use resistor divider if `5 V` `TJA1050` RX pin drives `3.3 V` MCU. |
| **Motor + encoder hardware delays or burns out late** | Medium | Encoder pulses noisy/missing or L298N overheats at Week 4+. | Run **`Node A` in Plant-Simulator Mode**: ESP32 #1 runs the discretized Simulink motor equation in C (receiving Node B's PWM/CAN or UART step input) and sends synthetic `0x110` over the real physical CAN bus to `Node B`! You keep 100% real CAN bus arbitration, DoS, spoofing, and MCU timing. |
| **Total hardware loss (zero working boards)** | Low | Damaged USB ports / missing shipment past Week 5. | Compile `core_c/` as shared `.dll`/`.so` inside `sim/sim_bus_runner.py` (`SimBus`) so all 3-way metrics, recovery curves, and latency estimates complete cleanly in C+Python simulation (marking hardware bench metrics as simulated honestly). |
| **Unmodeled motor deadband / friction causes false `PHYS_BIAS` trips** | High | Clean motor (`S1`) shows `|r| > 150 RPM` at low throttle (`< 20%`). | Measure steady-state `PWM -> RPM` curve at 5 points (`10%, 30%, 50%, 70%, 90%`) in Week 4 and apply deadband offset + piecewise $K_m(u)$ in `observer.c`. |

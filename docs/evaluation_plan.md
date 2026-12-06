# Evaluation Plan (`evaluation_plan.md`)

All claims and resume numbers must come directly from executing this test matrix on our **hardware bench** (or the `SimBus` C fallback if hardware is unavailable). Unmeasured entries remain `[TBD on Bench]` until logged.

---

## 1. Evaluation Metrics (Exact Definitions)

| Metric | Mathematical / Operational Definition | Why It Matters |
| :--- | :--- | :--- |
| **3-Way Detection Accuracy & Macro-F1** | Accuracy and unweighted macro-averaged F1 across `{Normal, Physical_Fault, CAN_Attack}` on held-out bench trials. | Proves balanced performance without hiding rare fault/attack failures behind majority `Normal` frames. |
| **3×3 Confusion Matrix & Cross-Confusion Rate** | Full `3×3` matrix; specifically track $P(\text{Pred}=\text{Attack} \mid \text{True}=\text{PhysFault})$ and $P(\text{Pred}=\text{Fault} \mid \text{True}=\text{Attack})$. | Directly measures whether the ECU confuses physical sensor failures with CAN attacks (the **Ayat et al. 2026 Sec. 6.1** gap). |
| **False Alarm / Nuisance-Trip Rate (FAR)** | Both per-tick raw classifier FPR **and** post-debounce **Nuisance Trips per Minute** during noisy nominal driving (`S1`). | Proves hysteresis filtering keeps normal aggressive driving out of false `LIMP_HOME` or `SPOOFING` trips. |
| **Time to Detect (`TTD`, ms)** | $t_{\text{raw\_detect}} - t_{\text{inject}}$ (first tick flagging anomaly). | Measures algorithm sensitivity. |
| **Time to Recover (`TTR`, ms) vs. `FTTI`** | $t_{\text{recovery\_active}} - t_{\text{inject}}$ (when `RecoveryManager` isolates bad source & activates virtual sensor / clamp). Verified $< \text{FTTI}$ (`20`–`40 ms` target). | Proves real-time safety determinism via GPIO toggle/timestamp logs. |
| **False Fail-Safe Lockout Rate (%)** | Fraction of cyber-attack or transient trials ending in total motor shutdown / permanent zero-PWM lockout. | **Headline metric** directly contrasting our architecture against standard static failsafe ECUs. |
| **Virtual-Sensor Tracking `RMSE` (RPM)** | $\sqrt{\frac{1}{N}\sum (\omega_{\text{true}}(k) - \hat{\omega}(k))^2}$ during active spoofing/fault windows (`S2`–`S10`). | Quantifies how accurately the vehicle maintains speed without real sensor feedback. |
| **MCU Footprint & Load** | `.bss + .data` SRAM (`KB`), `.text` Flash (`KB`), `compute_us` per `10 ms` tick, and CPU utilization (`compute_us / 10000`). | Proves bare-MCU feasibility (`< 50 KB` SRAM, `< 20%` CPU) vs. 150 MB Raspberry Pi baselines. |

---

## 2. Test Scenario Suite (Minimum 5 Repeated Trials per Scenario)

| ID | Scenario Name | Description & Injection Profile | Expected Recovery Behavior |
| :---: | :--- | :--- | :--- |
| **`S1`** | **Noisy Nominal Driving (Stress Test)** | Rapid throttle pedal sweeps (`10% -> 90% -> 20% -> 70%`) + moderate shaft load touch + normal jitter (`±0.5 ms`). | Stay `NORMAL`; `0` nuisance `LIMP_HOME` trips. |
| **`S2`** | **Physical Stuck-At Zero / Max** | `Node A` freezes `0x110` at `0.0 RPM` (or `3000 RPM`) for `4 s`, then clears (`FAULT STUCK 0` $\rightarrow$ `FAULT NONE`). | Classify `PHYSICAL_FAULT` $\rightarrow$ `LIMP_HOME` (`<=40%` PWM via virtual sensor) $\rightarrow$ `RECOVERED`. |
| **`S3`** | **Physical Slow Drift** | `Node A` adds $+25\text{ RPM/s}$ ramp drift for `6 s`. | Classify `PHYSICAL_FAULT` once $|r|$ clears debounce $\rightarrow$ `LIMP_HOME` (no cyber quarantine error). |
| **`S4`** | **Physical Bias Step + Heavy Noise** | `Node A` adds $+500\text{ RPM}$ offset bias, or Gaussian noise $\sigma = 120\text{ RPM}$ for `4 s`. | Classify `PHYSICAL_FAULT` $\rightarrow$ `LIMP_HOME` with smooth virtual sensor tracking. |
| **`S5`** | **Physical Sensor Dropout (Wire Unplug)** | Disconnect encoder wire or halt `Node A` `0x110` TX for `3 s`. | `total_bus_frames <= 2` + timeout $\rightarrow$ `PHYSICAL_FAULT` $\rightarrow$ `LIMP_HOME`. |
| **`S6`** | **CAN Injection / Step Spoofing** | `Node C` injects `0x110 = 2800 RPM` every `5 ms` while `Node A` reads true speed (~`1200 RPM`). | Classify `CAN_ATTACK` $\rightarrow$ `SPOOFING_MODE`: quarantine `0x110`, keep smooth control via $\hat{\omega}$ (`0%` lockout!). |
| **`S7`** | **CAN Replay Attack** | `Node C` replays captured `500 ms` buffer of valid `0x110` frames during a pedal deceleration transient. | Classify `CAN_ATTACK` $\rightarrow$ `SPOOFING_MODE` $\rightarrow$ `RECOVERED` after replay stops. |
| **`S8`** | **CAN DoS Bus Flood (`0x000`)** | `Node C` floods `0x000` every `0.5 ms` for `3 s`, testing bus saturation and Bus-Off recovery. | Classify `CAN_ATTACK` $\rightarrow$ `SPOOFING_MODE`, maintain motor speed via virtual sensor, auto-recover bus without freeze. |
| **`S9`** | **Slow-Ramp Spoofing (Boundary Stress)** | `Node C` injects $+20\text{ RPM/s}$ ramp at `10 ms` interval (`ATK RAMP 20`) both *with* `Node A` active and *with* `Node A` muted. | Evaluate honestly: active `Node A` triggers `CAN_ATTACK` via contention; muted `Node A` may trigger `LIMP_HOME` (still prevents runaway!). |
| **`S10`** | **Simultaneous Fault + Attack** | `Node A` has $+400\text{ RPM}$ bias *and* 2 seconds later `Node C` launches `0x000` DoS or `0x110` step spoof. | System switches safely onto $\hat{\omega}$ and holds bounded speed/safe state throughout overlap without crash. |

---

## 3. Comparison Baselines (Must Run on Exact Same Hardware Traces)

To prove our architecture beats existing patterns cleanly:
1. **Baseline B1 — Static Fail-Safe Lockout ECU:** Mirrors the flaw warned in **Ayat et al. (2026, Sec. 6.1)**—any residual violation (`|r| > 150 RPM`), `CRC-8` miss, or `dt` timeout immediately drops motor PWM to `0%` (`LOCKOUT`) until manual reset. *(Expected comparison: B1 suffers 100% lockout under `S6`–`S8`, whereas our system achieves ~0% false lockout.)*
2. **Baseline B2 — Detection-Only ECU (Standard IDS Behavior):** Runs the exact same detector & raises UART alert flags, **but keeps feeding raw $\omega_{\text{CAN}}$ into the PID loop**. *(Expected comparison: shows dramatic motor speed runaway / oscillation during `S2`–`S7` vs. bounded RMSE with virtual-sensor switching.)*
3. **Baseline B3 — Stage-1 Rule Baseline vs. Stage-2 Embedded ML (`emlearn` Tree / INT8 MLP):** Benchmarks whether the trained TinyML model beats hand-tuned thresholds on compound/noisy scenarios (`S3`, `S4`, `S9`, `S10`) and at what memory/latency cost.

---

## 4. Result Table Templates (Fill Strictly from Measured Bench Logs)

### Table 4.1 — Architecture Comparison Summary
| Architecture / Baseline | 3-Way Macro-F1 (%) | Spoof-vs-Fault Confusion (%) | Nuisance Trips / min (`S1`) | Mean `TTD` (ms) | Mean `TTR` (ms) | False Lockout Rate (%) | Tracking `RMSE` (`S6` Spoof) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **B1: Static Fail-Safe Lockout** | `[TBD]` | `[N/A]` | `[TBD]` | `[TBD]` | `[Lockout]` | `[TBD]` | `[Motor Off]` |
| **B2: Detection-Only IDS** | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[No Recovery]` | `0%` (runaway) | `[TBD]` |
| **Ours (Rule Baseline)** | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| **Ours (`emlearn` C Tree)** | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| **Ours (INT8 MLP — Optional)** | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |

### Table 4.2 — Per-Scenario Breakdown (Proposed System)
| Scenario | Trials ($N$) | Correct Cause (%) | Final Safe State Reached | Mean `TTD` (ms) | Mean `TTR` (ms) | Speed `RMSE` (RPM) | Notes / Failure Cases |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **`S1` Nominal + Transients** | `5` | `[TBD]` | `NORMAL` | `—` | `—` | `[TBD]` | Check max transient $|r|$ |
| **`S2` Stuck-At Fault** | `5` | `[TBD]` | `LIMP_HOME` | `[TBD]` | `[TBD]` | `[TBD]` | |
| **`S3` Slow Drift Fault** | `5` | `[TBD]` | `LIMP_HOME` | `[TBD]` | `[TBD]` | `[TBD]` | |
| **`S4` Bias + Noise** | `5` | `[TBD]` | `LIMP_HOME` | `[TBD]` | `[TBD]` | `[TBD]` | |
| **`S5` Dropout** | `5` | `[TBD]` | `LIMP_HOME` | `[TBD]` | `[TBD]` | `[TBD]` | |
| **`S6` Step Spoofing** | `5` | `[TBD]` | `SPOOFING_MODE` | `[TBD]` | `[TBD]` | `[TBD]` | Motor stays alive! |
| **`S7` Replay Attack** | `5` | `[TBD]` | `SPOOFING_MODE` | `[TBD]` | `[TBD]` | `[TBD]` | |
| **`S8` DoS Flood (`0x000`)** | `5` | `[TBD]` | `SPOOFING_MODE` | `[TBD]` | `[TBD]` | `[TBD]` | Check Bus-Off recovery time |
| **`S9` Slow-Ramp Spoof** | `5` | `[TBD]` | `SPOOFING`/`LIMP` | `[TBD]` | `[TBD]` | `[TBD]` | Document muted-Node-A boundary |
| **`S10` Simultaneous Fault+Attack** | `5` | `[TBD]` | Safe Virtual Sensor | `[TBD]` | `[TBD]` | `[TBD]` | |

### Table 4.3 — Microcontroller Resource Footprint (`Node B`)
| Firmware Build | Target MCU (`Clock`) | Flash Used (`KB`) | SRAM Used (`KB`) | Inference Time (`µs`) | Total `10 ms` Tick (`µs`) | CPU Load (`%`) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Rule Baseline | `[STM32F446RE / ESP32]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| `emlearn` C Tree | `[STM32F446RE / ESP32]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| INT8 MLP (Optional) | `[STM32F446RE / ESP32]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |

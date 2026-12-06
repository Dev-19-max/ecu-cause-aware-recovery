# Algorithms & Control Design (`algorithms.md`)

This document specifies the exact mathematical models, features, classifiers, and recovery rules used across Workstreams A, B, and C. Wherever a simpler alternative fits a 10–12 week 4th-semester ECE timeline better, it is explicitly recommended.

---

## 1. Fault and Attack Injection Models (With Concrete Parameters)

Every anomaly is injected cleanly either inside `sim/inject_faults_attacks.py` (MATLAB/Simulink or Python), inside `Node A` (`FAULT ...` UART CLI for physical faults), or from `Node C` (`ATK ...` UART CLI for bus attacks).

### 1.1 Physical Sensor Faults (Injected at Sensor Stage, Before CAN Transmission)
In physical faults, **Node A's CAN framing remains valid** (`10 ms` nominal spacing, valid `alive_cnt`, valid `CRC-8`), while the reported speed $\omega_{\text{CAN}}(k)$ diverges from true physical motor speed $\omega_{\text{true}}(k)$:

| Fault Subtype | Mathematical Model | Tested Parameter Values | Real-World Meaning |
| :--- | :--- | :--- | :--- |
| **`PHYS_STUCK`** | $\omega_{\text{meas}}(t) = c_{\text{stuck}}$ for $t \ge t_0$ | $c_{\text{stuck}} \in \{0.0, \omega(t_0), 3000.0\}\text{ RPM}$ | Broken Hall wire (0), frozen ADC register, or shorted rail (max). |
| **`PHYS_DRIFT`** | $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + \alpha(t - t_0)$ | $\alpha \in \{\pm 15, \pm 30, \pm 60\}\text{ RPM/s}$ | Thermal sensor bias drift or aging transducer calibration loss. |
| **`PHYS_BIAS`** | $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + b$ | $b \in \{\pm 250, \pm 500, \pm 1000\}\text{ RPM}$ | Gain/offset shift or loose ground reference shift. |
| **`PHYS_NOISE`** | $\omega_{\text{meas}}(t) = \omega_{\text{true}}(t) + \eta_k,\; \eta_k \sim \mathcal{N}(0,\sigma^2)$ | $\sigma \in \{50, 100, 180\}\text{ RPM}$ | Electromagnetic interference (EMI) or loose connector vibration. |
| **`PHYS_DROPOUT`** | `0x110` ceases transmitting or encoder pulses cut out intermittently | Periodic drop of `5`–`50` frames (`50`–`500 ms`) | Open sensor power/wire or loose CAN connector on Node A. |

### 1.2 CAN Bus Cyber Attacks (Injected Externally by `Node C`)
In cyber attacks, `Node A` continues transmitting honest sensor data, while `Node C` contends on the physical CAN bus:

| Attack Subtype | Injection Mechanism | Tested Parameter Values | Resulting Physical + Bus Signature |
| :--- | :--- | :--- | :--- |
| **`CYBER_INJECT` (Step Spoof)** | `Node C` transmits forged `0x110` frames with target $\omega_{\text{spoof}}$ | $\omega_{\text{spoof}} \in \{0, 2800\}\text{ RPM}$; TX period $T_{\text{inj}} \in \{2, 5, 10, 20\}\text{ ms}$ | Interleaved frames (`dt_us < 8 ms`), `burst_50ms > 5`, huge residual derivative $\dot{r}$, `alive_cnt` collisions. |
| **`CYBER_REPLAY`** | `Node C` records valid `0x110` sequence ($500\text{ ms}$) and replays it later | Replay burst period `5` or `10 ms` while pedal `APP` shifts | Old `tx_seq_ms`, `alive_cnt` jumps/repeats, physics mismatch against current pedal command $u(k)$. |
| **`CYBER_DOS` (Bus Flood)** | `Node C` floods highest-priority CAN ID `0x000` | Inter-frame period `0.3`–`1.0 ms` (`>60%–90%` bus occupancy) | Massive `total_bus_frames` spike (`>15`/10 ms), delayed `0x110` arrival (`dt_last_us > 15 ms`), rising `TEC`/`REC` error flags. |
| **`CYBER_SLOW_RAMP` (Adversarial Hard Case)** | `Node C` injects `0x110` ramping $+20\text{ RPM/s}$ from current speed | Ramp $+20\text{ RPM/s}$, $T_{\text{inj}} = 10\text{ ms}$ | Stress-tests separation limits: only bus contention ($\Delta t$ jitter / alive collision) distinguishes it from `PHYS_DRIFT` unless `Node A` was silenced. |

---

## 2. Virtual Sensor Design (Software Observer)

### 2.1 Why a Luenberger Observer (Over a Full Kalman Filter)
* **Design Choice:** A **discrete Luenberger Observer** vs. a **1D Extended/Scalar Kalman Filter (KF)**.
* **Recommendation (4th-Semester Friendly):** **Use the discrete Luenberger Observer.**
  * *Why:* On a single DC-motor speed or longitudinal wheel-speed channel (`1` state), a fixed-gain Luenberger observer needs only **3 floating-point multiplications and 2 additions per `10 ms` tick** (`< 20 µs` on STM32F4 / ESP32), has **zero matrix inversions**, never suffers covariance divergence during open-loop quarantine, and requires tuning only **one observer gain $L$** plus plant constants $(a, b)$.
  * *(Optional extension if time allows in Week 8: swap fixed $L$ with a 1D scalar Kalman gain $K_k$ if sensor noise $\sigma_v$ varies strongly across regimes.)*

### 2.2 Mathematical Formulation & Calibration
Model the DC motor + drivetrain inertia as a first-order linear plant connecting motor PWM command $u(k) \in [0, 100]\%$ to rotational speed $\omega(k)$ (in RPM):
$$\omega(k+1) = a\,\omega(k) + b\,u(k) + d(k)$$
where at sample period $T_s = 0.01\text{ s}$ (`10 ms`), motor time constant $\tau_m$, and steady-state DC gain $K_m$ (e.g., $30\text{ RPM/\%}$):
$$a = e^{-T_s / \tau_m} \approx 1 - \frac{T_s}{\tau_m}, \qquad b = K_m (1 - a)$$

**How to calibrate $(a, b)$ from real hardware in 10 minutes:**
1. Command `u = 0% -> 50%` PWM step on your motor bench (`Node B`) and log `omega_can_rpm` every `10 ms` for `3 seconds`.
2. Measure steady-state speed $\omega_{\text{ss}}$ $\implies K_m = \omega_{\text{ss}} / 50$.
3. Measure time $\tau_m$ where speed reaches $63.2\%$ of $\omega_{\text{ss}}$ $\implies a = e^{-0.01/\tau_m},\; b = K_m(1-a)$.
*(Assumption: Unmodeled Coulomb friction or nonlinear deadband below ~12% PWM may leave ~30–80 RPM static error; subtract PWM deadband `u_eff = max(0, u - u_dead)` or use a 5-point piecewise lookup table for $K_m(u)$.)*

**Observer Update Equation (Crucial Freeze Rule!):**
$$\hat{\omega}(k) = a\,\hat{\omega}(k-1) + b\,u_{\text{eff}}(k-1) + L_{\text{eff}}(k) \cdot \Big(\omega_{\text{CAN}}(k-1) - \hat{\omega}(k-1)\Big)$$

where **innovation gating ($L_{\text{eff}}$)** prevents poisoned measurements from corrupting your virtual sensor:
$$L_{\text{eff}}(k) = \begin{cases} L \in [0.15, 0.35], & \text{if } \texttt{fsm\_state} = \texttt{NORMAL} \text{ and } \texttt{crc\_ok} \text{ and } |r(k-1)| < r_{\text{gate}} \\ 0.0, & \text{if } \texttt{fsm\_state} \in \{\texttt{SUSPECT}, \texttt{SENSOR\_FAULT}, \texttt{SPOOFING}, \texttt{LIMP\_HOME}\} \end{cases}$$

When $L_{\text{eff}} = 0$, the virtual sensor runs cleanly in **model prediction mode** using only trusted actuator commands $u(k-1)$—completely immune to spoofed CAN numbers and broken sensor wires!

---

## 3. Feature Set & What Separates Faults from Attacks

Every `10 ms`, `features.c` computes **`7` lightweight features** (all scalar floats/ints, zero FFTs or large buffers needed):

| # | Feature | Definition | Typical Behavior: `NORMAL` | Typical Behavior: `PHYSICAL_FAULT` | Typical Behavior: `CAN_ATTACK` |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **F1** | `residual_rpm` ($r_k$) | $\omega_{\text{CAN}}(k) - \hat{\omega}(k)$ | Small ($\approx 0 \pm 40\text{ RPM}$) | Nonzero (grows on drift, fixed offset on bias/stuck) | Large jump on step spoof / stale offset on replay |
| **F2** | `residual_rate` ($\dot{r}_k$) | $(r_k - r_{k-1}) / 0.01$ | Bounded noise | Smooth/moderate on drift; brief spike on bias step | Repeated alternating +/- spikes as honest & spoofed frames interleave! |
| **F3** | `residual_abs_ema` | $0.8\,\bar{r}_{k-1} + 0.2\,|r_k|$ | Low ($< 50\text{ RPM}$) | Sustained high during bias/stuck/drift | Sustained or oscillating high |
| **F4** | `dt_norm_err` | $|\Delta t_{\text{last}} - 10{,}000| / 10{,}000$ | $\approx 0.0$ ($\Delta t \in [9.5, 10.5]\text{ ms}$) | **$\approx 0.0$** on stuck/drift/bias/noise! (`> 1.0` only on dropout) | **Large (`> 0.3`–`0.9`)** on injection/replay contention and DoS |
| **F5** | `frames_in_tick` | `0x110` arrivals in latest `10 ms` window | `1` (rarely `0` or `2` on boundary jitter) | **`1`** (or `0` on dropout) | **`>= 2`** during spoofing/replay while Node A stays active |
| **F6** | `total_bus_frames` | Total CAN frames (all IDs) in `10 ms` | `2` (`0x100` + `0x110`) | **`2`** | **`>> 3`** (e.g. `10`–`40+` during `0x000` DoS flood) |
| **F7** | `e2e_err_streak` | Consecutive failed `CRC-8` or `alive_cnt` jump/repeat | `0` | **`0`** (Node A computes valid `alive_cnt` + `CRC-8` on faulty ADC!) | **`>= 1`** when attacker collides with Node A `alive_cnt` or skips `CRC-8` |

### Why Separation Works—and Where It Will Honestly Fail
* **Why it works:** Even though a stuck potentiometer (`0 RPM`) and a spoofed `0x110 = 0 RPM` injection produce the *exact same* physics residual ($r_k$), a hardware sensor fault does **not** alter `Node A`'s microcontroller CAN scheduler or add extra frames onto the bus (`F4 ≈ 0`, `F5 == 1`, `F6 == 2`, `F7 == 0`). Conversely, external spoofing or DoS disrupts bus timing, bursts, total traffic, or sequence counters (`F4..F7`).
* **Where separation WILL fail (Honest Failure Boundary):**
  1. **Dropout (`PHYS_DROPOUT`) vs. DoS Delay:** If a loose CAN wire stops `0x110` completely (`frames_in_tick == 0`, `dt > 30 ms`), **`F6` (`total_bus_frames`)** separates them cleanly: DoS shows `total_bus_frames >> 3` (`0x000` flood), whereas wiring dropout shows `total_bus_frames <= 1`.
  2. **Slow-Ramp Spoofing (`CYBER_SLOW_RAMP`) if Node A is silenced:** If an attacker first knocks `Node A` Bus-Off (like WeepingCAN) and injects `0x110` at exact `10.0 ms` intervals with valid CRC-8 and a slow $+20\text{ RPM/s}$ ramp matching mechanical inertia, **digital CAN + physics features alone will classify it as `PHYSICAL_FAULT` (drift)**. Notice two saving graces: (a) if `Node B` sees Bus-Off/error-frames on the wire, that raises cyber suspicion; and (b) even if misclassified as `SENSOR_FAULT`, the Recovery Manager **still isolates the bad signal and drives safely via the virtual sensor in `LIMP_HOME` instead of runaway!**
  3. **Sudden Mechanical Load Disturbance:** Braking the motor shaft physically creates negative residual $r_k < 0$ while CAN timing stays healthy (`F4..F7` normal), which can mimic `PHYS_BIAS` unless load-torque/current `motor_curr_ma` or wider thresholds are used.

---

## 4. Classifier Design (Start Simple, Then Upgrade)

### Stage 1 Baseline: Deterministic Rule-Based Classifier (Implement in Week 3–4)
Build and benchmark this first so your entire loop works early:
```c
DiagClass_t classify_rule_baseline(const DiagFeatures_t *f, const EcuStepInput_t *in) {
    /* 1. Clear bus-layer attack indicators (DoS flood, Bus-Off, frame injection contention) */
    if (in->bus_off_flag || in->total_bus_frames >= 6 || in->frames_in_tick >= 2) {
        return DIAG_CAN_ATTACK;
    }
    if (f->e2e_err_streak >= 1 && fabsf(f->residual_rpm) > 120.0f) {
        return DIAG_CAN_ATTACK;
    }
    /* 2. Abnormal physics residual OR sensor dropout with healthy bus traffic */
    if (f->residual_abs_ema > 150.0f || fabsf(f->residual_rate) > 15000.0f) {
        if (f->dt_norm_err > 0.35f && in->frames_in_tick >= 1) {
            return DIAG_CAN_ATTACK;       /* Timing anomaly + physics mismatch */
        }
        return DIAG_PHYSICAL_FAULT;       /* Physics wrong, bus timing healthy */
    }
    if (!in->frame_0x110_new && f->dt_norm_err > 2.0f && in->total_bus_frames <= 2) {
        return DIAG_PHYSICAL_FAULT;       /* Quiet bus dropout (missing sensor) */
    }
    return DIAG_NORMAL;
}
```

### Stage 2 TinyML Classifier: Depth-4 Decision Tree / Small Random Forest (Recommended!) vs. INT8 MLP
* **Recommended for 4th-Semester ECE (`emlearn` Decision Tree / 5-Tree Forest):**
  * Train `DecisionTreeClassifier(max_depth=5)` or `RandomForestClassifier(n_estimators=5, max_depth=4)` in `scikit-learn` on the `7` scalar features (`F1..F7`) across hybrid Simulink + HCRL + bench logs.
  * Export via **`emlearn`** (`emlearn.convert()`) or manual C `if/else` thresholds directly into `core_c/include/model_weights.h`.
  * **Why it wins on STM32/ESP32:** `< 4 KB` Flash, `0 KB` dynamic heap allocation, deterministic `< 25 µs` runtime, and **100% explainable thresholds** when an interviewer asks *"how does your model decide?"*
* **Optional Neural Upgrade (for TinyML comparison in Week 7):**
  * `MLP (7 inputs -> 16 ReLU -> 8 ReLU -> 3 Softmax)` (~275 parameters) trained in Keras, quantized to **INT8** via `TFLiteConverter`, deployed via **TensorFlow Lite for Microcontrollers (`TFLite-Micro`)** or plain C `int8_t` loops. Benchmark side-by-side against the C decision tree (accuracy vs. RAM/compute time).

---

## 5. Recovery Logic & Control Loop Equations

Every `10 ms` tick, the PID motor speed controller uses the multiplexed feedback $\omega_{\text{fb}}(k)$ and output ceiling $U_{\max}(k)$ selected by `RecoveryState_t`:

1. **`NORMAL`:**
   * $\omega_{\text{fb}}(k) = \omega_{\text{CAN}}(k)$, $U_{\max} = 100\%$, observer innovation $L_{\text{eff}} = L$.
2. **`SUSPECT`:**
   * $\omega_{\text{fb}}(k) = \hat{\omega}(k)$ (freeze trust in suspect signal immediately during verification ticks so a `2800 RPM` spoof cannot spike PWM while debouncing!), $U_{\max} = 100\%$, $L_{\text{eff}} = 0$.
3. **`SPOOFING_MODE` (CAN Attack Confirmed):**
   * Quarantine `0x110`: ignore $\omega_{\text{CAN}}(k)$ for feedback ($\omega_{\text{fb}}(k) = \hat{\omega}(k)$), keep $L_{\text{eff}} = 0$, flush stale RX FIFO on DoS, run Bus-Off auto-recovery if `bus_off_flag` is set, keep $U_{\max} = 85\%$ (safe drivable authority—**zero permanent ECU lockout**).
4. **`SENSOR_FAULT` $\rightarrow$ `LIMP_HOME` (Physical Hardware Fault Confirmed):**
   * Switch $\omega_{\text{fb}}(k) = \hat{\omega}(k)$, $L_{\text{eff}} = 0$, ramp $U_{\max}$ smoothly down at $-10\%/\text{tick}$ until capped at **$U_{\max} = 40\%$** (`LIMP_HOME`), assert `DTC = P0500`.
5. **`RECOVERED` (Clean Re-entry):**
   * Over $N_{\text{blend}} = 20$ ticks (`200 ms`), smoothly blend $\omega_{\text{fb}}(k) = (1 - \gamma)\hat{\omega}(k) + \gamma\,\omega_{\text{CAN}}(k)$ ($\gamma: 0 \to 1$) and ramp $U_{\max} \to 100\%$ before restoring `NORMAL`.

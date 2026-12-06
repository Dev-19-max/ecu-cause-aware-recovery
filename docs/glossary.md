# Project Glossary (`glossary.md`)

Plain-language definitions for every acronym and technical term used across our project documentation.

| Term / Acronym | Full Expansion | Plain-Language Meaning in Our Project |
| :--- | :--- | :--- |
| **ABOM** | Automatic Bus-Off Management | A hardware feature inside STM32 `bxCAN` that automatically tries to reconnect the CAN controller after `128` occurrences of `11` idle bits following a Bus-Off error. |
| **ADC** | Analog-to-Digital Converter | Hardware inside a microcontroller that converts analog voltage (e.g., `0–3.3 V` from the throttle potentiometer) into a digital integer. |
| **Alive Counter** | Sequence / Roll Counter (`4-bit`) | A `0..15` counter sent inside every CAN payload (`+1` each frame) to detect frozen, dropped, or collided messages even when CAN CRC hardware passes. |
| **APP** | Accelerator Pedal Position | The throttle/pedal command percentage (`0%–100%`), represented on our bench by a potentiometer on `Node A`. |
| **AUTOSAR** | AUTomotive Open System ARchitecture | Industry-standard layered software architecture for automotive ECUs. We borrow patterns from three AUTOSAR modules: **E2E**, **DEM**, and **FiM**. |
| **Bus-Off** | CAN Error Confinement Lockout | State entered automatically when a CAN node's Transmit Error Counter (**TEC**) exceeds `255`, forcing it to stop transmitting until recovered so it cannot jam the bus. |
| **bxCAN / FDCAN** | Basic Extended CAN / Flexible Data-rate CAN | Built-in CAN bus hardware controller peripherals found inside STM32 microcontrollers. |
| **CAN** | Controller Area Network | Differential two-wire (`CANH`/`CANL`) shared broadcast bus standard in vehicles. Messages use numeric IDs (`0x110`) for priority arbitration (`0x000` always wins) and have **no built-in encryption or sender ID**. |
| **CRC-8 / CRC-15** | Cyclic Redundancy Check | Checksum bits catching bit flips. CAN hardware checks `CRC-15` automatically on the wire; our software checks `CRC-8` (`SAE J1850`, poly `0x1D`) inside the payload for End-to-End (**E2E**) protection. |
| **Debounce / Hysteresis** | Counter-Based Confirmation Filter | Requiring an anomaly to persist across multiple cycles (`fault_cnt >= T_fault` with asymmetric `+2/-1` step counters) before changing safety states, preventing single-frame ML noise glitches from tripping `LIMP_HOME`. |
| **DEM / FiM** | Diagnostic Event Manager / Function Inhibition Manager | AUTOSAR modules responsible for debouncing faults, storing Diagnostic Trouble Codes (**DTCs**), and disabling unsafe functions cleanly. |
| **DoS** | Denial of Service | A cyber attack where `Node C` floods the CAN bus with high-priority ID `0x000` frames at `< 1 ms` intervals to starve legitimate ECU traffic (`0x110`). |
| **DTC** | Diagnostic Trouble Code | Standardized fault code logged by an ECU (e.g., `P0500` for speed sensor hardware fault, `U0100` for lost/spoofed communication) so technicians know *why* recovery triggered. |
| **E2E** | End-to-End Protection | Adding an alive counter + CRC-8 inside the CAN payload so the receiving ECU verifies fresh sender updates rather than stale or spoofed frames. |
| **ECU** | Electronic Control Unit | Embedded microcontroller computer inside a vehicle responsible for sensing, control, or actuation (e.g., engine ECU, braking ECU). |
| **`emlearn`** | Embedded Machine Learning for C | Python library that converts trained `scikit-learn` decision trees / random forests directly into tiny static `.h` C `if/else` code requiring zero dynamic RAM. |
| **FAR / FPR** | False Alarm Rate / False Positive Rate | Percentage of healthy driving frames falsely flagged as faults/attacks. Lower is critical so the car doesn't enter limp mode needlessly. |
| **FTTI** | Fault-Tolerant Time Interval | Under ISO 26262 functional safety: the maximum allowable time (`20–40 ms` target here) between a fault/attack starting and the ECU entering a safe recovery state before physical harm occurs. |
| **Graceful Degradation** | Safe Partial Operation | Dropping non-essential capacity (like clamping motor output to `40%` or using a virtual sensor) instead of sudden total system failure when something breaks or is attacked. |
| **HIL / SIL / MIL** | Hardware- / Software- / Model-in-the-Loop | Testing stages: **MIL** (Simulink only), **SIL** (compiled C recovery code tested against Python plant simulation), **HIL** (real STM32/ESP32 ECUs wired over CAN to a physical motor/plant). |
| **IDS** | Intrusion Detection System | Software monitoring network traffic (`0x110`, `0x000`) to detect malicious attacks (injection, replay, DoS). |
| **ISR** | Interrupt Service Routine | High-priority hardware callback triggered immediately when a CAN frame arrives (`RX_FIFO0`), used here strictly to timestamp `rx_ts_us` and push into a ring buffer. |
| **Limp-Home Mode** | `LIMP_HOME` Degraded Drive State | Safe restricted mode (`PWM <= 40%`) used when a real physical hardware sensor fails so the driver/vehicle can move safely off the road instead of stalling abruptly. |
| **Luenberger Observer** | Deterministic State Estimator | Lightweight software equations $\hat{\omega}(k+1) = a\hat{\omega}(k) + bu(k) + L(\omega_{\text{meas}} - \hat{\omega}(k))$ computing our virtual sensor speed estimate on the MCU. |
| **Observer Freeze ($L = 0$)** | Innovation Gating | Setting correction gain $L = 0$ the moment a CAN signal is suspected or confirmed faulty/spoofed so corrupt readings cannot poison the virtual sensor. |
| **PWM** | Pulse-Width Modulation | Fast switching square wave (`0%–100%` duty cycle) generated by `Node B` timers to control DC motor voltage/speed. |
| **Quarantine** | Selective Frame Isolation | Ignoring or dropping corrupted/spoofed `0x110` readings inside the control feedback loop while continuing vehicle actuation via the virtual sensor (preventing total ECU lockout). |
| **Replay Attack** | Stale Valid Frame Re-injection | Capturing authentic past `0x110` CAN frames and broadcasting them later so payloads look realistic locally while disobeying current throttle commands and alive counters. |
| **Residual ($r$) & Residual Rate ($\dot{r}$)** | Physics Discrepancy & Derivative | $r(k) = \omega_{\text{CAN}}(k) - \hat{\omega}(k)$ measures how far the received CAN number disagrees with motor physics; $\dot{r}(k)$ measures how abruptly it jumped. |
| **RMSE** | Root Mean Square Error | Standard speed-tracking accuracy metric $\sqrt{\frac{1}{N}\sum (\omega_{\text{true}} - \hat{\omega})^2}$ during virtual-sensor fallback. |
| **Safe State / Lockout** | Fail-Safe Cutoff vs. Recovery | In static fail-safe ECUs, an error cuts PWM to `0%` permanently (`Lockout`). In our architecture, the safe state is cause-dependent (`SPOOFING_MODE` virtual-sensor hold or `LIMP_HOME` clamp). |
| **Spoofing** | Forged CAN Message Injection | Compromised node (`Node C`) broadcasting fake sensor readings using another ECU's legitimate CAN ID (`0x110`). |
| **TEC / REC** | Transmit / Receive Error Counter | Hardware registers inside CAN controllers tracking bus electrical/bit/ACK errors (`0..255+`). Exceeding `255` puts the node in `Bus-Off`. |
| **TinyML** | Microcontroller Machine Learning | Running tiny quantized models (e.g., `emlearn` C trees or `INT8` `TFLite-Micro` neural nets) within `< 50 KB` SRAM and `< 1 ms` latency. |
| **TTD / TTR** | Time to Detect / Time to Recover | Milliseconds from fault/attack injection until initial anomaly flag (`TTD`) and until active safe recovery takes over (`TTR`). |
| **TWAI** | Two-Wire Automotive Interface | Espressif's built-in CAN 2.0B controller peripheral inside the ESP32 family (`driver/twai.h`). |
| **UDS** | Unified Diagnostic Services (`ISO 14229`) | Automotive protocol used by diagnostic testers over CAN (`0x7E0`/`0x7E8`) to read/clear stored DTCs. |
| **Virtual Sensor** | Analytical Redundancy Software Sensor | Software equation (here our Luenberger observer) estimating physical speed without relying on the compromised/broken hardware encoder signal. |

# Interfaces Specification (`interfaces.md`)

This document freezes the exact **CAN bus frames**, **C struct/function interfaces**, **Python/Simulink dataset schemas**, and **UART telemetry/control commands** so Workstreams A, B, and C can develop in parallel without waiting for each other.

**Global Conventions:**
* **CAN Standard:** CAN 2.0A (11-bit standard IDs), **`500 kbps`**, sample point **`87.5%`**, `120 Ω` termination resistors at both bus ends.
* **Byte Order (Endianness):** All multi-byte integers (`int16_t`, `uint16_t`) transmitted on CAN are **Little-Endian** (LSB at lower byte index).
* **Fixed-Point Scaling:**
  * Pedal angle / command `APP_pct`: `uint16_t`, scale `0.01 %` per LSB (`0` to `10000` = `0.00%` to `100.00%`).
  * Motor / vehicle speed `omega_rpm`: `int16_t`, scale `0.1 RPM` per LSB (e.g., `15000` = `1500.0 RPM`, negative = reverse).
  * PWM duty `pwm_pct`: `uint8_t`, scale `0.5 %` per LSB (`0` to `200` = `0%` to `100%`).

---

## 1. CAN Bus Message Dictionary (500 kbps)

| CAN ID | Name | Sender $\rightarrow$ Receiver | Nominal Rate | DLC | Trigger Type | Purpose |
| :---: | :--- | :--- | :---: | :---: | :--- | :--- |
| **`0x000`** *(Attack only)* | `DOS_FLOOD_FRAME` | `Node C` (Attacker) $\rightarrow$ Bus | Burst (`< 0.5 ms` gap) | `8` | Attack-only | Highest-priority arbitration ID (`0x000`) used during DoS bus-flood experiments. |
| **`0x100`** | `CMD_THROTTLE_APP` | `Node A` (or `Node B` loop) $\rightarrow$ `Node B` | `10 ms` (`100 Hz`) | `6` | Periodic | Transmits Accelerator Pedal Position (`APP`) command + alive counter + CRC-8. |
| **`0x110`** | `SENS_MOTOR_SPEED` | `Node A` (Sensor) $\rightarrow$ `Node B` (Main ECU) | `10 ms` (`100 Hz`) | `8` | Periodic | **Primary monitored sensor channel** carrying measured speed/RPM, motor current proxy, sensor fault flags, alive counter, and CRC-8. Spoofing attacks target `0x110`. |
| **`0x200`** | `ECU_DIAG_HEARTBEAT` | `Node B` (Main ECU) $\rightarrow$ `Node A`, `Node C`, Bus | `20 ms` (`50 Hz`) | `8` | Periodic | Broadcasts current `DiagClass`, `FSMState`, virtual-sensor estimate $\hat{\omega}$, and active DTC code so peers/testers observe recovery. |
| **`0x7F0`** *(Optional CLI)* | `BENCH_INJECT_CMD` | PC/Tester (`Node A` UART) $\rightarrow$ `Node A`/`Node C` | On demand | `4` | Event | Triggers automated fault or attack test modes across synced bench nodes (`test_id`, `fault_param`). |

### Exact Byte Layouts

#### `0x100` — `CMD_THROTTLE_APP` (`DLC = 6`)
| Byte | Bits | Signal Name | Type & Scaling | Description |
| :---: | :---: | :--- | :--- | :--- |
| `0..1` | `0..15` | `app_raw_x100` | `uint16_t` (`0.01%`) | Accelerator pedal position (`0..10000`). |
| `2..3` | `16..31` | `app_redund_x100` | `uint16_t` (`0.01%`) | Complement/redundant pedal reading (optional plausibility check). |
| `4` | `32..35` | `alive_cnt` | `uint4_t` (`0..15`) | Increments `+1 mod 16` per valid TX frame. |
| `4` | `36..39` | `node_src_flags` | `uint4_t` | Bit 0 = pedal switch valid; Bits 1–3 reserved (`0`). |
| `5` | `40..47` | `crc8_j1850` | `uint8_t` | CRC-8 (poly `0x1D`, init `0xFF`) over `[CAN_ID_L, CAN_ID_H, B0..B4]`. |

#### `0x110` — `SENS_MOTOR_SPEED` (`DLC = 8`) — *Target Sensor Stream*
| Byte | Bits | Signal Name | Type & Scaling | Description |
| :---: | :---: | :--- | :--- | :--- |
| `0..1` | `0..15` | `omega_meas_x10` | `int16_t` (`0.1 RPM`) | Measured wheel/motor speed from encoder or simulator. |
| `2..3` | `16..31` | `motor_curr_ma` | `uint16_t` (`1 mA`) | Auxiliary motor current / load torque proxy (or `0xFFFF` if unequipped). |
| `4..5` | `32..47` | `tx_seq_ms` | `uint16_t` (`1 ms`) | Sender's local millisecond timestamp mod `65536` (useful for offline replay detection). |
| `6` | `48..51` | `alive_cnt` | `uint4_t` (`0..15`) | Increments `+1 mod 16` every `10 ms` frame. |
| `6` | `52..55` | `ground_truth_tag` | `uint4_t` | **Bench Evaluation Only:** `0=Normal`, `1..5=PhysFault`, `6..9=Attack` (ignored by ECU detector—used only by PC logger to compute confusion matrix automatically!). |
| `7` | `56..63` | `crc8_j1850` | `uint8_t` | CRC-8 (`0x1D`) over `[CAN_ID_L, CAN_ID_H, B0..B6]`. *(Note: `B6[52..55]` should be masked to `0` before computing CRC in production mode or computed identically on `Node A` and `Node B`.)* |

#### `0x200` — `ECU_DIAG_HEARTBEAT` (`DLC = 8`)
| Byte | Bits | Signal Name | Type & Scaling | Description |
| :---: | :---: | :--- | :--- | :--- |
| `0` | `0..7` | `fsm_state` | `uint8_t` | `0=NORMAL, 1=SUSPECT, 2=SENSOR_FAULT, 3=SPOOFING, 4=LIMP_HOME, 5=RECOVERED`. |
| `1` | `8..15` | `diag_class` | `uint8_t` | Debounced decision: `0=NORMAL, 1=PHYS_FAULT, 2=CAN_ATTACK`. |
| `2..3` | `16..31` | `omega_virt_x10` | `int16_t` (`0.1 RPM`) | Observer virtual-sensor output $\hat{\omega}(k)$. |
| `4` | `32..39` | `pwm_applied` | `uint8_t` (`0.5%`) | Actual duty cycle sent to motor actuator (`0..200`). |
| `5` | `40..47` | `dtc_code` | `uint8_t` | Active DTC enum (`0=None, 1=P0500_STUCK, 2=P0501_DRIFT, 3=U0100_SPOOF, 4=U0001_DOS, 5=U0002_BUSOFF`). |
| `6` | `48..55` | `fault_spoof_cnt` | `uint8_t` | High nibble = `fault_cnt (0..15)`, low nibble = `spoof_cnt (0..15)`. |
| `7` | `56..63` | `alive_cnt` | `uint8_t` | Heartbeat sequence counter (`0..255`). |

---

## 2. Workstream-to-Workstream Software Contracts

### Contract A $\rightarrow$ B: Dataset & Simulink Export Schema (`trace_v1.csv`)
Workstream A exports **all simulation traces and captured raw bench traces** in this exact CSV format so Workstream B's Python scripts ingest both synthetic and real hardware logs without modification:

```csv
t_ms,can_id,app_pct,omega_meas_rpm,u_pwm_pct,dt_us,alive_cnt,crc_valid,tx_seq_ms,label_3way,subtype_tag
10,272,45.0,1348.2,45.0,10012,1,1,10,0,NONE
20,272,45.0,1350.0,45.0,9988,2,1,20,0,NONE
30,272,45.0,0.0,45.0,10005,3,1,30,1,PHYS_STUCK_ZERO
40,272,45.0,2800.0,45.0,1450,3,1,10,2,CYBER_SPOOF_STEP
```
* `can_id`: Decimal (`272` = `0x110`, `256` = `0x100`, `0` = `0x000`).
* `label_3way`: Ground-truth integer (`0 = NORMAL`, `1 = PHYSICAL_FAULT`, `2 = CAN_ATTACK`).
* `subtype_tag`: String enum for fine-grained ablation (`NONE`, `PHYS_STUCK`, `PHYS_DRIFT`, `PHYS_BIAS`, `PHYS_NOISE`, `PHYS_DROPOUT`, `CYBER_INJECT`, `CYBER_REPLAY`, `CYBER_DOS`, `CYBER_SLOW_RAMP`, `COMPOUND_FAULT_ATTACK`).

### Contract B $\leftrightarrow$ C: Shared Embedded C Interface (`core_c/include/ecu_diag_if.h`)
Workstream B maintains the math/model internals inside `observer.c`, `features.c`, and `classifier.c`; Workstream C calls this exact header at `100 Hz` (`10 ms` tick) without needing to edit ML internals:

```c
#ifndef ECU_DIAG_IF_H
#define ECU_DIAG_IF_H

#include <stdint.h>
#include <stdbool.h>

typedef enum {
    DIAG_NORMAL        = 0,
    DIAG_PHYSICAL_FAULT = 1,
    DIAG_CAN_ATTACK    = 2
} DiagClass_t;

typedef enum {
    FSM_NORMAL       = 0,
    FSM_SUSPECT      = 1,
    FSM_SENSOR_FAULT = 2,
    FSM_SPOOFING     = 3,
    FSM_LIMP_HOME    = 4,
    FSM_RECOVERED    = 5
} RecoveryState_t;

/* Inputs supplied by Workstream C (CAN RX + Actuator Loop) every 10 ms */
typedef struct {
    uint32_t now_ms;            /* Current system millisecond tick */
    bool     frame_0x110_new;   /* True if >=1 new 0x110 frame arrived this tick */
    uint8_t  frames_in_tick;    /* Count of 0x110 frames arrived in last 10 ms */
    uint8_t  total_bus_frames;  /* Count of ALL CAN frames in last 10 ms (for DoS) */
    uint32_t dt_last_us;        /* Inter-arrival delta-t between latest two 0x110 frames */
    float    omega_can_rpm;     /* Latest decoded speed from 0x110 */
    float    u_pwm_applied;     /* Previous tick's actual motor PWM duty [0.0..100.0] */
    float    app_cmd_pct;       /* Latest throttle pedal target from 0x100 [0.0..100.0] */
    bool     crc_ok;            /* True if latest 0x110 CRC-8 passed */
    bool     alive_ok;          /* True if alive_cnt == (prev + 1) mod 16 */
    bool     bus_off_flag;      /* True if bxCAN/TWAI entered Bus-Off or TEC > 128 */
} EcuStepInput_t;

/* Feature vector populated by Workstream B (logged for analysis) */
typedef struct {
    float    omega_virt_rpm;    /* Luenberger observer estimate y_hat(k) */
    float    residual_rpm;      /* r(k) = omega_can_rpm - omega_virt_rpm */
    float    residual_rate;     /* dr/dt = (r(k) - r(k-1)) / 0.01f [RPM/s] */
    float    residual_abs_ema;  /* Exponential moving average of |r(k)| */
    float    dt_norm_err;       /* |dt_last_us - 10000.0f| / 10000.0f */
    uint16_t burst_count;       /* Rolling 50 ms frame count */
    uint8_t  e2e_err_streak;    /* Consecutive CRC or alive-counter failures */
} DiagFeatures_t;

/* Output handed back to Workstream C */
typedef struct {
    DiagClass_t     raw_class;          /* Single-tick classifier output */
    DiagClass_t     confirmed_class;    /* Post-debounce cause decision */
    RecoveryState_t fsm_state;          /* Active Recovery Manager state */
    float           omega_feedback_rpm; /* Multiplexed speed fed to PID controller */
    float           omega_virt_rpm;     /* Virtual sensor output */
    float           pwm_max_cap_pct;    /* 100.0 normal/spoof-recover, 40.0 limp-home */
    uint8_t         active_dtc;         /* DTC enum for 0x200 & UART log */
    uint8_t         fault_cnt;          /* Debounce physical fault counter */
    uint8_t         spoof_cnt;          /* Debounce cyber attack counter */
    uint32_t        compute_us;         /* Microsecond diagnostic compute cost */
} EcuStepOutput_t;

void ecu_diag_init(void);
void ecu_diag_step(const EcuStepInput_t *in, DiagFeatures_t *feat_out, EcuStepOutput_t *out);

#endif
```

### Contract C $\rightarrow$ PC: UART Telemetry Log Format & CLI Commands
1. **Node B Telemetry Output (`921600 baud` or `115200 baud` USB-UART CSV, emitted post-actuation every `10 ms`):**
   ```text
   t_ms,gt_tag,app_pct,omega_can,omega_virt,res_rpm,res_rate,dt_us,raw_cls,conf_cls,fsm_state,pwm_out,dtc,compute_us
   1020,0,50.0,1502.1,1498.6,3.5,12.0,10008,0,0,0,50.0,0,412
   1030,6,50.0,2950.0,1500.2,1449.8,144630.0,1820,2,1,3,49.8,3,435
   ```
2. **Automated Test Injection Serial Commands (PC Python $\rightarrow$ Node A / Node C USB-UART):**
   * On `Node A` (Sensor/Physical Fault Injector):
     * `FAULT NONE` | `FAULT STUCK 0` | `FAULT DRIFT 15` (`+15 RPM/s`) | `FAULT BIAS 400` (`+400 RPM`) | `FAULT NOISE 80` (`std=80 RPM`) | `FAULT DROPOUT 1` (drop TX)
   * On `Node C` (Attacker Node):
     * `ATK NONE` | `ATK INJECT 2800 5` (`2800 RPM` every `5 ms`) | `ATK REPLAY 50` (replay recorded burst) | `ATK DOS 1` (`0x000` flood `1 ms`) | `ATK RAMP 20` (`+20 RPM/s` spoof on `0x110`)

---

## 3. Simulation-Only Fallback Interface (No Hardware Required)
If MCUs are delayed or damaged, `sim/sim_bus_runner.py` compiles `core_c/src/*.c` as a shared library (`.dll`/`.so` via `gcc -shared -O2`) using `ctypes`, drives a discrete DC-motor plant in Python, simulates CAN frame arbitration + queue delays (`10 ms` + attacker frames), feeds `EcuStepInput_t` into the **real C firmware code**, and writes the exact same `uart_telemetry.csv` file so `ml/eval_metrics.py` works identically across PC simulation and hardware bench runs.

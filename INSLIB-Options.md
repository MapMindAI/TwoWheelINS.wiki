# INSLIB options

Sub page of [INSLIB pipeline](INS-Pipeline-INSLIB). A readable map of the knobs in INSLIB's
[`src/ins.h`](https://github.com/jnz/INSLIB/blob/main/src/ins.h) (read at `main`, commit `e07dd0c`;
the benchmark pins `4aa8040`), grouped by what they do, and which ones TwoWheelINS could use.

`ins.h` has three config surfaces, and the same topic is often split across them:

| Struct | Set when | Holds |
|---|---|---|
| `ins_init_t` | once, `ins_init()` | initial state, initial σ, process noise |
| `ins_options_t` | once, `ins_init()` | every behaviour switch and threshold (~100 fields) |
| `ins_measurements_t` | every epoch, `ins_update()` | sensor samples, their noise, lever arms, delays, manual ZUPT/ZARU |

Conventions that apply to nearly every field:

- **0 means default**, never "off" or "perfect". A negative value turns a feature off where noted.
- **σ, not variance**, except the IMU `Qll_diag` (PSD, unit²/Hz).
- **Process noise is a density**: `[X]/√s`, squared and multiplied by dt.
- Defaults live in `ins.c` and `sensor_defaults.h`, not in `ins.h`.

## 1. Initial state and uncertainty (`ins_init_t`)

| Field | Default | Meaning |
|---|---|---|
| `time`, `llh`, `vel_ned`, `rpy_init_rad` | – | start state; with `auto_init` only a placeholder |
| `acc_bias_init_mps2`, `gyr_bias_init_rps` | 0 | seed of the estimated biases |
| `pos_init_stddev_m` | 10 m | |
| `vel_init_stddev_mps` | 1 m/s | |
| `rpy_init_stddev_rad[3]` | 5° | per axis, no cross-axis inheritance |
| `acc_bias_init_stddev_mps2` | 0.03 m/s² | |
| `gyr_bias_init_stddev_rps` | 1°/s | |
| `gravity_n`, `magnetic_n` | model | reference vectors; zero gravity → Somigliana |

## 2. Process noise

| Field | Where | Default | Meaning |
|---|---|---|---|
| `acc.Qll_diag`, `gyr.Qll_diag` | measurements | VRW 350 µg/√Hz, ARW 0.02°/s/√Hz | IMU white noise PSD per axis |
| `acc_bias_pred_stddev_mps2_sqrts` | init | 3e-5 | accelerometer bias random walk |
| `gyr_bias_pred_stddev_rps_sqrts` | init | 2e-6 | gyroscope bias random walk |
| `pos_pred_stddev_m_sqrts` | init | 0.01 | extra noise on position, on top of the IMU terms |
| `vel_pred_stddev_mps_sqrts` | init | 5e-4 | extra noise on velocity |
| `rpy_pred_stddev_rad_sqrts` | init | 1e-3 | extra noise on attitude |

## 3. Timing and rates

| Field | Default | Meaning |
|---|---|---|
| `kalman_update_dt_sec` | 0.05 s | covariance prediction period; strapdown still runs every sample |
| `max_prediction_time_sec` | 0.5 s | a larger forward dt resets the filter |
| `imu_loss_timeout_sec` | 0.2 s | no IMU this long → stop and re-arm, keeping biases |
| `*_delay_ms`, `*_delay_us` | 0 | per measurement (GNSS, local pos, yaw, speed, range): age, fused against the history |
| `INS_MAX_DELAY_MS`, `INS_HISTORY_DT_MS` | 500, 20 ms | compile time: history length and spacing |

## 4. Sensor calibration and geometry

| Field | Meaning |
|---|---|
| `imu_acc_misalignment[9]`, `imu_gyr_misalignment[9]` | 3×3 scale/misalignment, `corrected = M (raw − fixed_bias)` |
| `imu_acc_fixed_bias`, `imu_gyr_fixed_bias` | permanent bias removed, never estimated |
| `gnss_leverarm_b`, `local_pos_leverarm_b`, `range_leverarm_b` | antenna/sensor lever arms, body FRD (in measurements) |
| `mag_misalignment`, `mag_fixed_bias` | soft/hard iron |
| `speed_scale` | wheel/odometer scale factor (no state) |

The IMU mount rotation is not in `ins.h`; the replay tool's `imu.mount_rpy_deg` rotates the data.

## 5. Auto initialization

| Field | Default | Meaning |
|---|---|---|
| `auto_init` | off | bootstrap from the first good fix instead of `ins_init_t` |
| `auto_init_window_sec` | 0.1 s | leveling window |
| `auto_init_static_gyr_rps`, `auto_init_static_acc_mps2` | 0.04 rad/s, 0.2 m/s² | still enough for normal roll/pitch σ |
| `auto_init_moving_rpy_stddev_rad` | 15° | roll/pitch σ floor if the window was moving |
| `gnss_init_dwell_sec` | 5 s | fix stream must pass the start gate this long |
| `gnss_init_dwell_disable` | off | start on the first fix |
| `att_hint` (measurements) | – | roll/pitch/yaw/gyro bias seed from an AHRS |

The full start and restart sequence is in [INSLIB auto-initialization](INSLIB-Auto-Initialization).

## 6. Solution lifecycle (enter, coast, leave, recover)

Three GNSS threshold sets act on the reported σ; 2 and 3 are a hysteresis so a marginal receiver
cannot flap the 3D solution.

| Set | Fields | Default (h pos / v pos / h vel / v vel) | Question |
|---|---|---|---|
| 1. fuse | `gnss_max_*` (4) | = caps: 120 m / 120 m / 60 / 60 m/s | may this fix be fused? |
| 2. start | `gnss_start_max_*` (4) | 2 / 3 m / 0.25 / 0.30 m/s | good enough to enter 3D? |
| 3. stop | `gnss_stop_max_*` (4), `gnss_stop_dwell_sec`, `gnss_stop_disable` | 5 / 7 m / 0.4 / 0.5 m/s, 10 s | bad long enough to leave 3D? |

| Field | Default | Meaning |
|---|---|---|
| `max_deadreckoning_sec` | 10 s | coasting limit; then the next fix re-anchors instead of fusing |
| `allow_unlimited_deadreckoning` | off | never expire coasting |
| `auto_reacquire_disable` | off | after a health reset, stay dead instead of re-arming |
| `range_aiding_max_hpos_stddev_m` | 50 m | ranges count as position aiding below this σ |

## 7. GNSS measurement weighting

Applied to the reported covariance before fusion, in this order. They change the weight only; the
gates in section 6 always see the receiver's own σ.

| Step | Fields | Default | Effect |
|---|---|---|---|
| 1. envelope | `gnss_acc_envelope_tau_sec` | 5 s | σ rises at once, falls with this time constant |
| 2. scale | `gnss_pos_cov_scale`, `gnss_vel_cov_scale`, `gnss_pos_cov_scale_height` | 1 | multiply σ (height separately) |
| 3. floor | `gnss_{pos,vel}_stddev_floor_{hor,ver}_*` | 0.5 / 1.0 m, 0.3 / 0.5 m/s | minimum σ |
| 4. cap | `gnss_{pos,vel}_stddev_cap_{hor,ver}_*` | 120 m, 60 m/s | maximum σ |
| 5. manoeuvre | `gnss_vel_noise_acc_scale_{hor,ver}`, `gnss_vel_noise_acc_window_sec` | 0.2 / 0.3 (m/s per m/s²), 0.2 s | extra velocity σ ∝ antenna acceleration |

Rate and correlation:

| Field | Default | Meaning |
|---|---|---|
| `gnss_min_delay_ms` | 100 ms | skip fixes faster than 10 Hz (errors are time-correlated) |
| `gnss_pos_decimation` | 1 | fuse position every Nth epoch, velocity every epoch |
| `gnss_Qll_pos_vel_ned` (measurements) | 0 | position/velocity cross-covariance |

## 8. Outlier handling

| Field | Default | Meaning |
|---|---|---|
| `chi2_reject_alpha` | gate 10.0 (1 dof) | one significance level for all channels |
| `chi2_disable` | off | never downweight (analysis only) |
| `mag_field_tolerance`, `mag_field_check_disable` | 30 % | magnetometer field-strength gate |

A failing row is downweighted (R inflated), not dropped.

## 9. Vehicle constraints (automotive)

| Field | Default | Meaning |
|---|---|---|
| `automotive_mode` | off | fuse GNSS course over ground as yaw |
| `automotive_min_speed_mps` | 2 m/s | below this, course is noise |
| `automotive_min_yaw_stddev` | 5° | yaw σ = max(σ_v / speed, this) |
| `automotive_lateral_constraint` | off | body lateral velocity = 0 (needs `automotive_mode` and a mount calibration) |
| `automotive_lateral_stddev_mps` | 0.1 m/s | |
| `automotive_lateral_max_yaw_rate` | 3°/s | skip while turning harder (side slip) |
| `automotive_lateral_after_sec` | 5 s | only after this long without GNSS |

## 10. Standstill (ZUPT/ZARU)

| Field | Default | Meaning |
|---|---|---|
| `zero_velocity_update`, `zero_rotation_update` (measurements) | – | manual triggers |
| `zero_vel_stddev_mps`, `zero_rot_stddev_rps` (init) | 0.05 m/s, 0.5°/s | |
| `auto_zupt_disable` | off | automatic detector on by default |
| `auto_zupt_static_gyr_rps`, `auto_zupt_static_acc_mps2` | 5°/s, 0.5 m/s² | loose magnitude bounds (bias tolerant) |
| `auto_zupt_static_gyr_stddev_rps`, `auto_zupt_static_acc_stddev_mps2` | 0.1°/s, 0.15 m/s² | the real test: IMU RMS over 0.2 s |
| `auto_zupt_max_vel_mps`, `auto_zupt_max_vel_stddev_mps` | built in | GNSS velocity must be small and precise |
| `auto_zupt_dwell_sec`, `auto_zupt_min_interval_sec` | 0.2 s, built in | |
| `auto_zupt_velocity_blind_disable` | off | `nav_suite` only: stop the ARS/AHRS's own detector |

## 11. Other aiding sensors

| Sensor | Fields |
|---|---|
| Speed (OBD, wheel, Doppler log) | `speed` (measurements), `speed_scale`, `speed_stddev_rel` (3 %), `speed_min_mps` (1 m/s); per-sample σ 0.08 m/s |
| Magnetometer | `mag`, `estimate_mag_bias` (18 states), `magnetometer_min_delay_ms` (1 s), calibration, field gate |
| Barometer | `baro`, `baro_height_disable` |
| Local position (UWB, mocap) | `local_pos`, lever arm, delay |
| Absolute yaw (dual antenna) | `yaw`, delay |
| Ranges | `range[INS_RANGE_MAX]`, `range_height_with_baro`, `range_aiding_max_hpos_stddev_m` |

Diagnostics (`ins_diag_t`) are counters only: rejected, downweighted, rate-limited, reset,
overconfidence (σ below a floor) and bias-prior checks. They change nothing.

## What TwoWheelINS could use

Against the current [TwoWheelINS pipeline](INS-Pipeline-TwoWheelINS). The record has IMU at ~29 Hz,
1 Hz single-solution GPS (position only) and wheel speed in whole km/h.

**Worth trying**

| INSLIB option | Why it fits | Notes |
|---|---|---|
| χ² downweighting (`chi2_reject_alpha`) | We drop altitude outliers and don't gate horizontally, because dropping single-solution fixes let the filter drift. Inflating R is the middle ground. | Vendored KFCore already supports it: `kalman_udu(..., chi2_threshold, downweight_outlier=1)`; `KfcoreIns::Update` passes 0. |
| Speed aiding (`speed`, `speed_scale`, `speed_stddev_rel`, `speed_min_mps`) | Wheel speed is only used for standstill. Fusing `‖v‖` bounds velocity drift in GPS outages, where IMU dead reckoning loses to GPS-velocity extrapolation today. | Whole-km/h quantization is 0.28 m/s, i.e. σ ≈ 0.08 m/s, INSLIB's default. Needs no mount calibration. |
| ZARU at standstill (`zero_rotation_update`) | We already detect standstill from the wheel; adding zero angular rate observes gyroscope bias. | Engine vibration (3°/s) needs a σ well above INSLIB's 0.5°/s, or average the gyro over the stop. |
| Dead-reckoning limit + re-acquisition (`max_deadreckoning_sec`, `auto_reacquire_disable`) | After a long outage we fuse the next fix into a possibly diverged filter. Re-anchoring position/velocity (or rerunning yaw hypotheses) is safer. | |
| Covariance prediction decimation (`kalman_update_dt_sec`) | Cuts the dominant per-sample cost for the ESP32-S3 port. | At 29 Hz IMU, 20 Hz saves ~⅓ of predictions; accumulate Φ and Q between them. |

**Later, with a prerequisite**

| INSLIB option | Prerequisite |
|---|---|
| Lateral NHC (`automotive_lateral_constraint`) | IMU mount yaw: we run in raw axes. Lean does not break it (lean rotates about the travel axis), but the 3°/s yaw-rate limit and GNSS-outage-only gating matter. |
| Course yaw (`automotive_mode`) | GNSS velocity or course: the record has neither. Our yaw hypotheses already cover initialization. |
| GNSS lever arm (`gnss_leverarm_b`) | Measured antenna position in IMU axes. |
| Delay compensation (`gnss_delay_ms`) | Known receiver latency. The current timing error is ≤ 33 ms, ≈ 0.2 m at 6 m/s. |
| Envelope / floor (`gnss_acc_envelope_tau_sec`, floors) | Receiver-reported σ: ours is derived from satellite count, so a sudden count rise could use the slow-recovery envelope. |
| IMU calibration (`imu_*_misalignment`, `imu_*_fixed_bias`) | A calibration procedure. |

**Not applicable**: auto-ZUPT from IMU stillness (engine vibration breaks the variance test; the
wheel is a better detector), the GNSS start/stop hysteresis and init dwell (single-solution σ is a
fixed table, not a reported quality), `gnss_min_delay_ms` / `gnss_pos_decimation` (1 Hz GPS, no
velocity), magnetometer, barometer, local position, yaw, range and `att_hint` (no such sensors),
the earth-model inputs (flat local frame).

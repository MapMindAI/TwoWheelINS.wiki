# TwoWheelINS pipeline (current, KFCore)

Part of [INS pipeline comparison](INS-Pipeline-Comparison). Code: `fusion/kfcore_ins.{h,cc}` (filter)
and `fusion/ins_fusion.{h,cc}` (`InsFusion`, sensor handling), on the vendored
`third_party/kfcore/` (BSD-3-Clause). Replaced the [ikfom filter of v0.1.0](INS-Pipeline-TwoWheelINS-v0.1.0).

15-state error-state Kalman filter after INSLIB's design, without INSLIB's code.

- **Frames**: world = UTM axes (easting, northing, altitude) of the first usable fix's zone,
  relative to that fix, treated as flat: gravity 9.8099 m/s² along −z, no earth rotation, no
  transport rate. Body = raw IMU axes; no mount calibration needed. The attitude error is in the
  world frame (`R_true = exp(δθ) R`).
- **State** (15 error): position, velocity, attitude, accelerometer bias, gyroscope bias. Nominal
  state in double; covariance as float U-D factors (`P = U diag(d) Uᵀ`).
- **Initialization**
  1. First 1 s of IMU (must be near static): roll/pitch from the mean specific force, initial
     gyroscope bias from the mean angular rate.
  2. Attitude is then integrated from the gyroscope until two fixes 0.5–1.5 s apart show ≥ 3 m/s.
  3. 12 filters start at yaw hypotheses 30° apart (position = fix, velocity = fix displacement / dt).
  4. After 10 fixes the hypothesis with the lowest summed innovation negative log-likelihood
     (Mahalanobis term + log det) is kept.
- **Initial σ** (named constants in `ins_fusion.cc`): position from the fix's covariance, velocity
  1 m/s, roll/pitch 0.05 rad, yaw 0.3 rad (about half the hypothesis spacing), accelerometer bias
  0.3 m/s², gyroscope bias 0.02 rad/s.
- **Propagation**: the nominal state every IMU sample: attitude `R ← R exp((ω − b_g) dt)`, velocity
  Euler, position trapezoidal. The covariance once 0.05 s have elapsed (INSLIB's 20 Hz, about every
  2nd sample at 29 Hz), over the elapsed time, with Thornton's modified weighted Gram–Schmidt
  (`kalman_udu_predict`) on `Φ = I + F dt` and 21 noise inputs. Process noise is a density,
  scaled by dt: accelerometer 0.2 m/s²/√Hz and gyroscope 0.01 rad/s/√Hz (vibration measured on
  `mobili_2`), bias walks 2e-3 / 2e-4, plus INSLIB's extra random walk on position 0.01 m/√s,
  velocity 5e-4 m/s/√s and attitude 1e-3 rad/√s. INSLIB's bias defaults (σ 0.03 m/s², walks
  3e-5 / 2e-6) made tracking and the outage tail worse on `mobili_2`.
- **Updates** (Bierman, sequential scalar rows; `R` diagonal):
  - **GPS position**: `R = diag(σ_h², σ_h², σ_v²)` from `sensor::GpsCovariance(satellite count)`:
    fix (> 20) 0.05 / 0.1 m, float (11–20) 0.5 / 1.0 m, single 7.5 / 50 m / (n − 3). Fixes with
    < 4 satellites or repeating the previous lat/lon are dropped. Skipped while stationary.
  - **Altitude gate**: χ² (1 dof, 99.9 %, 10.83); a failing fix is applied horizontally only, until
    5 in a row are dropped. No horizontal gate.
  - **ZUPT**: zero velocity (σ 0.05 m/s) on every IMU sample while the wheel speed is < 0.1 m/s and
    ≤ 0.5 s old.
  - **Vertical velocity prior** (`--constrain_vertical_velocity`, off by default): world vertical
    velocity ≈ 0 (σ 0.3 m/s) while moving.
- **Timing**: a fix is applied to the state at the last IMU sample: up to one IMU period (33 ms)
  of error. No lever arm. A backwards IMU timestamp is dropped. A gap over 0.5 s (INSLIB's
  `max_prediction_time_sec`) is not integrated: yaw selection restarts from the last attitude and
  gyroscope bias.
- **Not used**: wheel speed as a speed measurement, GPS velocity, non-holonomic constraints, ZARU.
- **Numerics**: fixed-size Eigen and C arrays, no heap in the per-sample path. The KFCore calls are
  C11; the wrapper is C++ with Eigen and Sophus.

## Candidates from INSLIB

See [INSLIB options](INSLIB-Options#what-twowheelins-could-use) for what to adopt next.

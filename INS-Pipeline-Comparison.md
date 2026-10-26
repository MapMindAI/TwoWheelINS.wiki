# INS pipeline comparison: TwoWheelINS, KF-GINS, INSLIB

How the three GNSS/INS filters compared in [INS comparison results](INS-Comparison-Results)
work. KF-GINS (GPL-3.0) and INSLIB (AGPL-3.0) are not GPL-2.0-compatible, so neither is vendored or
linked here: they were built and run outside the repo.

| | Source | Language | License |
|---|---|---|---|
| TwoWheelINS | `fusion/ins_fusion.cc` on `ikfom/` | C++17, Eigen, Sophus, glog | GPL-2.0-only |
| [KF-GINS](https://github.com/i2Nav-WHU/KF-GINS) | `src/kf-gins/` (commit `8291a93`) | C++14, Eigen | GPL-3.0 |
| [INSLIB](https://github.com/jnz/INSLIB) | `src/` + `KFCore/c/` (commit `4aa8040`) | C11, no deps | AGPL-3.0 |

## TwoWheelINS (`InsFusion` on `ikfom`)

Iterated error-state Kalman filter on manifolds (IKFoM).

- **Frames**: world = UTM (easting, northing, altitude) of the first usable fix's zone, treated as
  flat: no earth rotation, no transport rate. Body = raw IMU axes; no mount calibration needed.
- **State** (18 nominal / 17 error DOF): position, rotation (SO3), velocity, gyroscope bias,
  accelerometer bias, gravity direction (S2, magnitude fixed at 9.8099 m/s²).
- **Initialization**
  1. First 1 s of IMU: roll/pitch from the mean specific force.
  2. Attitude is then integrated from the gyroscope until two fixes 0.5–1.5 s apart show
     ≥ 3 m/s.
  3. 12 filters start at yaw hypotheses 30° apart (position = fix, velocity = fix displacement / dt).
  4. After 10 fixes the hypothesis with the lowest summed innovation negative log-likelihood is
     kept.
- **Propagation** (every IMU sample): first-order (Euler) integration on the manifold;
  `P = F P Fᵀ + (dt·F_w) Q (dt·F_w)ᵀ` with dense 17×17 matrices. `Q` is a per-sample variance
  (accelerometer 1.0 m/s², gyroscope 0.05 rad/s, bias 1e-2 / 1e-3), not a noise density.
- **GPS update**: position only, `R = diag(σ_h², σ_h², σ_v²)` by a fix status derived from the
  satellite count n (`GpsCovariance`): fix (> 20) 0.05 / 0.1 m, float (11–20) 0.5 / 1.0 m, single
  7.5 / 50 m / (n − 3). Iterated (≤ 4 iterations, stop at
  |dx| < 1e-3). Applied before the next IMU sample, so up to one IMU period (33 ms) of timing error.
  Fixes with < 4 satellites or repeating the previous lat/lon are dropped; no innovation gate,
  no lever arm.
- **Not used**: wheel speed (read but not fused), GPS velocity, non-holonomic constraints.
- **Numerics**: double. State and covariance are fixed-size Eigen; the update uses dynamic
  (heap-allocated) matrices; `CHECK` from glog in the update path.

## KF-GINS (`GIEngine`)

Classical loosely coupled EKF, following Niu & Chen's INS course.

- **Frames**: navigation = local-level NED with full earth model (WGS84, normal gravity with height
  term, earth and transport rate, Coriolis). Body = front-right-down (FRD); the caller must rotate
  the IMU into it.
- **State**: nominal position as latitude/longitude/height, NED velocity, attitude quaternion.
  Error state is 21: position (NED m), velocity, attitude (phi-angle), gyroscope bias,
  accelerometer bias, gyroscope scale, accelerometer scale. All bias and scale errors are
  first-order Gauss–Markov processes sharing one correlation time.
- **Initialization**: none internal. The config must give initial position, velocity, roll/pitch/yaw
  and the standard deviation of every state.
- **Mechanization**: takes angle and velocity increments. Two-sample coning and sculling
  correction, velocity → position → attitude order, earth/transport rate at the half step.
- **Propagation** (every IMU sample): `Φ = I + F·dt`;
  `Qd = (Φ G Qc Gᵀ Φᵀ + G Qc Gᵀ)·dt/2`; `P = Φ P Φᵀ + Qd`, all dense 21×21.
- **GNSS update**: position with lever arm, `R` from the reported std. A fix between two IMU
  samples splits the increment at the fix time: propagate, update, propagate the rest. Joseph-form
  covariance update, feedback after every update. No innovation gate or outlier rejection.
- **Numerics**: double. Covariance and all propagation matrices are `Eigen::MatrixXd`, so every step
  heap-allocates several 21×21 matrices. `std::exit` on a negative covariance diagonal.

## INSLIB (`nav_suite`)

Embedded-oriented navigation suite: an INS error-state filter plus attitude-only filters running
alongside.

- **Architecture**: `nav_suite` runs the INS filter (15 states here; 18 with magnetometer bias) and
  an IMU-only attitude filter (ARS, 5 states). A magnetometer AHRS and a barometric altitude filter
  exist but stay idle without those sensors. The output takes attitude from the best available
  filter. Modes are FULL (INS aided within 2 s), COASTING, ATTITUDE_ONLY and NONE.
- **Frames**: local NED relative to an origin (float), absolute latitude/longitude/height kept in
  double. Body = FRD; the caller supplies the mount (`imu.mount_rpy_deg`) or pre-rotated data.
- **State** (15 error): position, velocity, attitude error (psi), accelerometer bias, gyroscope bias.
- **Initialization**
  1. IMU samples are buffered until a GNSS fix passes the entry gate for a 5 s dwell. The default
     gate is σ ≤ 2 m horizontal / 3 m vertical position and ≤ 0.25 / 0.30 m/s velocity.
  2. Roll/pitch come from the median specific force, or from the ARS.
  3. Yaw starts unknown (σ = π) without a magnetometer.
  4. In automotive mode the GNSS course pulls yaw in after initialization.
- **Propagation**: strapdown every IMU sample, with earth and transport rate, Coriolis, a
  second-order specific-force rotation term, and Somigliana gravity cached every 100 m. Covariance
  is propagated at most every 0.05 s (about every 2nd sample at 30 Hz). It is stored as U·D·Uᵀ and
  propagated with Thornton's modified weighted Gram–Schmidt.
- **Updates** (sequential scalar Bierman; correlated R is decorrelated first):
  - GNSS position and velocity, with lever arm and delay compensation from a state history buffer
    (≤ 500 ms).
  - Course-over-ground yaw above 2 m/s (σ floored at 5°).
  - Lateral non-holonomic constraint while coasting.
  - Automatic ZUPT/ZARU at standstill.

  Every channel goes through a χ² test that inflates R rather than dropping the measurement.
- **Robustness**: NaN/time-jump screening, IMU-loss timeout with re-arm, dead-reckoning limit,
  covariance health checks.
- **Numerics**: float32 except geodetic coordinates. No heap, statically sized (about 52 KB
  `ins_t`, 57 KB `nav_suite_t`). Documented worst-case stack is 13 KB for `nav_suite_update`.

## Side by side

| | TwoWheelINS | KF-GINS | INSLIB |
|---|---|---|---|
| Error states | 17 | 21 | 15 (+5 ARS) |
| Navigation frame | flat UTM | NED, full earth model | NED, full earth model |
| IMU mount | not needed (raw axes) | caller rotates to FRD | config or caller |
| Initialization | static leveling + 12 yaw hypotheses | external, all states | auto: leveling + GNSS gate, yaw from course |
| Mechanization | Euler, single sample | two-sample coning/sculling | single sample + 2nd-order terms |
| Covariance propagation | dense, every sample | dense, every sample | UDU, ≤ 20 Hz |
| Measurements | GPS position | GNSS position | GNSS position + velocity, course yaw, NHC, ZUPT/ZARU |
| Measurement timing | applied at next IMU sample | interpolated to fix time | delay-compensated history |
| Outlier handling | satellite count, repeated fix | none | χ² downweighting |
| Iterated update | yes (≤ 4) | no | no |
| Precision | double | double | float (double for lat/lon) |
| Heap in per-sample path | yes (update) | yes (every step) | no |

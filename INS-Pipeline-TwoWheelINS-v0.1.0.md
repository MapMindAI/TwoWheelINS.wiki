# TwoWheelINS v0.1.0 pipeline (ikfom)

Part of [INS pipeline comparison](INS-Pipeline-Comparison). Code: tag
[`v0.1.0`](https://github.com/MapMindAI/TwoWheelINS/tree/v0.1.0), `fusion/ins_fusion.cc` on
`ikfom/` (GPL-2.0-only). The ikfom filter was removed after this release when the repo moved to
BSD-3-Clause; it was replaced by the [KFCore filter](INS-Pipeline-TwoWheelINS). Don't bring its code back.

Iterated error-state Kalman filter on manifolds (IKFoM).

- **Frames**: world = UTM (easting, northing, altitude) of the first usable fix's zone, absolute
  (no local origin), treated as flat: no earth rotation, no transport rate. Body = raw IMU axes; no
  mount calibration needed.
- **State** (18 nominal / 17 error DOF): position, rotation (SO3), velocity, gyroscope bias,
  accelerometer bias, gravity direction (S2, magnitude fixed at 9.8099 m/s²).
- **Initialization**: same as the current pipeline: 1 s static leveling, gyroscope integration
  until two fixes show ≥ 3 m/s, 12 yaw hypotheses 30° apart, best summed innovation negative
  log-likelihood after 10 fixes.
- **Propagation** (every IMU sample): first-order (Euler) integration on the manifold;
  `P = F P Fᵀ + (dt·F_w) Q (dt·F_w)ᵀ` with dense 17×17 matrices. `Q` is a per-sample variance
  (accelerometer 1.0 m/s², gyroscope 0.05 rad/s, bias 1e-2 / 1e-3), not a noise density, so the
  tuning depends on the IMU rate.
- **Updates** (iterated, ≤ 4 iterations, stop at |dx| < 1e-3):
  - **GPS position**: `R` from the satellite count, same table as now (fix 0.05 / 0.1 m, float
    0.5 / 1.0 m, single 7.5 / 50 m / (n − 3)). < 4 satellites or repeated lat/lon dropped. Skipped
    while stationary.
  - **Altitude gate**: χ² (1 dof, 10.83); a failing fix gets altitude variance 1e8 m² instead of
    being split, until 5 in a row.
  - **ZUPT**: zero world velocity (σ 0.05 m/s) while the wheel speed is < 0.1 m/s.
  - **Vertical velocity prior**: always on, world vertical velocity ≈ 0 (σ 0.3 m/s), horizontal
    σ 1e3 m/s.
- **Timing**: a fix is applied at the last IMU sample (≤ 33 ms error). No lever arm.
- **Numerics**: double. State and covariance are fixed-size Eigen; the update uses dynamic
  (heap-allocated) matrices; `CHECK` from glog in the update path.

## Differences to the current pipeline

| | v0.1.0 (ikfom) | current (KFCore) |
|---|---|---|
| Update | iterated, dense | single pass, sequential scalar Bierman |
| Gravity | S2 state | constant, not estimated |
| Process noise | per-sample variance | density × dt |
| Covariance | double, dense | float U-D |
| Origin | absolute UTM (~1e6 m) | first fix |
| Altitude outlier | variance inflated to 1e8 m² | altitude row dropped |
| Vertical velocity prior | always on | flag, off by default |
| Heap in update / glog | yes | no |

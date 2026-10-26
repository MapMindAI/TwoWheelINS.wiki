# INS pipeline comparison

How the GNSS/INS filters compared in [INS comparison results](INS-Comparison-Results) work.
KF-GINS (GPL-3.0) and INSLIB (AGPL-3.0) are copyleft, so neither is vendored or linked here:
`benchmark/` fetches and runs them outside the repo.

| Pipeline | Source | Language | License | Details |
|---|---|---|---|---|
| TwoWheelINS (current) | `fusion/` on `third_party/kfcore/` | C++17 + C11 KFCore, Eigen, Sophus | BSD-3-Clause | [TwoWheelINS](INS-Pipeline-TwoWheelINS) |
| TwoWheelINS v0.1.0 | `fusion/` on `ikfom/` (tag `v0.1.0`, removed after) | C++17, Eigen, Sophus, glog | GPL-2.0-only | [TwoWheelINS v0.1.0 (ikfom)](INS-Pipeline-TwoWheelINS-v0.1.0) |
| [KF-GINS](https://github.com/i2Nav-WHU/KF-GINS) | `src/kf-gins/` (commit `8291a93`) | C++14, Eigen | GPL-3.0 | [KF-GINS](INS-Pipeline-KF-GINS) |
| [INSLIB](https://github.com/jnz/INSLIB) | `src/` + `KFCore/c/` (commit `4aa8040`) | C11, no deps | AGPL-3.0 | [INSLIB](INS-Pipeline-INSLIB), [INSLIB options](INSLIB-Options) |

## Major differences

- **Filter core.** v0.1.0 iterates the update on a manifold (IKFoM). KF-GINS is a textbook dense
  EKF. INSLIB and current TwoWheelINS keep the covariance as float U-D factors (KFCore,
  Thornton/Bierman), which is what makes a float32 embedded port stable.
- **Earth model.** Both TwoWheelINS versions work in a flat local UTM frame: constant gravity, no
  earth rate. KF-GINS and INSLIB mechanize in NED with the full earth model, which matters for
  navigation-grade IMUs and not for a vibrating MEMS on a two-wheeler.
- **IMU mount.** TwoWheelINS runs in raw IMU axes and finds yaw from GPS with 12 yaw hypotheses.
  KF-GINS and INSLIB need the IMU in front-right-down: a mount calibration, or the caller rotates
  the data.
- **Initialization.** TwoWheelINS: 1 s static leveling, then yaw hypotheses once moving at 3 m/s.
  KF-GINS: none, the config supplies every state. INSLIB: automatic leveling + GNSS quality gate,
  yaw from GNSS course in automotive mode.
- **Measurements.** TwoWheelINS fuses GPS position plus a wheel-speed standstill ZUPT. KF-GINS fuses
  GNSS position only. INSLIB fuses GNSS position and velocity, course yaw, a lateral non-holonomic
  constraint, auto ZUPT/ZARU and optional magnetometer, barometer, speed, range and local position.
- **Outliers.** TwoWheelINS gates only the altitude. KF-GINS has none. INSLIB downweights every
  channel by a χ² test and grades GNSS quality with start/stop hysteresis.
- **Cost.** KF-GINS heap-allocates dense 21×21 matrices every step. INSLIB and current TwoWheelINS
  have no heap in the per-sample path; INSLIB also predicts the covariance at only 20 Hz.

## Side by side

| | TwoWheelINS | TwoWheelINS v0.1.0 | KF-GINS | INSLIB |
|---|---|---|---|---|
| Filter | ESKF, U-D (KFCore) | iterated ESKF on manifold | EKF, dense | ESKF, U-D (KFCore) |
| Error states | 15 | 17 (incl. S2 gravity) | 21 (incl. scale factors) | 15 (+3 mag, +5 ARS) |
| Navigation frame | flat local UTM | flat UTM | NED, full earth model | NED, full earth model |
| IMU mount | not needed | not needed | caller rotates to FRD | config or caller |
| Initialization | leveling + 12 yaw hypotheses | leveling + 12 yaw hypotheses | external, all states | auto: leveling + GNSS gate, yaw from course |
| Mechanization | Euler attitude, trapezoidal position | Euler on manifold | two-sample coning/sculling | single sample + 2nd-order terms |
| Covariance propagation | U-D, every sample | dense, every sample | dense, every sample | U-D, ≤ 20 Hz |
| Measurements | GPS position, wheel ZUPT, opt. vertical velocity | GPS position, wheel ZUPT, vertical velocity | GNSS position | GNSS pos + vel, course yaw, NHC, ZUPT/ZARU, + optional sensors |
| Measurement timing | at the last IMU sample | at the last IMU sample | interpolated to fix time | delay-compensated history |
| Outlier handling | altitude χ² drop | altitude χ² inflate | none | χ² downweighting, all channels |
| Lever arm | no | no | yes | yes |
| Precision | double nominal, float covariance | double | double | float (double lat/lon) |
| Heap in per-sample path | no | yes (update) | yes (every step) | no |

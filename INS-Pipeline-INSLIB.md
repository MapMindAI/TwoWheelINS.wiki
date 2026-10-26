# INSLIB pipeline (`nav_suite`)

Part of [INS pipeline comparison](INS-Pipeline-Comparison). Code:
[INSLIB](https://github.com/jnz/INSLIB) `src/` + `KFCore/c/` (commit `4aa8040`, AGPL-3.0), run by
`benchmark/run_inslib.sh`. Every tuning knob is classified in [INSLIB options](INSLIB-Options).

Embedded-oriented navigation suite: an INS error-state filter plus attitude-only filters running
alongside.

- **Architecture**: `nav_suite` runs the INS filter (15 states here; 18 with magnetometer bias) and
  an IMU-only attitude filter (ARS, 5 states). A magnetometer AHRS and a barometric altitude filter
  exist but stay idle without those sensors. The output takes attitude from the best available
  filter. Modes are FULL (INS aided within 2 s), COASTING, ATTITUDE_ONLY and NONE.
- **Frames**: local NED relative to an origin (float), absolute latitude/longitude/height kept in
  double. Body = FRD; the caller supplies the mount (`imu.mount_rpy_deg`) or pre-rotated data.
- **State** (15 error): position, velocity, attitude error (psi), accelerometer bias, gyroscope bias.
- **Initialization** (details: [INSLIB auto-initialization](INSLIB-Auto-Initialization))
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

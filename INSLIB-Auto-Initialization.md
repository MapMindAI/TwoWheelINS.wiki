# INSLIB auto-initialization

Sub page of [INSLIB pipeline](INS-Pipeline-INSLIB). How `ins_options_t.auto_init` starts and
restarts the filter, read from [`src/ins.c`](https://github.com/jnz/INSLIB/blob/main/src/ins.c) and
[`src/nav_suite.c`](https://github.com/jnz/INSLIB/blob/main/src/nav_suite.c) at `main`, commit
`e07dd0c`. Function names are given so the code can be found; option defaults are in
[INSLIB options](INSLIB-Options).

## 1. States

| State | Flags | Output | Left by |
|---|---|---|---|
| collecting | `is_collecting`, `!is_initialized` | none (`INS_EPOCH_DROPPED`) | bootstrap in `ins_autoinit_try` |
| running (3D) | `is_initialized`, `gnss_quality_ok` | yes once `ins_is_ready` | re-arm (section 8) |
| frozen | `is_initialized`, coasting expired | held, `ins_is_ready` false | next usable fix → `ins_reacquire` |
| dead | neither flag | none | external `ins_init()` |

`ins_init()` with `auto_init` (default off) enters collecting; the `llh`/`rpy`/`vel` in `ins_init_t`
are placeholders.

## 2. Collecting (`ins_predict_step` → `ins_autoinit_push`)

Every epoch while collecting:

1. Cache the latest magnetometer sample (`autoinit_mag`) and plausible barometer sample (`autoinit_baro`).
2. Update the GNSS entry run (`ins_track_gnss_entry_dwell`, section 4).
3. Push the IMU sample, minus the initial biases (`ins_init_t`, or the carried ones after a re-arm),
   into the leveling buffer (`ins_level_window_push`). The buffer holds the newest
   `INS_AUTOINIT_SAMPLES_MAX` = 64 samples.
4. Try the bootstrap (`ins_autoinit_try`).

`ins_autoinit_try` starts the filter on the first epoch that passes, in this order:

| # | Check | Default |
|---|---|---|
| 1 | this epoch carries a GNSS position that passes the entry gate (or a local position) | section 4 |
| 2 | the entry dwell is satisfied (`ins_entry_dwell_satisfied`) | 5 s, ≥ 1 fix/s |
| 3 | newest buffered IMU sample within `max_prediction_time_sec` of the fix | 0.5 s |
| 4 | ≥ 3 IMU samples in the leveling window (`ins_level_window_solve`) | 0.1 s |

Stillness is not required.

## 3. Roll and pitch (`ins_level_window_solve`)

- Window: samples within `auto_init_window_sec` (0.1 s) of the newest buffered sample.
- Roll/pitch from the per-axis **median** specific force: `roll = atan2(−f_y, −f_z)`,
  `pitch = atan2(f_x, √(f_y² + f_z²))` (body FRD).
- Quasi-static if max |ω| ≤ `auto_init_static_gyr_rps` (0.04 rad/s) **and**
  | |median f| − g | ≤ `auto_init_static_acc_mps2` (0.2 m/s²).
- Not quasi-static: the bootstrap still runs; roll/pitch σ = max(`rpy_init_stddev_rad`,
  `auto_init_moving_rpy_stddev_rad`) = max(5°, 15°), counted in `diag.n_autoinit_moving`.
- An `att_hint` with roll and pitch σ > 0 replaces the leveling result; σ = max(roll σ, pitch σ).
- The window estimates no gyro bias.

At a 30 Hz IMU the 0.1 s window holds 3–4 samples, the minimum the solver accepts.

## 4. GNSS entry gate and dwell

Entry gate (`ins_gnss_entry_quality_ok`), on the reported σ:

| Field | Default |
|---|---|
| `gnss_start_max_horizontal_pos_stddev_m` / `_vertical_pos_` | 2 m / 3 m (vertical ignored with barometric height) |
| `gnss_start_max_horizontal_vel_stddev_mps` / `_vertical_vel_` | 0.25 / 0.30 m/s, checked only if velocity is offered |

A position is mandatory; a position-only receiver can start. A local position always passes.

Dwell (`ins_track_gnss_entry_dwell`, `ins_entry_dwell_satisfied`):

- A run starts at the first passing fix and counts passing fixes.
- It restarts on a failing fix, a gap > `INS_GNSS_INIT_MAX_GAP_SEC` (2 s) or a backwards timestamp.
  Epochs without aiding leave it alone.
- Satisfied when the run is ≥ `gnss_init_dwell_sec` (5 s) old **and** holds ≥
  round(5 s × `INS_GNSS_INIT_MIN_RATE_HZ` 1 Hz) = 5 fixes.
- `gnss_init_dwell_disable` skips it (start on the first passing fix).

The benchmark loosens the gate to 3 m / 15 m / 2 / 2 m/s (`benchmark/ins_benchmark.py`).

## 5. Position, velocity, yaw

**Yaw** (`ins_autoinit_yaw`), first source that applies:

| # | Source | Yaw σ |
|---|---|---|
| 1 | `m->yaw` (dual antenna, external pose) | its σ |
| 2 | `att_hint` yaw (σ > 0) | its σ |
| 3 | tilt-compensated magnetometer vs `magnetic_n` (this epoch, or cached ≤ 0.5 s old); skipped inside a dip-pole zone | `rpy_init_stddev_rad[2]` = 5° |
| 4 | unknown: yaw = 0 | `INS_YAW_UNKNOWN_STDDEV` = π (180°) |

With unknown yaw, `automotive_mode` pulls yaw in after the start (`ins_fuse_gnss_course_yaw`): course
over ground `atan2(v_E, v_N)` above `automotive_min_speed_mps` (2 m/s), σ = max(σ_v / speed, 5°),
residual wrapped to ±π, one linearized update per fix. There is no multi-hypothesis search.

**Position**: the fix, stepped back along the lever arm `gnss_leverarm_b` rotated by the bootstrap
attitude. With unknown yaw only the vertical lever arm component is applied. A fresh start makes the
fix the n-frame origin; after a re-arm the carried origin is kept if the fix is within
2 km + 300 m/s × outage of the last position (`ins_autoinit_origin_carry_usable`).

**Velocity**: the GNSS velocity, if this epoch carries one that passes the fusion gate, minus the
lever-arm term `R (ω × l)`. Otherwise zero.

**Height source**: barometric if a barometer sample ≤ 2 s old was seen while collecting, else GNSS.
Latched for the filter instance.

## 6. Initial covariance (`ins_finalize_init`)

Diagonal; then `ins_apply_gyr_bias_hint` overwrites hinted gyro-bias axes.

| State | Cold start | After a carry re-arm |
|---|---|---|
| position | `pos_init_stddev_m` 10 m (not the fix σ) | same |
| velocity | `vel_init_stddev_mps` 1 m/s (also when velocity was set to 0) | same |
| roll, pitch | 5°; ≥ 15° if moving; or hint σ | same |
| yaw | section 5 | same |
| accelerometer bias | `acc_bias_init_mps2` ± 0.03 m/s² | carried value ± min(3 × last σ, 0.03 m/s²) |
| gyroscope bias | `gyr_bias_init_rps` ± 1°/s; hint ± min(hint σ, max(prior, 1°/s)) | carried value ± min(3 × last σ, 1°/s) |
| magnetometer bias (18-state) | 0 ± `mag_bias_init_stddev_ut` | carried, same rule |

"Last σ" is the worst axis of the running filter at exit (`INS_DEFAULT_BIAS_CARRY_STDDEV_INFLATION` = 3).

## 7. Readiness (`ins_is_ready`)

True when all hold:

- initialized and `gnss_quality_ok`;
- coasting not expired (`max_deadreckoning_sec`, 10 s), unless `allow_unlimited_deadreckoning`;
- more than `INS_MIN_KALMAN_EPOCHS_UNTIL_READY` = 4 covariance predictions (one per
  `kalman_update_dt_sec` 0.05 s);
- ≥ `INS_MIN_RUNTIME_UNTIL_READY_MS` = 1.5 s since the bootstrap.

Both constants are compile time (`ins.h`). Until ready, `nav_suite` reports the magnetometer AHRS,
else the ARS attitude.

## 8. Re-arm and re-acquisition

| Trigger | Detected in | Action | Carried into the next bootstrap |
|---|---|---|---|
| non-finite or negative covariance/state | health check → `ins_fail_health` | `ins_rearm_collecting` | nothing |
| GNSS fails the stop gate for `gnss_stop_dwell_sec` (10 s, summed over epochs that offer aiding, ≤ 2 s per step) | `ins_track_gnss_mode_gates` → `ins_fail_gnss_quality` | `ins_rearm_with_carry` | IMU + mag biases, n-frame origin, baro datum |
| no IMU for `imu_loss_timeout_sec` (0.2 s) | `ins_imu_lost` → `ins_fail_imu_loss` | `ins_rearm_with_carry` | same |
| forward time jump > `max_prediction_time_sec` (0.5 s) | `ins_predict_step` → `ins_fail_imu_loss` | `ins_rearm_with_carry` | same |
| 50 consecutive epochs > 500 ms in the past (time source restarted) | `ins_predict_step` | `ins_rearm_collecting` | nothing |
| no position aiding for `max_deadreckoning_sec` (10 s) | `ins_dr_expired` | freeze; next fusable fix → `ins_reacquire` | not a re-arm (below) |

Every re-arm empties the leveling buffer and the mag/baro caches and resets the dwell, so the 5 s
entry dwell is earned again. Stop gate defaults: 5 m / 7 m / 0.4 / 0.5 m/s.

`auto_reacquire_disable` (or `auto_init` off): health, IMU-loss and time-jump failures leave the
filter dead; a GNSS quality loss keeps it running with `ins_is_ready` false until the entry dwell
passes again.

**Re-acquisition** (`ins_reacquire`) needs only the fusion gate, not the entry gate or dwell:

- position and velocity are overwritten from the fix with the fix σ (velocity σ 30 m/s if none);
- attitude and IMU biases are kept, their σ grown by the process noise over the frozen time,
  capped at the initial priors (`ins_inflate_frozen_states`);
- yaw σ is reset to π unless `att_hint` carries a yaw (`ins_reacquire_reset_yaw`);
- an `att_hint` roll/pitch and gyro bias replace the kept ones, without the bootstrap cap.

## 9. `nav_suite` seeding through `att_hint`

`nav_suite_build_att_hint` fills `att_hint` on every epoch before `ins_predict_step`:

- **Source**: the magnetometer AHRS if initialized, else the ARS. Roll/pitch and gyro-bias σ are
  inflated ×10 (`NAV_SUITE_ATT_HINT_STDDEV_INFLATION`). Yaw only from the AHRS; the ARS yaw has no σ.
- **Static hint** (`nav_suite_set_init_att_hint`): used only before the first bootstrap, then cleared.
- **Heading carry** (`nav_suite_update_yaw_carry`, `nav_suite_carried_yaw`): while the INS is ready
  with yaw σ ≤ 15°, latch INS yaw and ARS yaw. While the INS is not ready, hint
  yaw = latched INS yaw + ARS yaw change since the latch, σ = √(σ_latch² + (10 σ_bgz Δt)²); dropped
  once σ > 30°.

Without a magnetometer (the benchmark) the bootstrap therefore takes ARS roll/pitch and gyro bias,
and a re-arm or re-acquisition can recover yaw from the heading carry.

## Compared to TwoWheelINS

| | INSLIB | TwoWheelINS |
|---|---|---|
| Roll/pitch | median of 0.1 s, any motion (σ widened to 15°) | mean specific force over the first 1 s, must be near static |
| Gyro bias | prior or carried; ARS hint under `nav_suite` | mean angular rate over the same 1 s |
| Start trigger | gated fix after 5 s dwell at ≥ 1 fix/s | two fixes 0.5–1.5 s apart showing ≥ 3 m/s |
| Yaw | external / AHRS / magnetometer, else σ = 180° and course aiding | 12 hypotheses 30° apart, lowest summed innovation NLL after 10 fixes |
| Velocity | GNSS velocity, else 0 ± 1 m/s | fix displacement / dt |
| GNSS quality gate | entry and stop gates with hysteresis | none |
| Restart | re-arm with bias + origin carry; frozen re-acquisition | none |

Worth borrowing for a two-wheeler with single-solution GPS and no magnetometer:

- **Entry dwell before the yaw hypotheses**: start them only after ~5 s of fixes passing a σ gate at
  ≥ 1 Hz with no gap > 2 s, so a bad first fix cannot pick the winning hypothesis.
- **Re-arm with gyro-bias carry**: on a time jump, IMU gap or divergence, restart initialization
  with the gyro bias kept (σ = 3 × last σ, capped at the prior), skipping the 1 s static phase.
- **Leveling while moving**: on a re-arm, level from the median specific force with roll/pitch σ ≥ 15°
  instead of waiting for standstill.
- **Heading carry**: latch yaw when σ ≤ 15°, advance it by integrated gyro yaw, and seed a restart
  with it until σ > 30°; a short restart then needs no 12-way search.
- **Readiness hold**: report no pose for ~1.5 s after a start.

Not worth it here: the magnetometer and barometer paths, and a single σ = 180° linearized yaw
pulled in by course aiding, which our hypothesis search already replaces.

## Unclear in the code

- The comment on `ins_autoinit_try` asks for "a quasi-static IMU window", but the code starts on a
  moving window and only widens σ.
- The `auto_reacquire_disable` doc in `ins.h` names health and time-jump resets; the code also
  applies it to GNSS quality loss and IMU loss.
- Bootstrap velocity needs the GNSS velocity in the same epoch as the position; otherwise the filter
  starts at 0 ± 1 m/s even when moving. The code does not say whether this is intended.

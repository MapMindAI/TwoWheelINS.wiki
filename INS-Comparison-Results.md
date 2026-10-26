# INS comparison results on `mobili_2`

TwoWheelINS, KF-GINS and INSLIB run on the same MOKUKU record. Pipelines are described in
[INS pipeline comparison](INS-Pipeline-Comparison); embedded feasibility is in
[ESP32-S3 feasibility](ESP32-S3-Feasibility). Accuracy runs are from 2026-10-26 (status-based
GPS σ); compute runs from 2026-10-24.

**Bottom line**
- With GPS available all three track the fixes to within about 1–2 m (median).
- In 10 s GPS outages INSLIB drifts least (median 14 m after 10 s), but extrapolating the last GPS
  velocity (no IMU) beats all three. On this record the IMU does not yet help dead reckoning.
- INSLIB and TwoWheelINS cost about the same host CPU per step. KF-GINS costs 2–3×.

## Data

`data/mobili_2.record` covers 754.5 s on a two-wheeler at 4–6 m/s:

- IMU at 28.8 Hz (25–30 Hz jitter, 236 ms max gap), 22325 samples, 612 removed as corrupt by
  `RemoveCorruptImuSamples`.
- GPS at 1 Hz with 803 fixes, 750 usable (≥ 4 satellites, not repeated).
- Satellite counts are mostly 6–9. The record carries ground speed but no GPS course or velocity.
- The `status` field does not change the scatter (status 0: 0.33 m, status 1: 0.35 m), so it is not
  used.
- Each fix's scatter around a quadratic fit through its ±4 neighbours shrinks with the satellite
  count n, roughly as 1/(n − 3):

  | Satellites | 5 | 6 | 7 | 8 | 9 | 10 |
  |---|---|---|---|---|---|---|
  | Fixes | 11 | 58 | 213 | 258 | 149 | 41 |
  | Horizontal scatter σ (m, per axis) | 0.73 | 0.42 | 0.38 | 0.31 | 0.23 | 0.33 |

IMU noise measured on the record is 3.1°/s gyroscope and 1.4 m/s² accelerometer per sample. That is
vibration, about 3.5× and 1.6× INSLIB's defaults. The run was not static at the start (gyroscope
σ = 0.45 rad/s in the first 5 s).

There is no ground truth: GPS is the only reference.

## Setup

All three get the same cleaned IMU samples and the same usable fixes. The lever arm is zero.

GPS σ per fix comes from a fix status derived from the satellite count n. The record's own `status`
field is not used.

| Status | Satellites | Fixes here | σ horizontal | σ vertical |
|---|---|---|---|---|
| fix | > 20 | 0 | 0.05 m | 0.1 m |
| float | 11–20 | 3 (0.4 %) | 0.5 m | 1.0 m |
| single | 4–10 | 747 (99.6 %) | 7.5 m / (n − 3) | 50 m / (n − 3) |
| none | < 4 | dropped | | |

- **Fix and float** σ are typical RTK accuracies. The labels are synthetic, since this receiver is not
  RTK, so they matter once a receiver reports real RTK status.
- **Single** follows the fit above: 7.5 / 50 m at 4 satellites, 1.5 / 10 m at the median of 8,
  1.07 / 7.1 m at 10. The fit fixes the shape. The scale keeps the earlier constant 1.5 / 10 m at
  8 satellites, because the receiver smooths its output and the absolute error is not observable
  without ground truth.

How each pipeline gets it:

- **TwoWheelINS**: `GpsCovariance` in `fusion/ins_fusion.cc`.
- **KF-GINS**: the same σ per fix in its GNSS file. Its format has no status field, so σ is its only
  quality input.
- **INSLIB**: the same σ per fix in its NED covariance, which is what its filter uses. The status
  also goes into `gnss.csv`'s quality column (RTKLIB numbering) and the satellite count into its
  num_sv column, but only INSLIB's reports read those. Its fusion limits are widened so that every
  fix with ≥ 4 satellites is fused.

| | Input | Initial state | Tuning |
|---|---|---|---|
| TwoWheelINS | record as is (`ins_fusion_main`) | own (leveling + yaw hypotheses) | as committed |
| KF-GINS | IMU increments in vehicle FRD, GNSS position | GPS fix at 503.7 s, velocity from neighbouring fixes, yaw = course − 30° (best of 12 offsets by GPS residual), roll/pitch 0 | ARW 34°/√h, VRW 16 m/s/√h (measured), bias 1000°/h / 0.5 m/s², scale 1 % |
| INSLIB | IMU in vehicle FRD, GNSS position + velocity | auto (`init: auto`) | measured PSD, `automotive_mode`, lateral constraint, entry/exit gates widened to this receiver |

- **Vehicle frame (KF-GINS, INSLIB)**: down from the mean specific force over the run. Forward from
  fitting horizontal specific force to GPS along-track acceleration, then turned 40° by KF-GINS's
  median heading error. That fit is weak (correlation 0.25), so the mount is approximate.
- **INSLIB GNSS velocity**: receiver ground speed along the central-difference GPS track, σ = 1 m/s.
  Only INSLIB uses velocity.
- **INSLIB gates**: with its default entry gate (≤ 3 m vertical, ≤ 0.25 m/s velocity σ) INSLIB never
  leaves attitude-only mode on this receiver.

## Accuracy

### Full GPS (from 534 s)

| | Horizontal distance to GPS fix, median / p95 / max (m) | Heading − GPS course, median / p95 (deg) |
|---|---|---|
| TwoWheelINS | 1.95 / 6.18 / 20.9 | 80.2 / 171.1 |
| KF-GINS | 0.69 / 2.29 / 5.9 | 50.0 / 77.5 |
| INSLIB | 0.76 / 2.94 / 8.3 | 4.6 / 19.4 |

- Distance to GPS shows how closely a filter follows its own input, not accuracy.
- Heading − course is measured only at fixes faster than 3 m/s. A two-wheeler's heading equals its
  course up to side slip.
- TwoWheelINS's heading drifts through a full 360° over the run.
- INSLIB fuses the course directly, so its small heading error is expected.
- The three trajectories differ from each other by 1.0–1.5 m (median).
- With the constant σ of 1.5 / 10 m the medians were 2.01 / 0.65 / 0.72 m and the heading medians
  74.8° / 51.3° / 4.4°. The status-based σ barely changes the result on this record, because most
  fixes have 7–9 satellites.

### Trajectory plots (full GPS)

All attitudes are the vehicle FRD frame in NED. TwoWheelINS's IMU attitude is turned into the vehicle
frame with the same mount that KF-GINS and INSLIB use, so the three are directly comparable.

![Vehicle attitude: roll, pitch, yaw](images/ins_rotation_full.png)

- **Roll and pitch** agree within a few degrees for all three. Their common offsets come from the
  shared mount estimate.
- **Yaw**:
  - INSLIB follows the GPS course after it starts aiding yaw at about 570 s.
  - KF-GINS holds a steady offset that grows to about 60° by the end.
  - TwoWheelINS drifts through a full turn.

![Translation: track and offset from each GPS fix](images/ins_translation_full.png)

- On the map scale the three tracks lie on the GPS fixes.
- The offsets from each fix show that TwoWheelINS deviates most: up to 8 m east and 20 m north at
  about 1030 s.

![Height](images/ins_height_full.png)

- All three follow the GPS altitude. Its σ is 6–7× the horizontal σ.
- TwoWheelINS and KF-GINS overshoot on the climb near 660 s and around 1035 s.
- INSLIB is smoother and lags.

### 10 s GPS outages

GPS was removed in 11 windows of 10 s, one starting every 60 s from 560 s. The error is the
horizontal distance to the removed fixes, after the full 10 s.

| Outage start (s) | Speed (m/s) | TwoWheelINS | KF-GINS | INSLIB | Constant velocity (no IMU) |
|---|---|---|---|---|---|
| 560 | 0.3 | 8.4 | 11.2 | 9.5 | 1.6 |
| 620 | 5.1 | 11.8 | 17.4 | 14.3 | 33.2 |
| 680 | 1.0 | 20.9 | 14.5 | 14.3 | 2.0 |
| 740 | 4.4 | 24.3 | 10.6 | 8.4 | 8.4 |
| 800 | 5.0 | 4.0 | 9.8 | 7.6 | 4.7 |
| 860 | 5.8 | 16.1 | 31.7 | 5.2 | 5.3 |
| 920 | 4.0 | 107.6 | 99.8 | 100.2 | 17.2 |
| 980 | 5.0 | 81.6 | 77.8 | 15.6 | 0.9 |
| 1040 | 4.2 | 74.4 | 73.2 | 30.4 | 6.3 |
| 1100 | 4.9 | 93.7 | 81.9 | 56.9 | 9.3 |
| 1160 | 1.4 | 43.2 | 4.0 | 4.0 | 11.1 |
| **median** | | 24.3 | 17.4 | 14.3 | **6.3** |
| **mean** | | 44.2 | 39.3 | 24.2 | **9.1** |

"Constant velocity" extrapolates the last two fixes before the outage.

### Is the IMU usable?

Integrating this IMU makes dead reckoning worse for every filter. Two raw-data checks point at the
data rather than at any one filter:

- **Gyroscope vs. GPS turns**: rate about the gravity axis, integrated over 10 s, correlates only 0.79
  with the GPS heading change, with a gain of about 0.76 instead of 1.
- **Accelerometer vs. GPS speed changes**: horizontal specific force correlates at most 0.25 with GPS
  along-track acceleration.

A rigidly mounted IMU would show both clearly. Candidates to check: mount rigidity, timestamp
jitter, the 2.7 % corrupt samples, and accelerometer scale (|f| ≈ 9.4–9.7 m/s² at rest).

## Compute

- **Host**: Intel i7-10750H (2.6 GHz base, turbo enabled), Linux 6.8.
- **Pinning**: every process pinned to one core (`taskset -c 2`); all three are single-threaded.
- **Builds**: `-O2` for all timing harnesses. TwoWheelINS with `bazel -c opt`; KF-GINS's own app
  is CMake Release (`-O3`).
- **Method**: harnesses load the data into memory first, then time each filter call. A step is one
  IMU sample plus any GNSS update applied with it. Best of 5 passes.
- **GPS σ**: compute was measured with the earlier constant σ. Per-fix σ changes only the values in
  R, not the work per step.

### Per-step time

| | IMU-only step mean / p99 / max (µs) | GNSS step mean / p99 / max (µs) | Filter total, 754 s record (ms) |
|---|---|---|---|
| TwoWheelINS | 9.9 / 105 / 110 | 35.0 / 370 / 377 | 235 |
| KF-GINS | 22.6 / 27 / 79 | 37.2 / 61 / 69 | 488 (735 s processed) |
| INSLIB | 9.5 / 22 / 58 | 19.6 / 36 / 49 | 214 |

TwoWheelINS's p99/max come from the yaw-hypothesis phase (12 filters for the first 10 fixes). In
steady state it costs 8 µs per IMU step and 31 µs per GPS step (median).

### Operation counts

Measured with hardware counters (`perf stat`, `fp_arith_inst_retired.*`, user space). The counters
are differenced against a data-loading-only run, so file parsing is excluded.

| | FP ops / step | Precision | FP ops/s at data rate | Instructions / step | Host cycles / step |
|---|---|---|---|---|---|
| TwoWheelINS | 42.3 k | double | 1.22 M | 74 k | 24 k |
| KF-GINS | 116.5 k | double | 3.35 M | 179 k | 61 k |
| INSLIB | 14.6 k | single (+88 double) | 0.42 M | 59 k | 20.5 k |

- Packed SSE operations are counted per element.
- sqrt and division count as one operation each. libm functions (sin, atan2, …) count the
  arithmetic they execute.
- At about 30 Hz the workloads are 0.4–3.4 MFLOP/s: six orders of magnitude below "TOPS".

### Whole process (file I/O included, best of 3)

| | Wall (s) | User CPU (s) | Peak RSS (MB) |
|---|---|---|---|
| TwoWheelINS (`ins_fusion_main`) | 0.30 | 0.30 | 6.6 |
| KF-GINS (`KF-GINS`, writes 3 result files) | 0.58 | 0.55 | 5.1 |
| INSLIB (C `replay`, `-O2`) | 0.21 | 0.20 | 3.1 |

### Filter memory and code size

| | Filter object | Heap | Code, aarch64 `-O2` `.text` |
|---|---|---|---|
| TwoWheelINS | 5.4 KB | 12 × 5.2 KB during yaw selection, plus update temporaries | ≈ 290 KB of objects (template-heavy, includes duplicates) + glog |
| KF-GINS | 1.3 KB | 6.3 KB covariance and noise, plus about five 21×21 temporaries per step | 74 KB |
| INSLIB | 57 KB (`nav_suite_t`) | none | 120 KB (15 KB is the magnetic model) |

## Reproducing

The KF-GINS and INSLIB harnesses are modified copies of their GPL-3.0 / AGPL-3.0 sources, so they
are not in this repo. The steps:

1. Build both libraries.
2. Convert the record:
   - KF-GINS: `t, dθ, dv` text in the vehicle FRD frame plus a GNSS position file.
   - INSLIB: `imu.csv` and `gnss.csv` (with velocity) plus a `config.yaml`.
3. Run KF-GINS with its YAML config and INSLIB with `tools/replay.py --dump-solution`.
4. Compare in UTM against the cleaned GPS fixes.

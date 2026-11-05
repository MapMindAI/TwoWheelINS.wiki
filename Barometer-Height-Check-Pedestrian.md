# Barometer height check: pedestrian

Can the barometer of the [WT901BC](https://wit-motion.yuque.com/wumwnr/docs/ge9s4f) IMU in the long IMU records (type `04`, [binary record format](https://github.com/MapMindAI/TwoWheelINS/blob/main/doc/binary_record_format.md)) measure height changes? Three walks over known floors ([benchmark datasets](Benchmark-Datasets#barometer-records) `benchmark/datasets/<name>/record.bin`) answer this: two indoors (elevator and stairs in a 17-floor building) and one outdoors (stairs, with GPS). Drives in a car are in [Barometer height check: car](Barometer-Height-Check-Car).

**Result:** yes. The same floor reads the same height to within ±0.15 m across visits and records, a full trip from the ground floor to 17F and back closes to within 0.25 m, and outdoors the barometer closes the loop to within 0.4 m while GPS altitude drifts 12.5 m.

## Sensor

The recorder logs a WitMotion [WT901BC](https://wit-motion.yuque.com/wumwnr/docs/ge9s4f) (TTL/232): accelerometer, gyroscope, magnetometer and barometer in one module, read over UART. Datasheet values, with the barometer converted to height at 1 Pa ≈ 8.8 cm (101 kPa, 30 °C):

| Sensor | Range | Resolution | Noise | Other |
|---|---|---|---|---|
| Accelerometer | ±16 g | 0.0005 g/LSB | 0.75–1 mg RMS (100 Hz bandwidth) | bias ±20–40 mg; 1 kHz sampling |
| Gyroscope | ±2000 °/s | 0.061 °/s/LSB | 0.028–0.07 °/s RMS (100 Hz bandwidth) | bias ±0.5–1 °/s; 1 kHz sampling |
| Magnetometer | ±2 G | 0.0667 mG/LSB | | |
| Barometer | 300–1100 hPa | | 0.5 Pa RMS ≈ 4 cm (standard mode) | relative accuracy ±0.06 hPa ≈ ±0.5 m |

Output rate is 0.2–200 Hz (default 10 Hz); these records run at 50 Hz. The records hold pressure in whole pascals, so 1 Pa (8.8 cm) quantization adds to the 0.5 Pa noise.

## Method

- Height from pressure with the hypsometric equation, `h = R·T/g · ln(p_ref / p)` (dry air, `R = 287.05 J/(kg·K)`, `T` = mean sensor temperature of the record). `pressure_to_relative_height` in `tools/barometer_height.py`.
- Pressure arrives at 50 Hz with 1 Pa resolution (≈ 8.8 cm); the curves show the 1 s mean.
- Indoors, height is relative to the mean of the ground-floor stops; outdoors, to the start.
- Collection notes (floors, elevator or stairs) come from the person who walked; the phase times are read off the pressure curve.

| Record | Length | Collection |
|---|---:|---|
| [`barometer_elevator-17f`](https://github.com/MapMindAI/TwoWheelINS/tree/main/benchmark/datasets/barometer_elevator-17f) | 146 s | Elevator: 17F → G → 17F → G |
| [`barometer_stairs-elevator-17f`](https://github.com/MapMindAI/TwoWheelINS/tree/main/benchmark/datasets/barometer_stairs-elevator-17f) | 423 s | Stairs G → 7F, elevator 7F → G, elevator G → 17F, stairs 17F → G |
| [`barometer_outdoor-stairs-gps`](https://github.com/MapMindAI/TwoWheelINS/tree/main/benchmark/datasets/barometer_outdoor-stairs-gps) | 267 s | Outdoor stairs, up and down twice; GPS at 1 Hz |

## barometer_elevator-17f: elevator

![barometer_elevator-17f height](images/barometer/barometer_elevator-17f.png)

| Segment | Time (s) | Height / change | Rate |
|---|---:|---:|---:|
| 17F stop | 2–26 | +65.55 m | |
| elevator ↓ | 28–58 | −65.0 m | 2.2 m/s |
| G stop | 59–66 | +0.12 m | |
| elevator ↑ | 66–96 | +64.7 m | 2.2 m/s |
| 17F stop | 97–104 | +65.53 m | |
| elevator ↓ | 105–136 | −64.5 m | 2.1 m/s |
| G stop | 138–146 | −0.12 m | |

## barometer_stairs-elevator-17f: stairs and elevator

![barometer_stairs-elevator-17f height](images/barometer/barometer_stairs-elevator-17f.png)

| Segment | Time (s) | Height / change | Rate |
|---|---:|---:|---:|
| start | 0–2 | +1.00 m | |
| stairs ↑ | 2–88 | +24.6 m | 0.29 m/s |
| 7F stop | 90–115 | +25.50 m | |
| elevator ↓ | 116–131 | −25.1 m | 1.7 m/s |
| G stop | 132–140 | +0.04 m | |
| elevator ↑ | 141–171 | +64.8 m | 2.2 m/s |
| 17F stop | 172–179 | +65.52 m | |
| stairs ↓ | 179–404 | −66.1 m | 0.29 m/s |
| G stop | 406–422 | −0.04 m | |

The walk starts 1.0 m above the ground-floor elevator level: the stairs start from a different spot than the elevator lobby.

## barometer_outdoor-stairs-gps: outdoor stairs with GPS

![barometer_outdoor-stairs-gps height](images/barometer/barometer_outdoor-stairs-gps.png)

GPS altitude is shifted to match the barometer at the first fix; colour is the satellite count (13–19, float solutions by `GpsCovariance`). Repeated positions (half of the 2 Hz GPS records) are dropped, leaving 268 fixes.

| | Barometer | GPS |
|---|---:|---:|
| 1st top (56 s) | +12.56 m | ≈ +8 m |
| bottom between (120 s) | +0.10 m | ≈ +4 m |
| 2nd top (186 s) | +12.32 m | ≈ +13 m |
| end (267 s) | −0.41 m | +13.1 m |
| GPS − barometer | | std 4.7 m, range −8.4…+13.7 m |

GPS error does not improve with more satellites: the median |GPS − barometer| is 3.5 m with 13–15 satellites and 3.1 m with 18–19.

### Local accuracy: flat stages

The stairs have four flat landings (L1–L4) between the ground (G) and the top. A stage is a stretch where the vertical speed (1 s mean) stays below 0.12 m/s for at least 1.5 s; the accelerometer shows walking on every landing, not standing. This finds 20 stages over the four passes. The bottom turnaround after down 1 has no flat stage (it reads +0.18 m).

![barometer_outdoor-stairs-gps stages](images/barometer/barometer_outdoor-stairs-gps_stages.png)

| Stage | up 1 | down 1 | up 2 | down 2 | Spread | Spread, drift removed |
|---|---:|---:|---:|---:|---:|---:|
| G | +0.02 m | | | −0.33 m | 0.35 m | 0.33 m |
| L1 | +2.54 m | +2.60 m | +2.25 m | +2.03 m | 0.57 m | 0.30 m |
| L2 | +5.06 m | +5.20 m | +4.86 m | +4.50 m | 0.69 m | 0.34 m |
| L3 | +7.25 m | +7.37 m | +7.01 m | +6.85 m | 0.52 m | 0.25 m |
| L4 | +9.83 m | +9.83 m | +9.34 m | +8.96 m | 0.87 m | 0.51 m |
| top | +12.54 m | | +12.31 m | | 0.23 m | 0.12 m |

![barometer_outdoor-stairs-gps stage comparison](images/barometer/barometer_outdoor-stairs-gps_stage_compare.png)

- **Within a minute the landings agree to 0.15 m.** Up 1 and down 1 read each landing within 0.14 m; L4 reads 9.83 m both times.
- **The second round reads lower.** Up 2 is 0.2–0.5 m below up 1 and down 2 is 0.4–0.9 m below. A linear drift of −0.16 m/min, fitted together with one height per stage, explains most of it; the remaining deviation from each stage mean is 0.14 m RMS, worst 0.32 m (L4, down 2).
- **The drift is not weather or temperature.** −0.16 m/min is pressure rising 1.8 Pa/min, about ten times a typical weather change, and the sensor temperature stays at 31.1–31.4 °C. Wind on the outdoor stairs is a candidate; L4 drops more than the other landings in round 2, so the drift is not a pure function of time.
- **Flight heights repeat to about ±0.15 m**: L1–L2 2.47–2.60 m and L2–L3 2.16–2.35 m (the shortest flight in every pass). L3–L4 shrinks steadily from 2.58 to 2.11 m.
- GPS cannot confirm that each pass crossed a landing at the same spot: its horizontal position at the landings wanders over more than 15 m.

## Height quality

| Property | Measured | From |
|---|---|---|
| Noise at a stop (50 Hz, per sample) | std 0.07–0.16 m (0.8–1.8 Pa); datasheet 0.5 Pa RMS plus 1 Pa quantization, the rest is movement during the stop | all stops |
| Repeatability, same floor | 17F: 65.55 / 65.53 / 65.52 m; G: ±0.12 m (datasheet relative accuracy ±0.5 m) | `barometer_elevator-17f`, `barometer_stairs-elevator-17f` |
| Repeatability across records and transport | 17F above G: 65.5 m in both records; G after the elevator and after the stairs: within 0.08 m | `barometer_elevator-17f`, `barometer_stairs-elevator-17f` |
| Loop closure | G → G: 0.24 m over 80 s and 130 m by elevator; 0.08 m over 280 s, 65 m up by elevator and 66 m down by stairs | `barometer_elevator-17f`, `barometer_stairs-elevator-17f` |
| Loop closure outdoors | −0.41 m after 267 s (GPS: +13.1 m) | `barometer_outdoor-stairs-gps` |
| Repeated outdoor climb | 12.56 vs 12.32 m | `barometer_outdoor-stairs-gps` |
| Same landing, four passes | within 0.14 m over 1 min; 0.14 m RMS over 4.5 min after removing a −0.16 m/min drift (0.25 m RMS with it) | `barometer_outdoor-stairs-gps` |
| Floor spacing | 65.5 m / 16 floors = 4.1 m; 25.5 m / 6 floors = 4.25 m | |
| Vertical speed | elevator 2.1–2.2 m/s, indoor stairs 0.29 m/s, outdoor stairs 0.17–0.25 m/s | |

**Reliable for relative height over minutes.** Noise is about 0.1 m per sample and well below that after a 1 s mean; floors are 4 m apart, so the barometer tells floors apart without ambiguity. The elevator does not bias the reading: the ground floor reads the same after the elevator and after the stairs.

**Better than GPS for height.** Outdoors the float GPS altitude wanders ±8 m and ends 12.5 m off, while the barometer closes to 0.4 m. A fusion should take its height from the barometer and use GPS only for the horizontal position.

**Limits:**

- Absolute heights are not checked: no surveyed floor heights. The scale depends on the air temperature in the equation; the sensor temperature (28–31 °C) stands in for it, and a 3 K error scales heights by 1 %.
- Weather changes pressure by about 1 hPa (≈ 8 m) over hours; these walks last at most 7 minutes. Outdoors, the reading still drifted −0.16 m/min (see [Local accuracy](#local-accuracy-flat-stages)), so a fusion should estimate a slowly varying barometer height bias, e.g. against GPS altitude over a long window.
- No test yet in wind or with the recorder in a pocket. In a car, air flow biases the reading by several metres at 60 km/h: see [Barometer height check: car](Barometer-Height-Check-Car).

Figures: `tools/barometer_height.py` reads the records; the annotated figures above are drawn from the same height with the phases marked by hand.

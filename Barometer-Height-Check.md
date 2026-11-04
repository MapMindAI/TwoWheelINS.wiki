# Barometer height check

Can the barometer in the long IMU records (type `04`, [binary record format](https://github.com/MapMindAI/TwoWheelINS/blob/main/doc/binary_record_format.md)) measure height changes? Three walks over known floors answer this: two indoors (elevator and stairs in a 17-floor building) and one outdoors (stairs, with GPS).

**Result:** yes. The same floor reads the same height to within ±0.15 m across visits and records, a full trip from the ground floor to 17F and back closes to within 0.25 m, and outdoors the barometer closes the loop to within 0.4 m while GPS altitude drifts 12.5 m.

## Method

- Height from pressure with the hypsometric equation, `h = R·T/g · ln(p_ref / p)` (dry air, `R = 287.05 J/(kg·K)`, `T` = mean sensor temperature of the record). `pressure_to_relative_height` in `tools/barometer_height.py`.
- Pressure arrives at 50 Hz with 1 Pa resolution (≈ 8.8 cm); the curves show the 1 s mean.
- Indoors, height is relative to the mean of the ground-floor stops; outdoors, to the start.
- Collection notes (floors, elevator or stairs) come from the person who walked; the phase times are read off the pressure curve.

| Record | Length | Collection |
|---|---:|---|
| `mobili_2` | 146 s | Elevator: 17F → G → 17F → G |
| `mobili_3` | 423 s | Stairs G → 7F, elevator 7F → G, elevator G → 17F, stairs 17F → G |
| `mobili_4` | 267 s | Outdoor stairs, up and down twice; GPS at 1 Hz |

## mobili_2: elevator

![mobili_2 height](images/barometer/mobili_2_height.png)

| Segment | Time (s) | Height / change | Rate |
|---|---:|---:|---:|
| 17F stop | 2–26 | +65.55 m | |
| elevator ↓ | 28–58 | −65.0 m | 2.2 m/s |
| G stop | 59–66 | +0.12 m | |
| elevator ↑ | 66–96 | +64.7 m | 2.2 m/s |
| 17F stop | 97–104 | +65.53 m | |
| elevator ↓ | 105–136 | −64.5 m | 2.1 m/s |
| G stop | 138–146 | −0.12 m | |

## mobili_3: stairs and elevator

![mobili_3 height](images/barometer/mobili_3_height.png)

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

## mobili_4: outdoor stairs with GPS

![mobili_4 height](images/barometer/mobili_4_height.png)

GPS altitude is shifted to match the barometer at the first fix; colour is the satellite count (13–19, float solutions by `GpsCovariance`). Repeated positions (half of the 2 Hz GPS records) are dropped, leaving 268 fixes.

| | Barometer | GPS |
|---|---:|---:|
| 1st top (56 s) | +12.56 m | ≈ +8 m |
| bottom between (120 s) | +0.10 m | ≈ +4 m |
| 2nd top (186 s) | +12.32 m | ≈ +13 m |
| end (267 s) | −0.41 m | +13.1 m |
| GPS − barometer | | std 4.7 m, range −8.4…+13.7 m |

GPS error does not improve with more satellites: the median |GPS − barometer| is 3.5 m with 13–15 satellites and 3.1 m with 18–19.

## Height quality

| Property | Measured | From |
|---|---|---|
| Noise at a stop (50 Hz, per sample) | std 0.07–0.16 m | all stops |
| Repeatability, same floor | 17F: 65.55 / 65.53 / 65.52 m; G: ±0.12 m | `mobili_2`, `mobili_3` |
| Repeatability across records and transport | 17F above G: 65.5 m in both records; G after the elevator and after the stairs: within 0.08 m | `mobili_2`, `mobili_3` |
| Loop closure | G → G: 0.24 m over 80 s and 130 m by elevator; 0.08 m over 280 s, 65 m up by elevator and 66 m down by stairs | `mobili_2`, `mobili_3` |
| Loop closure outdoors | −0.41 m after 267 s (GPS: +13.1 m) | `mobili_4` |
| Repeated outdoor climb | 12.56 vs 12.32 m | `mobili_4` |
| Floor spacing | 65.5 m / 16 floors = 4.1 m; 25.5 m / 6 floors = 4.25 m | |
| Vertical speed | elevator 2.1–2.2 m/s, indoor stairs 0.29 m/s, outdoor stairs 0.17–0.25 m/s | |

**Reliable for relative height over minutes.** Noise is about 0.1 m per sample and well below that after a 1 s mean; floors are 4 m apart, so the barometer tells floors apart without ambiguity. The elevator does not bias the reading: the ground floor reads the same after the elevator and after the stairs.

**Better than GPS for height.** Outdoors the float GPS altitude wanders ±8 m and ends 12.5 m off, while the barometer closes to 0.4 m. A fusion should take its height from the barometer and use GPS only for the horizontal position.

**Limits:**

- Absolute heights are not checked: no surveyed floor heights. The scale depends on the air temperature in the equation; the sensor temperature (28–31 °C) stands in for it, and a 3 K error scales heights by 1 %.
- Weather changes pressure by about 1 hPa (≈ 8 m) over hours; these walks last at most 7 minutes. Long recordings need the drift estimated, e.g. against GPS altitude over a long window.
- No test yet in wind, in vehicles, or with the recorder in a pocket, where air flow and enclosure pressure can bias the reading.

Figures: `tools/barometer_height.py` reads the records; the annotated figures above are drawn from the same height with the phases marked by hand.

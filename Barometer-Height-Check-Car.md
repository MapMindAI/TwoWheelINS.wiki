# Barometer height check: car

How does driving affect the [WT901BC](https://wit-motion.yuque.com/wumwnr/docs/ge9s4f) barometer that passed the [pedestrian check](Barometer-Height-Check-Pedestrian)? Six drives compare the recorder outside and inside a car, window open and closed, and test whether it sees two underground passes.

**Result:** speed biases the height up by several metres: about +7.5 m at 60 km/h outside the car, about half that inside. Closing the window does not remove it. At low speed the barometer reads real height changes: both underground passes read −4 m.

## Method

- Height from pressure as on the [pedestrian page](Barometer-Height-Check-Pedestrian#method) (hypsometric equation, `pressure_to_relative_height` in `tools/barometer_height.py`), 1 s mean, relative to the first second of each record.
- Runs on the same route are compared by location: each run's GPS track (interpolated to 5 Hz) is projected onto a reference run's route, moving forward only so that out-and-back routes stay apart, and height and GPS speed are averaged in 10 m bins along it.
- Collection notes (outside or inside, window, target speed) come from the person who drove.

| Record | Length | Route | Collection |
|---|---:|---|---|
| `mobili_1` | 130 s | 890 m loop | Outside the car, ~30 km/h |
| `mobili_2` | 105 s | same loop | Outside the car, ~60 km/h |
| `mobili_3` | 89 s | same loop | Inside, window open, ~60 km/h |
| `mobili_4` | 309 s | 1.9 km, two underground passes | Inside, window closed |
| `mobili_5` | 370 s | 4.2 km out and back | Inside, window closed |
| `mobili_6` | 285 s | same as 5 (starts 150 m apart) | Inside, window open |

The records are local captures, not in `benchmark/datasets/`.

## Runs 1–3: outside vs. inside the car

![car runs 1-3](images/barometer/car_runs_1_2_3_gps_axis.png)

Top: height vs. distance along run 1's route, pressure solid (left axis) and GPS altitude dashed (right axis, larger range; both zero at the first fix); middle: GPS speed; bottom: height minus run 1, and that difference against the difference in v².

| Run | Height − run 1, median | max | vs. Δv², correlation |
|---|---:|---:|---:|
| 2: outside, ~60 km/h | 3.7 m | 7.6 m | 0.92 |
| 3: inside, window open, ~60 km/h | 0.9 m | 3.5 m | 0.86 |

- **All three agree where they are slow** (start, end, the 400 m corner) and separate where one is faster.
- **The bias follows speed.** Moving air lowers the measured pressure, so height reads high. Full dynamic pressure would add v²/2g = 14 m at 60 km/h; outside the car the reading gets roughly 40 % of that, inside with the window open roughly a quarter.
- Run 1's 3 m hump follows its own speed profile, so it is partly bias too: the loop is flatter than any of the three curves.
- **GPS altitude cannot tell which is right**: the three runs disagree with each other by up to 36 m at the same place (GPS − pressure std 5.7, 9.0 and 15.0 m for runs 1, 2 and 3).

## Runs 5 vs. 6: window closed vs. open

![car runs 5 and 6](images/barometer/car_runs_5_6_gps_axis.png)

Run 5 is shifted by the median difference over the common route (0.1 m), since the two runs start 150 m apart. Dashed: GPS altitude on the right axis, as for runs 1–3.

- **The ~20 m humps are real**: they appear at mirrored positions on the way out (1300 m) and back (3000 m) in both runs, at constant speed. GPS altitude shows them too, but at 10–43 m and with the two runs up to 40 m apart (GPS − pressure std 8.6 m for both).
- **Where speeds match (500–1000 m) the runs agree within 1 m**; elsewhere the difference follows the speed difference (correlation 0.87). On the return, run 5 (window closed, ~80 km/h) reads up to 4 m above run 6 (window open, ~55 km/h).
- **Closing the window does not remove the bias.** A joint fit of a per-bin terrain height plus `k · v²` per run gives k = 1.07 m per 100 m²/s² closed (3.0 m at 60 km/h) and 1.58 open (4.4 m at 60 km/h), residual 0.40 m RMS. The same fit on runs 1–3 gives 0.98 and 2.10 for runs 1 and 2, which share a condition, so treat k as accurate to about a factor of two.

## Run 4: underground passes

![car run 4](images/barometer/car_run_4_gps_axis.png)

Grey bands are GPS outages (no fixes for more than 5 s), where the car is underground. GPS altitude (grey dots) is on the right axis.

| Pass | Time | Height, median | min | 10 s before |
|---|---:|---:|---:|---:|
| 1 | 79–130 s | −3.80 m | −4.44 m | −0.24 m |
| 2 | 250–295 s | −4.07 m | −4.79 m | −1.63 m |

- **Both passes read about 4 m down** and return to about 0 m in between; the second starts lower because the ramp begins before GPS drops out.
- GPS altitude swings over ±20 m on the same drive and cannot show the change.
- The record ends at −1.2 m, 70 m from where it started.

## Why speed raises the height

Air flow changes the pressure the sensor reads by `Cp · q`, with dynamic pressure `q = ½ρv²` (160 Pa at 60 km/h and 33 °C) and a pressure coefficient `Cp` set by where the sensor sits in the flow:

| Sensor exposure | Pressure read | Height read |
|---|---|---|
| Port facing into the wind (pitot) | static + q, higher | lower |
| Air flowing past the port: roof, sides, wake of a car or body | static + Cp·q, Cp < 0 | higher |

**From pressure to height.** With scale height `H = R·T/g` (8960 m at 33 °C) and `p0 = ρ·R·T`, a small change `Δp` moves the computed height by

```
Δh = H·ln(p0 / (p0 + Δp)) ≈ −H·Δp/p0 = −Δp/(ρg) = −Cp · v²/(2g)
```

The bias is linear in v² and independent of air density: the log adds `H·(Δp/p0)²/2` ≈ 1 cm at 60 km/h, and compressibility (Mach 0.05) 0.06 %. Full dynamic pressure (Cp = −1) gives 14.2 m at 60 km/h, i.e. 5.10 m per 100 m²/s², so a fitted `k` converts to `Cp = −k / 5.10`:

| Run | Condition | k (m per 100 m²/s²) | Cp |
|---:|---|---:|---:|
| 1 | outside, ~30 km/h | 0.98 | −0.19 |
| 2 | outside, ~60 km/h | 2.10 | −0.41 |
| 3 | inside, window open | 1.42 | −0.28 |
| 6 | inside, window open | 1.58 | −0.31 |
| 5 | inside, window closed | 1.07 | −0.21 |

- **Outside the car** the recorder sits where the flow speeds up around the car body, so pressure is below ambient. The fitted Cp of −0.2 to −0.4 is typical for flow along a car body; runs 1 and 2 share a condition but differ by 2×, so the values are rough. Aircraft call this static-source position error and calibrate it out.
- **Inside the car** cabin pressure settles between its openings. An open side window sits in a low-pressure zone and pulls air out of the cabin, which is why smoke leaves through it. With windows closed the cabin vents through extractor vents near the back, also in low pressure, while the ventilation inlet at the base of the windshield sees high pressure; the balance depends on the car and the fan. Run 5 shows it still ends up below ambient.
- **Evidence without surveyed heights:** the difference between runs follows the difference in v² (correlation 0.86–0.92), runs agree where their speeds match, and the 20 m humps on runs 5/6 appear in both directions at constant speed.
- **Cleaner test, not yet done:** on a flat straight road, accelerate from 0 to 60 km/h, hold, then stop. A speed bias makes the height jump several metres within 1–2 s of each speed change and return at the stop, faster than any terrain change. Driving both directions cancels wind.

## Speed compensation

Subtracting the bias, `h_comp = h − k·v²` with GPS speed `v` and `k = −Cp/(2g)`, should make runs on the same route agree. Spread is each run's RMS deviation from the per-bin mean of the runs (max: largest gap between two runs); runs 5/6 keep the median-offset alignment.

![car speed compensation](images/barometer/car_speed_compensation.png)

| Compensation | Runs 1–3 rms / max | Runs 5–6 rms / max |
|---|---:|---:|
| None | 1.90 / 7.6 m | 0.97 / 4.8 m |
| Cp = −0.3, not fitted | 1.00 / 4.1 m | 0.54 / 3.0 m |
| One k fitted on all five runs (Cp −0.30) | 1.01 / 4.1 m | 0.54 / 3.0 m |
| k fitted on the other route only | 1.19 / 4.7 m | 1.10 / 5.8 m |
| One k per condition, fitted on all runs | 0.52 / 2.8 m | 0.41 / 2.7 m |

- **One k halves the spread on both routes**, and Cp = −0.3 without fitting does as well as the fitted value.
- **k does not transfer between conditions.** The loop is mostly outside the car (Cp −0.50 fitted on it alone), the out-and-back inside (Cp −0.23); each route's k overcorrects or undercorrects the other.
- **One k per condition leaves 0.4–0.5 m RMS**: Cp −0.48 outside, −0.33 window open, −0.22 window closed. It is fitted on the same runs it is scored on (three values for five runs).
- **Corrected terrain**: the out-and-back humps are 15–16 m, not 20 m; both runs start about 3 m lower because they were already at 45–50 km/h in their first second. The loop is flat within about ±1.5 m. Run 2 keeps a 2.7 m hump near 500 m that `k·v²` does not explain.

![car run 4 speed compensation](images/barometer/car_speed_compensation_run_4.png)

Run 4 with the window-closed k: the street-level humps at 30–50 km/h drop from +3.5 m to +1.5 m. Underground there is no GPS speed, so the −4 m passes stay uncompensated; the car is slow there.

## Conclusions

- **At low speed the barometer gives reliable relative height in a car**, enough to tell an underground level from the street.
- **Above about 40 km/h a fusion must handle the speed bias**: model it as `k · v²`, start from Cp ≈ −0.3 (k ≈ 1.5 m per 100 m²/s²) and estimate `k` online, since it depends on mounting and window; or inflate the barometer noise with speed.
- Absolute pressure across runs is not compared: weather and start location differ, so each run is relative to its own start.

Figures: a script in the analysis session (not in the repo) reads the records with `tools/barometer_height.py`.

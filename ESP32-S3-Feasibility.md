# Running the INS on an ESP32-S3

Estimate of whether TwoWheelINS, KF-GINS or INSLIB can run in real time on an ESP32-S3. The workload
numbers come from [INS comparison results](INS-Comparison-Results). Nothing was run on the
chip: the soft-float cost below is an assumption to check with a microbenchmark on hardware.

**Verdict**

| | Real time at 30 Hz? | What it takes |
|---|---|---|
| INSLIB | yes, about 1–2 % of one core | nothing technical; the AGPL-3.0 license rules it out for our firmware |
| TwoWheelINS (current C++) | marginal, 26–77 % of one core; GPS steps overrun the 33 ms IMU period | the planned C11 float port, which would bring it to about 1–3 % |
| KF-GINS | no, 70–210 % of one core | a float rewrite exploiting sparsity; GPL-3.0 also rules out reuse |

## The chip

ESP32-S3 per Espressif's datasheet:

- **CPU**: two Xtensa LX7 cores at up to 240 MHz.
- **Memory**: 512 KB internal SRAM, optional external PSRAM, 4–16 MB flash on common modules.
- **FPU**: single precision only. Double precision runs in software (libgcc soft-float).
- **SIMD**: the vector extension targets integer DSP/AI and does not help a float Kalman filter.
  There is no NPU, so TOPS is not a relevant measure. These filters need well under 10 MFLOP/s.
- **Software**: ESP-IDF (FreeRTOS, newlib) supports C11 and C++17, so Eigen compiles, but glog is
  not available.

## Method

Cycles on the ESP32-S3 are estimated from the measured host operation counts, at the actual data rate
of 28.8 Hz:

```
cycles/s ≈ single-precision ops/s × (1–4)       FPU op, with loads/stores
         + double-precision ops/s × (50–150)    soft-float call (assumption)
         + other instructions/s   × (1–2)       one x86 instruction ≈ 1–2 LX7 cycles
```

Step times scale the host step's cycles by the same ESP32/host cycle ratio. That ratio is 89–268 for
TwoWheelINS, 97–290 for KF-GINS and 3–8 for INSLIB. It is small for INSLIB because the host gains
little over an FPU on scalar float code.

## Compute load

| | Single ops/s | Double ops/s | Other instr/s | Mcycles/s | One core at 240 MHz |
|---|---|---|---|---|---|
| TwoWheelINS | 0 | 1.22 M | 1.5 M | 62–186 | **26–77 %** |
| KF-GINS | 0 | 3.35 M | 3.4 M | 171–510 | **71–212 %** |
| INSLIB | 0.42 M | 2.5 k | 1.3 M | 1.8–4.7 | **0.8–2.0 %** |

INSLIB's authors measured a 15-state UDU prediction at 593 µs on a 180 MHz Cortex-M4F
(`KFCore/README.md`, older commit). At 20 Hz that is 1.2 % of the core, the same order as the
estimate above.

## Worst-case step vs. the 33 ms IMU period

| | Typical IMU step | Typical GPS step | Worst step |
|---|---|---|---|
| TwoWheelINS | 7–21 ms | 26–77 ms | 0.3–0.9 s (yaw-hypothesis phase) |
| KF-GINS | 24–72 ms | 39–116 ms | 85–253 ms |
| INSLIB | < 1 ms | 0.6–1.5 ms | 1.5–4 ms |

A step longer than 33 ms needs an input queue and still delays the output. TwoWheelINS's 12
parallel yaw hypotheses cost 12× a normal update for the first 10 fixes.

## Memory and code size

| | RAM | Heap in per-sample path | Code (aarch64 proxy) |
|---|---|---|---|
| TwoWheelINS | 5.4 KB filter, plus about 62 KB for 12 hypotheses during initialization | yes: dynamic Eigen matrices in every GPS update | ≈ 290 KB of objects + glog + libstdc++ |
| KF-GINS | 1.3 KB + 6.3 KB heap | yes: about five 21×21 double matrices every step | 74 KB + Eigen/iostream runtime |
| INSLIB | 57 KB static, 13 KB stack | no | 120 KB (105 KB without the magnetic model) |

All three fit in 512 KB of SRAM and in flash. The Xtensa toolchain was not available for this
estimate, so code size is the aarch64 `-O2` `.text` size, a proxy only. Heap allocation at 30 Hz
risks fragmentation and non-deterministic timing in a long-running firmware.

## Precision in a float port

float32 has 24 significant bits.

- **TwoWheelINS**: UTM northing around 2.5·10⁶ m has a float resolution of 0.25 m. Positions need a
  local origin (ENU offsets) before switching to float.
- **KF-GINS**: latitude and longitude in radians have a float resolution of up to about 0.7 m.
- **INSLIB**: already keeps a float local NED plus a double origin, and uses a UDU factorization for
  float-safe covariance.

## Recommendation for TwoWheelINS

The C11 port ([AGENTS.md](https://github.com/MapMindAI/TwoWheelINS/blob/main/AGENTS.md) §1) is
the path to the ESP32-S3:

1. **Float precision, local frame**: float state and covariance, positions relative to a local
   origin, double only for the origin.
2. **No heap**: fixed-size arrays, no glog; a 3×3 gain inverse is enough for a GPS position update.
3. **Exploit sparsity**: block-sparse F, or propagate the covariance at about 10 Hz instead of every
   sample. Dense propagation dominates today.
4. **Cheaper yaw initialization**: fewer hypotheses, or seed yaw from the GPS course once moving.
5. **Measure on hardware**: per-step cycles with `esp_cpu_get_cycle_count()` on the target, to
   replace the soft-float assumption above.

With the FLOP count unchanged, moving from double to float is what takes the estimated load from
26–77 % to about 1–3 % of one core. The second core stays free for sensor I/O.

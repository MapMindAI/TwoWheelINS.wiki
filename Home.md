# TwoWheelINS wiki

Design notes for [TwoWheelINS](https://github.com/MapMindAI/TwoWheelINS). Build and usage are in the
repo `README.md`.

## INS comparison (TwoWheelINS vs KF-GINS vs INSLIB)

- [INS pipeline comparison](INS-Pipeline-Comparison): how each filter works, side by side.
  - [TwoWheelINS](INS-Pipeline-TwoWheelINS) (current, KFCore) and
    [TwoWheelINS v0.1.0](INS-Pipeline-TwoWheelINS-v0.1.0) (ikfom).
  - [KF-GINS](INS-Pipeline-KF-GINS).
  - [INSLIB](INS-Pipeline-INSLIB), with its [options classified](INSLIB-Options) and the ones
    TwoWheelINS could use, and its [auto-initialization](INSLIB-Auto-Initialization).
- [INS comparison results](INS-Comparison-Results): accuracy on `mobili_2`, time, operation counts
  and memory on one core.
- [Benchmark datasets](Benchmark-Datasets): 12 walking recordings with ground truth (CoreMap and lidar SLAM), their files and
  maps.
- [ESP32-S3 feasibility](ESP32-S3-Feasibility): whether each filter runs in real time on an
  ESP32-S3, and what the C11 port needs.

## Sensors

- [Barometer height check: pedestrian](Barometer-Height-Check-Pedestrian): height from pressure on
  elevator and stair walks over known floors, and against GPS altitude outdoors.
- [Barometer height check: car](Barometer-Height-Check-Car): speed bias outside and inside a car,
  window open or closed, and two underground passes.

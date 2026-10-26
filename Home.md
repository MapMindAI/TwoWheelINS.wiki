# TwoWheelINS wiki

Design notes for [TwoWheelINS](https://github.com/MapMindAI/TwoWheelINS). Build and usage are in the
repo `README.md`.

## INS comparison (TwoWheelINS vs KF-GINS vs INSLIB)

- [INS pipeline comparison](INS-Pipeline-Comparison): how each filter works, side by side.
- [INS comparison results](INS-Comparison-Results): accuracy on `mobili_2`, time, operation counts
  and memory on one core.
- [ESP32-S3 feasibility](ESP32-S3-Feasibility): whether each filter runs in real time on an
  ESP32-S3, and what the C11 port needs.

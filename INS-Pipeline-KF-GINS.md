# KF-GINS pipeline (`GIEngine`)

Part of [INS pipeline comparison](INS-Pipeline-Comparison). Code:
[KF-GINS](https://github.com/i2Nav-WHU/KF-GINS) `src/kf-gins/` (commit `8291a93`, GPL-3.0), run by
`benchmark/run_kfgins.sh`.

Classical loosely coupled EKF, following Niu & Chen's INS course.

- **Frames**: navigation = local-level NED with full earth model (WGS84, normal gravity with height
  term, earth and transport rate, Coriolis). Body = front-right-down (FRD); the caller must rotate
  the IMU into it.
- **State**: nominal position as latitude/longitude/height, NED velocity, attitude quaternion.
  Error state is 21: position (NED m), velocity, attitude (phi-angle), gyroscope bias,
  accelerometer bias, gyroscope scale, accelerometer scale. All bias and scale errors are
  first-order Gauss–Markov processes sharing one correlation time.
- **Initialization**: none internal. The config must give initial position, velocity, roll/pitch/yaw
  and the standard deviation of every state.
- **Mechanization**: takes angle and velocity increments. Two-sample coning and sculling
  correction, velocity → position → attitude order, earth/transport rate at the half step.
- **Propagation** (every IMU sample): `Φ = I + F·dt`;
  `Qd = (Φ G Qc Gᵀ Φᵀ + G Qc Gᵀ)·dt/2`; `P = Φ P Φᵀ + Qd`, all dense 21×21.
- **GNSS update**: position with lever arm, `R` from the reported std. A fix between two IMU
  samples splits the increment at the fix time: propagate, update, propagate the rest. Joseph-form
  covariance update, feedback after every update. No innovation gate or outlier rejection.
- **Numerics**: double. Covariance and all propagation matrices are `Eigen::MatrixXd`, so every step
  heap-allocates several 21×21 matrices. `std::exit` on a negative covariance diagonal.

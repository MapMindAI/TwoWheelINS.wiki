# Benchmark datasets

Real recordings with ground truth from the looper CoreMap global maps, built by
`benchmark/make_datasets.py` into `benchmark/datasets/<name>/`. Only the lens bags record the
front camera IMU, so all five are indoor walks in the same office.

| Dataset | IMU | Ground truth | Path | Largest gap in ground truth | GPS fixes | Height range |
|---|---|---|---|---|---|---|
| [indoor-office_20260811_133205](#indoor-office_20260811_133205) | 304 s | 300 s, 649 poses | 153 m | 12.3 s | 249 | 0.16 m |
| [indoor-office_20260811_133749](#indoor-office_20260811_133749) | 272 s | 263 s, 562 poses | 162 m | 19.7 s | 214 | 0.18 m |
| [indoor-office_20260811_134400](#indoor-office_20260811_134400) | 124 s | 114 s, 315 poses | 111 m | 3.2 s | 111 | 0.21 m |
| [indoor-office_20260811_134658](#indoor-office_20260811_134658) | 132 s | 121 s, 321 poses | 110 m | 6.6 s | 115 | 0.54 m |
| [indoor-office_20260811_135008](#indoor-office_20260811_135008) | 113 s | 109 s, 291 poses | 105 m | 4.4 s | 102 | 0.66 m |

## Files

| File | Contents |
|---|---|
| `imu.txt` | `t_s ax ay az gx gy gz` (m/s², rad/s) from `/camera/camera/imu` at 400 Hz, timestamped with the header stamps. The frame is `camera_camera_imu_optical`, whose axes are the same as `camera_camera_left`. |
| `gps.txt` | `t_s x y z` (m): the `gt.txt` position at 1 Hz, linearly interpolated, in the ground-truth world frame (z up). It has no noise, because the benchmark run adds noise. Samples whose neighbouring ground-truth poses are more than 2 s apart are skipped. |
| `gt.txt` | TUM `t_s x y z qx qy qz qw`: world from `camera_camera_imu`, the IMU pose in the axes of `imu.txt`. It is the map's `base_poses.txt` (world from `camera_camera_left`) moved 4.8 cm by the `camera_camera_imu → camera_camera_left` offset from `/tf_static`; the rotation is identity, and the header keeps the offset. |

Checks on all five sets:
- Rotating the IMU's resting gravity into the world frame gives (0, 0, 9.8) ±0.1 m/s².
- The gyro matches the ground-truth rotation rate to about 0.013 rad/s (median), at a time offset of 0.

## Not included

| Source | Reason |
|---|---|
| `nansha_multi_camera` (2 bags) | no IMU topic recorded |
| `scene0_outdoor/daytime` (3 bags) | only the back camera IMU is recorded; `dbot_20261026T093305Z` also has no ground truth |
| `lens` `104140`, `133023` | no ground truth (33 s bags) |

## Maps

Top-down view of each map's `point_cloud.ply`, with points above the trajectory plus 1 m (the
ceiling) removed. The ground truth is red, the start green and the end blue. The black bar is 5 m.
133205 and 133749 have small zigzags in the ground truth, so treat it as noisy at the decimetre level there.

### indoor-office_20260811_133205

![indoor-office_20260811_133205](images/datasets/indoor-office_20260811_133205.png)

### indoor-office_20260811_133749

![indoor-office_20260811_133749](images/datasets/indoor-office_20260811_133749.png)

### indoor-office_20260811_134400

![indoor-office_20260811_134400](images/datasets/indoor-office_20260811_134400.png)

### indoor-office_20260811_134658

![indoor-office_20260811_134658](images/datasets/indoor-office_20260811_134658.png)

### indoor-office_20260811_135008

![indoor-office_20260811_135008](images/datasets/indoor-office_20260811_135008.png)

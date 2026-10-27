# Benchmark datasets

Walking recordings with ground truth, built by `benchmark/make_datasets.py` into
`benchmark/datasets/<name>/` (43 MB). Two sources:

- **CoreMap**: looper rosbags with a camera IMU; ground truth is the CoreMap global map's
  `base_poses.txt` (camera poses, about 3 Hz), moved to the IMU with the `/tf_static` chain.
  - `lens` (5, indoor office): front camera IMU `/camera/camera/imu`. **About 25 % of the IMU is
    missing**, in 1 s chunks every 2–4 s; the header stamps are right, the samples are not in the
    bag.
  - `scene0_outdoor/daytime` (2): back camera IMU `/back/camera/camera/imu`, complete. It sits
    22 cm from the front left camera, turned 180° about y.
- **unilidar** (13, outdoor): `/unilidar/imu` (about 235 Hz) and the lidar SLAM's
  `unilidar_imu_trajectory.proto.bin`: lidar keyframes filled with this IMU, at IMU stamps. The SLAM
  world is rotated to put gravity on +z (0.2–8.8° per session), and its first and last 0.5 s are
  dropped: the first poses can be tens of degrees off.

| Dataset | Source, ground truth | IMU | IMU length | IMU gaps > 0.5 s | Ground truth | Path | Median speed | Largest ground-truth gap | GPS fixes | Height range |
|---|---|---|---|---|---|---|---|---|---|---|
| [indoor-office_20260811_133205](#indoor-office_20260811_133205) | lens, CoreMap | front camera | 304 s | 74 | 300 s | 152 m | 0.5 m/s | 12.3 s | 249 | 0.2 m |
| [indoor-office_20260811_133749](#indoor-office_20260811_133749) | lens, CoreMap | front camera | 272 s | 70 | 263 s | 161 m | 0.9 m/s | 19.7 s | 214 | 0.2 m |
| [indoor-office_20260811_134400](#indoor-office_20260811_134400) | lens, CoreMap | front camera | 124 s | 33 | 114 s | 111 m | 1.0 m/s | 3.2 s | 111 | 0.2 m |
| [indoor-office_20260811_134658](#indoor-office_20260811_134658) | lens, CoreMap | front camera | 132 s | 32 | 121 s | 110 m | 1.0 m/s | 6.6 s | 115 | 0.5 m |
| [indoor-office_20260811_135008](#indoor-office_20260811_135008) | lens, CoreMap | front camera | 113 s | 19 | 109 s | 105 m | 1.0 m/s | 4.4 s | 102 | 0.7 m |
| [dbot_20261023T042109Z](#dbot_20261023t042109z) | scene0, CoreMap | back camera | 183 s | 0 | 179 s | 103 m | 0.6 m/s | 2.3 s | 177 | 0.2 m |
| [dbot_20261023T043217Z](#dbot_20261023t043217z) | scene0, CoreMap | back camera | 125 s | 0 | 124 s | 71 m | 0.6 m/s | 2.3 s | 122 | 0.2 m |
| [garden_cloudy_20260715_122519_no_light](#garden_cloudy_20260715_122519_no_light) | unilidar, lidar SLAM | unilidar | 196 s | 0 | 195 s | 263 m | 1.4 m/s | – | 195 | 1.9 m |
| [garden_cloudy_20260715_122906_weak_light](#garden_cloudy_20260715_122906_weak_light) | unilidar, lidar SLAM | unilidar | 188 s | 0 | 187 s | 269 m | 1.5 m/s | – | 187 | 2.0 m |
| [garden_cloudy_20260715_124158_strong_light](#garden_cloudy_20260715_124158_strong_light) | unilidar, lidar SLAM | unilidar | 188 s | 0 | 186 s | 274 m | 1.5 m/s | – | 187 | 1.5 m |
| [garden_day_20260716_080819](#garden_day_20260716_080819) | unilidar, lidar SLAM | unilidar | 239 s | 0 | 238 s | 291 m | 1.2 m/s | – | 238 | 1.9 m |
| [grass_cloudy_20260715_123331_no_light](#grass_cloudy_20260715_123331_no_light) | unilidar, lidar SLAM | unilidar | 93 s | 0 | 92 s | 122 m | 1.3 m/s | – | 92 | 1.1 m |
| [grass_cloudy_20260715_123630_weak_light](#grass_cloudy_20260715_123630_weak_light) | unilidar, lidar SLAM | unilidar | 96 s | 0 | 95 s | 123 m | 1.3 m/s | – | 95 | 1.2 m |
| [grass_cloudy_20260715_124004_strong_light](#grass_cloudy_20260715_124004_strong_light) | unilidar, lidar SLAM | unilidar | 88 s | 0 | 86 s | 119 m | 1.4 m/s | – | 86 | 1.1 m |
| [playground_cloudy_20260715_121344_no_light](#playground_cloudy_20260715_121344_no_light) | unilidar, lidar SLAM | unilidar | 139 s | 0 | 137 s | 150 m | 1.2 m/s | – | 137 | 0.4 m |
| [playground_cloudy_20260715_121620_weak_light](#playground_cloudy_20260715_121620_weak_light) | unilidar, lidar SLAM | unilidar | 115 s | 0 | 114 s | 139 m | 1.2 m/s | – | 114 | 0.2 m |
| [playground_cloudy_20260715_124806_strong_light](#playground_cloudy_20260715_124806_strong_light) | unilidar, lidar SLAM | unilidar | 111 s | 0 | 110 s | 141 m | 1.4 m/s | – | 110 | 0.6 m |
| [playground_day_20260701_031131_A](#playground_day_20260701_031131_a) | unilidar, lidar SLAM | unilidar | 153 s | 0 | 151 s | 176 m | 1.2 m/s | – | 151 | 0.4 m |
| [playground_day_20260702_072203_color](#playground_day_20260702_072203_color) | unilidar, lidar SLAM | unilidar | 197 s | 0 | 196 s | 229 m | 1.2 m/s | – | 196 | 1.4 m |
| [sideroad_day_20260701_032435](#sideroad_day_20260701_032435) | unilidar, lidar SLAM | unilidar | 114 s | 0 | 113 s | 137 m | 1.2 m/s | – | 113 | 0.6 m |

## Files

| File | Contents |
|---|---|
| `imu.txt` | `t_s ax ay az gx gy gz` (m/s², rad/s) at 100 Hz: the mean of the IMU samples in each 10 ms window, stamped at the window end (header stamps). Windows short of samples are dropped, so the lens dropouts stay gaps. Axes of the IMU message frame (`*_imu_optical` or `unilidar_imu`). |
| `gps.txt` | `t_s x y z` (m): the `gt.txt` position at 1 Hz, linearly interpolated, in the ground-truth world frame (z up). No noise: the benchmark run adds it. Samples whose neighbouring ground-truth poses are more than 2 s apart are skipped. |
| `gt.txt` | TUM `t_s x y z qx qy qz qw`: world from IMU, in the axes of `imu.txt`, at most 100 Hz. The header says how it was made (camera-to-IMU transform for CoreMap; levelling angle for unilidar). |

## Checks

The script checks every dataset against its ground truth:

- **Gravity:** the resting specific force at the first pose, rotated to the world, is within
  0.1 m/s² of vertical for lens. Scene0 and unilidar are within about 5°. The unilidar
  accelerometer reads 9.3–9.6 m/s² at rest, a bias or scale error of the sensor.
- **Gyro:** the gyro integrated between ground-truth poses at least 0.1 s apart matches the
  ground-truth rotation to 2–5 % (lens), 9–11 % (scene0) and 9–13 % (unilidar), median. The lowest
  error is at zero time offset (scene0: within 5 ms). For unilidar, a constant rotation between IMU
  and trajectory only lowers it from 11 % to 10 %, so no extrinsic is applied.

## Not included

| Source | Reason |
|---|---|
| `nansha_multi_camera` (2 bags) | no IMU topic recorded |
| `scene0_outdoor/daytime/dbot_20261026T093305Z` | no ground truth |
| `lens` `104140`, `133023` | no ground truth (33 s bags) |

## Maps

Top-down view of each map point cloud (CoreMap `point_cloud.ply` in colour, unilidar
`unilidar_map.ply` shaded by height), with points above the trajectory plus 1 m removed. The
ground truth is red, the start green and the end blue. The black bar is 5 m. Lens 133205 and
133749 have small zigzags in the ground truth; treat it as noisy at the decimetre level there.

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

### dbot_20261023T042109Z

![dbot_20261023T042109Z](images/datasets/dbot_20261023T042109Z.png)

### dbot_20261023T043217Z

![dbot_20261023T043217Z](images/datasets/dbot_20261023T043217Z.png)

### garden_cloudy_20260715_122519_no_light

![garden_cloudy_20260715_122519_no_light](images/datasets/garden_cloudy_20260715_122519_no_light.png)

### garden_cloudy_20260715_122906_weak_light

![garden_cloudy_20260715_122906_weak_light](images/datasets/garden_cloudy_20260715_122906_weak_light.png)

### garden_cloudy_20260715_124158_strong_light

![garden_cloudy_20260715_124158_strong_light](images/datasets/garden_cloudy_20260715_124158_strong_light.png)

### garden_day_20260716_080819

![garden_day_20260716_080819](images/datasets/garden_day_20260716_080819.png)

### grass_cloudy_20260715_123331_no_light

![grass_cloudy_20260715_123331_no_light](images/datasets/grass_cloudy_20260715_123331_no_light.png)

### grass_cloudy_20260715_123630_weak_light

![grass_cloudy_20260715_123630_weak_light](images/datasets/grass_cloudy_20260715_123630_weak_light.png)

### grass_cloudy_20260715_124004_strong_light

![grass_cloudy_20260715_124004_strong_light](images/datasets/grass_cloudy_20260715_124004_strong_light.png)

### playground_cloudy_20260715_121344_no_light

![playground_cloudy_20260715_121344_no_light](images/datasets/playground_cloudy_20260715_121344_no_light.png)

### playground_cloudy_20260715_121620_weak_light

![playground_cloudy_20260715_121620_weak_light](images/datasets/playground_cloudy_20260715_121620_weak_light.png)

### playground_cloudy_20260715_124806_strong_light

![playground_cloudy_20260715_124806_strong_light](images/datasets/playground_cloudy_20260715_124806_strong_light.png)

### playground_day_20260701_031131_A

![playground_day_20260701_031131_A](images/datasets/playground_day_20260701_031131_A.png)

### playground_day_20260702_072203_color

![playground_day_20260702_072203_color](images/datasets/playground_day_20260702_072203_color.png)

### sideroad_day_20260701_032435

![sideroad_day_20260701_032435](images/datasets/sideroad_day_20260701_032435.png)

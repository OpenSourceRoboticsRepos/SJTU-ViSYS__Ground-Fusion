# CLAUDE.md

Guidance for working in this repository.

## What it is

Ground-Fusion (ICRA 2024, arXiv 2402.14308): tightly coupled RGB-D + IMU + wheel odometry + GNSS sliding-window
SLAM for ground robots, ROS 1. It extends VINS-Fusion / VINS-RGBD / VIW-Fusion / GVINS with three initialisation
methods (stationary, visual, wheel-aided), wheel anomaly detection, a wheel-aided moving consistency check (MCC)
and zero velocity updates.

## Layout

- `vins_estimator/` (package `vins`): `src/rosNodeTest.cpp` is `vins_node`; `src/estimator/estimator.cpp` holds the
  estimator; `src/estimator/parameters.cpp` reads the yaml. Results go to `<output_path>/vio.txt` (TUM format).
- `config/realsense/groundchallenge.yaml` (Ground-Challenge) and `m2dgrp.yaml` (M2DGR-plus); switches `wheel`,
  `depth`, `gnss_enable`, `w_replace` (gyro in place of wheel yaw rate), `use_mcc`, `wdetect` (wheel anomaly
  detection), `stationary_detect` (zero velocity update).
- `camera_models/`, `darknet_ros_msgs/`, `dense_map/` (colour point-cloud map), `global_fusion/` (not used).

With `multiple_thread: 1` every second image is optimised, so poses come at half the image rate.

## Build and run (upstream)

ROS Noetic + OpenCV 4, Ceres 1.14, both Sophus generations (non-template a621ff and template 1.22.10) and
`gnss_comm` in the same workspace: `catkin_make`, then `rosrun vins vins_node <yaml>` and `rosbag play <bag>`.

## Docker

- `Dockerfile`: ROS Noetic, CPU only, all of the above, plus evo.
- `docker/fetch_data.sh`: resumable download of the authors' public bags and ground truth (about 4.8 GB).
- `docker/run_demo.sh`: plays the bags, several runs per sequence, prints ATE and `[demo] RESULT: PASS|FAIL`.
  Environment: `SEQS`, `RUNS`, `RATE`, `VARIANTS`, `OUT` (see its header).
- `docker/Dockerfile.patched` + `docker/patches/wheel_check_extrinsic.patch`: optional; uses `body_T_wheel` in the wheel anomaly check.
- `docker/make_config.py` (released config + output path + overrides), `docker/bag_info.py`, `docker/evaluate.py`
  (own ATE and evo), `docker/verdict.py` (mean, spread, comparison with the paper).

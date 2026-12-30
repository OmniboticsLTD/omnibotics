# ROS Bag Sample

This directory documents the ROS bag sample. The raw `.bag` file is approximately **1.29 GB**, so it is not committed to Git; it is distributed through the Hugging Face sample repository.

**Download:** [sample-rosbag/](https://huggingface.co/datasets/Omnibotics-data/omnibotics-samples/tree/main/sample-rosbag) · direct file: [A10-A15-I-L-03-TQ_12_04-P4_347-linker_hand_l6-20260525101019-47-c4ef5a-v003.bag](https://huggingface.co/datasets/Omnibotics-data/omnibotics-samples/resolve/main/sample-rosbag/A10-A15-I-L-03-TQ_12_04-P4_347-linker_hand_l6-20260525101019-47-c4ef5a-v003.bag)

## Sample summary

| Item | Value |
| --- | --- |
| Format | ROS 1 bag (recorded on the robot) |
| Size | 1,293,239,878 bytes (1.29 GB) |
| Robot | KUAVO 4Pro humanoid, device `P4-347`, Beijing training site A10 |
| End effector | LinkerHand L6 dexterous hand (`linker_hand_l6`) |
| Task | Fast-moving consumer goods standard loading (Unilever), industrial manufacturing / production logistics, waterline feed-03, task code `TQ_12_04` |
| Duration | 69.68 s, 152,909 messages, 33 topics |
| Cameras | Head orbbec plus left/right RealSense, all 848×480 at 30 Hz, compressed colour, compressed depth and camera_info |
| Proprioception | `/joint_cmd` (28-d, ~490 Hz), `/sensors_data_raw` (~500 Hz: joint position/velocity/acceleration/torque, IMU gyro/acc/free_acc/quaternion, end-effector state), `/kuavo_arm_traj` (14 joints, ~160 Hz), `/tf` |
| Hands and force | `hand_state`, `hand_control_cmd`, tactile `PointCloud2` and six-axis `WrenchStamped` per hand, all at 30 Hz |
| Annotation | `metadata.json` carries six time-stamped step labels (`skillAtomic = capture`) in Chinese and English, with start/end offsets and normalised positions |

## Topic list

| Group | Topics |
| --- | --- |
| Cameras | `/cam_h/*`, `/cam_l/*`, `/cam_r/*` — `color/camera_info`, `color/image_raw/compressed`, `color/metadata`, `depth/camera_info`, `depth/*/compressedDepth`, `depth/metadata` (18 topics) |
| Hands | `/cb_left_hand_state`, `/cb_left_hand_control_cmd`, `/cb_left_hand_matrix_touch_pc2`, and the matching `right` topics (6 topics) |
| Force | `/force6d_left_hand_force_torque`, `/force6d_right_hand_force_torque` (2 topics) |
| Body | `/joint_cmd`, `/sensors_data_raw`, `/kuavo_arm_traj`, `/kuavo/arm_zeros`, `/kuavo/offset`, `/tf`, `/tf_static` (7 topics) |

## Download and inspection

```bash
# download the whole sample folder
hf download Omnibotics-data/omnibotics-samples --repo-type dataset --include "sample-rosbag/*" --local-dir .

# inspect topics, types and message counts
rosbag info A10-A15-I-L-03-TQ_12_04-P4_347-linker_hand_l6-20260525101019-47-c4ef5a-v003.bag
```

`metadata.json` in the same folder carries the collection metadata (task code, scene hierarchy, device, six step-level labels) as delivered by the collection platform. The bag contains the original robot messages and the unmodified collection metadata; it is published as an evaluation sample rather than a sanitised export.

## Access and licensing

The sample is distributed by **OMNIBOTICS LTD** for evaluation. For larger evaluation samples, other formats (LeRobot, HDF5) or commercial licensing, contact **data@omnibotics.ai** or **tech@omnibotics.ai** | Web: [www.omnibotics.ai](https://www.omnibotics.ai).

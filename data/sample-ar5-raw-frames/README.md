# AR5 Raw Per-Frame Sample

This directory documents the raw per-frame export sample. The extracted files total approximately **6.8 GiB** across 123,606 files and are shipped as a single stored ZIP of **7.15 GB (7,149,309,096 bytes)**, so the package is not committed to Git; it is distributed through the Hugging Face sample repository.

**Download:** [sample-ar5-raw-frames.zip](https://huggingface.co/datasets/Omnibotics-data/omnibotics-samples/resolve/main/sample-ar5-raw-frames.zip)

## Sample summary

| Item | Value |
| --- | --- |
| Format | Raw per-frame export: JPEG/PNG image sequences plus per-sensor CSV, no ROS bag |
| Platform | Rokae AR5 dual arm (7 DOF per arm) with Inspire RH56F1 dexterous hands |
| Cameras | 3 × Intel RealSense D435 (head, left wrist, right wrist), 640×480 colour JPEG + 16-bit depth PNG at 30 fps |
| Episodes | 2 tasks × 5 takes = 10 episodes, 43.4–82.3 s each |
| Sampling | Arm joints and Cartesian pose 90 Hz, RH56 finger angles 30 Hz (degrees), touch channels 30 Hz, arm/hand commands event-driven |
| Calibration | Per-episode `realsense_calib.txt` (device info, stream profiles, intrinsics/extrinsics) and a repository-level `ar5_双臂_extrinsic.json` (left/right arm base and head camera transforms, unit: mm) |
| Annotation | One task JSON per task with the Chinese action description, object list and step list; no per-frame label ranges |
| Size | 6.8 GiB raw (123,606 files: 61,741 JPEG + 61,722 PNG + 143 CSV/JSON/TXT); 7.15 GB as a stored ZIP |

## Tasks

| Task | Code | Scene | Takes | Duration |
| --- | --- | --- | --- | --- |
| 将散放牙刷盒放入周转箱 (pack loose toothbrush boxes into a turnover crate) | `C-R-04_69_01` | Convenience-store restock counter, one empty crate behind | 5 | 69.5–82.3 s |
| 将玻璃锅盖放回炖锅上 (put the glass lid back on the stew pot) | `H-K-04_118_01` | Kitchen counter with a stew pot, lid, ladle rack and plates | 5 | 43.4–52.0 s |

Both tasks were collected on the same dual-arm station, city `beijing`, operator `TSSC001`.

## Directory layout

```text
sample-ar5-raw-frames/
├── ar5_双臂_extrinsic.json              # world / left2world / right2world / head2world / head2left / head2right
├── 将散放牙刷盒放入周转箱/
│   ├── C-R-04_69_01.json                # task description, objects, step list
│   └── dual_AR5_rh56_realsense_<YYYYMMDDHHMMSS>/   # one take = one episode
│       ├── meta.json                    # sampling rates, camera serials, duration, t_start/t_end
│       ├── realsense_calib.txt          # RealSense device info, stream profiles, intrinsics
│       ├── C-R-04_69_01.json            # episode copy of the task JSON
│       ├── head/
│       │   └── image_realsense_head_<ts>/color_<epoch>.jpg, depth/depth_<epoch>.png
│       ├── left/
│       │   ├── image_realsense_left_<ts>/color_<epoch>.jpg, depth/depth_<epoch>.png
│       │   ├── arm_珞石AR5_left_<ts>.csv          # j1..j7, x, y, z, rx, ry, rz @ 90 Hz
│       │   ├── arm_cmd_珞石AR5_left_<ts>.csv      # cmd_1..cmd_7 @ 90 Hz
│       │   ├── angle_rh56_left_<ts>.csv          # angle_1..angle_6 @ 30 Hz, degrees
│       │   ├── hand_cmd_rh56_left_<ts>.csv       # cmd_1..cmd_6, event driven
│       │   └── touch_rh56_left_<ts>.csv          # 29 tactile channels @ 30 Hz
│       └── right/                                 # same structure as left/
└── 将玻璃锅盖放回炖锅上/                          # same structure, task code H-K-04_118_01
```

## Reading notes

- Image file names carry the capture epoch in seconds (`color_1795678741.506568670.jpg`), which is the only reliable alignment key: the three cameras differ by 1–4 frames per take, and depth is occasionally a few frames shorter than colour.
- Depth PNGs are 16-bit (`gray16be`), values in millimetres. Read them as 16-bit; loading them as 8-bit silently clips the range.
- All CSV time columns use `time.time_ns()/1e9` sampling time, not resampled or offset-corrected.
- `meta.json` reports `tactile_enabled: false` and 7 of the 29 tactile columns stay constant (0 / 65535) for the whole take, so the tactile stream carries little signal in this sample.
- The export has no IMU and no six-axis force/torque channel; arm pose comes from the AR5 joint and Cartesian columns.
- One take, `dual_AR5_rh56_realsense_20261126154142`, contains a nested full copy of the previous take `dual_AR5_rh56_realsense_20261126153859` (about 679 MB, 12,517 files). The archive preserves the export exactly as delivered; drop that nested folder when building training sets.

## Download

```bash
hf download Omnibotics-data/omnibotics-samples --repo-type dataset --include "sample-ar5-raw-frames.zip" --local-dir .
```

The archive keeps the original UTF-8 file names, including the Chinese task and sensor names. Extract with 7-Zip, macOS Archive Utility or `unzip`; Windows Explorer may mangle the Chinese names.

## Access and licensing

The sample is distributed by **OMNIBOTICS LTD** for evaluation. For larger evaluation samples, other formats (LeRobot, ROS bag, HDF5) or commercial licensing, contact **data@omnibotics.ai** or **tech@omnibotics.ai** | Web: [www.omnibotics.ai](https://www.omnibotics.ai).

# LeRobot Format Sample (Sanitized)

This directory contains a single-episode **schema example** from the real-robot teleoperation dataset, exported in the [LeRobot](https://github.com/huggingface/lerobot) v2.1 format. It is intended for developers who want to inspect the data structure, feature names, and metadata before requesting the full evaluation sample.

## Episode summary

| Item | Value |
| --- | --- |
| Robot | KUAVO 4Pro (dual-arm humanoid) |
| Codebase version | LeRobot v2.1 |
| Frames | 1,373 (30 fps, about 45.7 s) |
| Cameras | 3 RGB streams: `head`, `hand_left`, `hand_right`, each 480×848, H.264 / yuv420p, no audio |
| State / action | 20-dimensional each: left/right Cartesian position, 6D rotation, and gripper value |
| Derived fields | Cartesian pose (12-d), joint position (14-d), gripper position (2-d), per-camera intrinsics and extrinsics |
| Language fields | `language_instruction`, `language_instruction_dense`, `global_task_instruction`, `init_scene_text` |

The episode task is a generic household tidying task (slipper arrangement). The per-frame parquet stores the numeric state/action and language fields; camera frames are stored as video and are not included in this Git directory.

## Directory layout

```text
sample-lerobot/
├── README.md
├── STRUCTURE.txt                         # Original LeRobot directory tree
├── meta/
│   ├── info.json                         # Dataset/feature schema and camera parameters
│   ├── tasks.jsonl                       # Task index
│   ├── episodes.jsonl                    # Episode-to-task mapping and length
│   └── episodes_stats.jsonl               # Per-feature min/max/mean/std statistics
├── data/
│   └── chunk-000/
│       └── episode_000000.parquet         # Per-frame state, action, and language data
└── parameters/
    └── biped_s49.urdf                     # Robot URDF model used for this episode
```

## What is excluded and why

The following files from the original sample pack are **not committed** and are distributed only through the sample-request process:

- **Camera videos** (`videos/.../*.mp4`, about 37 MB for this episode): binary media is large and is delivered with the full sample pack.
- **ROS bag** (`.bag`, about 1.2 GB for one episode): exceeds Git and GitHub file-size limits and is provided via external storage.
- **Raw collection metadata** (`metadata.json`): the original file contains internal data/device/task identifiers, timestamps, collection-site and project names, and customer-specific task labels. It has been omitted rather than published. A redacted, field-level schema can be provided under the evaluation agreement.

The full sample pack — one complete record each for a gripper configuration, a dexterous-hand configuration, the data-collection glove, and EGO-EXO, preserving the original directory structure — is available on request via **data@omnibotics.ai** (or **tech@omnibotics.ai**).

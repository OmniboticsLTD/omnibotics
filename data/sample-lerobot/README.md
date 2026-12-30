# LeRobot Format Sample

This directory contains a single-episode **LeRobot v2.1** sample from the real-robot teleoperation dataset. It is intended for developers who want to inspect the data structure, feature names, metadata, and camera streams before requesting a larger evaluation sample.

The identical package is also published on Hugging Face, where it can be loaded directly with `datasets` / `lerobot`: [sample-lerobot/](https://huggingface.co/datasets/Omnibotics-data/omnibotics-samples/tree/main/sample-lerobot).

The three camera videos are included after operator-face blurring. No other visual redaction was applied to this sample.

## Episode summary

| Item | Value |
| --- | --- |
| Robot | KUAVO 4Pro (dual-arm humanoid) |
| Codebase version | LeRobot v2.1 |
| Frames | 1,373 (30 fps, about 45.7 s) |
| Cameras | 3 RGB streams: `head`, `hand_left`, `hand_right`, each 848×480, H.264 / yuv420p, no audio |
| State / action | 20-dimensional each: left/right Cartesian position, 6D rotation, and gripper value |
| Derived fields | Cartesian pose (12-d), joint position (14-d), gripper position (2-d), per-camera intrinsics and extrinsics |
| Language fields | `language_instruction`, `language_instruction_dense`, `global_task_instruction`, `init_scene_text` |

The episode task is a generic household tidying task (slipper arrangement). The per-frame parquet stores the numeric state/action and language fields; camera frames are stored as MP4 videos.

## Directory layout

```text
sample-lerobot/
├── README.md
├── STRUCTURE.txt
├── metadata.json
├── data/
│   └── chunk-000/
│       └── episode_000000.parquet
├── meta/
│   ├── info.json
│   ├── tasks.jsonl
│   ├── episodes.jsonl
│   └── episodes_stats.jsonl
├── parameters/
│   └── biped_s49.urdf
└── videos/
    └── chunk-000/
        ├── observation.images.head/
        │   └── episode_000000.mp4
        ├── observation.images.hand_left/
        │   └── episode_000000.mp4
        └── observation.images.hand_right/
            └── episode_000000.mp4
```

## Face processing

The operator's face is visible at the right edge of the left-wrist camera in two short intervals. Those regions were mosaicked from the original video. The head and right-wrist streams did not contain a confirmed operator face in this episode, so no mosaic was applied to robot parts, objects, or background regions.

## Files not included

The ROS bag sample and the AR5 raw per-frame sample are documented separately in [`../sample-rosbag/`](../sample-rosbag/README.md) and [`../sample-ar5-raw-frames/`](../sample-ar5-raw-frames/README.md); both are larger than the 100 MB per-file Git limit and are downloaded from the [Hugging Face sample repository](https://huggingface.co/datasets/Omnibotics-data/omnibotics-samples). HDF5, data-glove, and EGO-EXO samples are not yet included in this repository.

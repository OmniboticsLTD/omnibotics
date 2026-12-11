<div align="center">
  <img src="assets/banner.png" alt="Omnibotics" width="100%">

  # Omnibotics

  **Omnibotics** · Real-robot teleoperation · Egocentric (EGO) first-person · Collected by real human operators

  ![robots](https://img.shields.io/badge/Robot%20configurations-16-1f6feb?style=flat-square)
  ![robot-episodes](https://img.shields.io/badge/Teleoperation%20episodes-1,119,781-1f6feb?style=flat-square)
  ![robot-hours](https://img.shields.io/badge/Real%20robot%20duration-15,563.03h-0d9488?style=flat-square)
  ![ego-hours](https://img.shields.io/badge/EGO%20duration-11,743.81h-7c3aed?style=flat-square)
  ![fps](https://img.shields.io/badge/Real%20robot%20frame%20rate-30fps-lightgrey?style=flat-square)
</div>

> A real-scene dataset for embodied AI research. The real-robot teleoperation data cover **16 robot configurations, 108 detailed task entries, 1,119,781 task episodes, and 15,563.03 reference hours**; the egocentric (EGO) first-person data cover **8 collection projects with 11,743.81 reference hours**. All data were collected by real human operators; neither simulation nor synthetic data are used.

---

## Table of Contents

- [About OMNIBOTICS LTD](#about-omnibotics-ltd)
- [1. Dataset Overview](#1-dataset-overview)
- [2. Scene Coverage](#2-scene-coverage)
- [3. Real-Robot Configurations and Collection Setup](#3-real-robot-configurations-and-collection-setup)
- [4. Egocentric (EGO) First-Person Data](#4-egocentric-ego-first-person-data)
- [5. Tasks and Operation Types](#5-tasks-and-operation-types)
- [6. Collection Modalities and Data Organization](#6-collection-modalities-and-data-organization)
- [7. Samples and Access](#7-samples-and-access)
- [8. License](#8-license)
- [9. Citation](#9-citation)
- [Appendix: Repository File Index](#appendix-repository-file-index)

---

## About OMNIBOTICS LTD

OMNIBOTICS LTD is a London-based embodied AI and robotics company (Company No. 17431902) dedicated to advancing embodied intelligence through large-scale real-world multimodal datasets, vertical Vision-Language-Action (VLA) model training, and modular robotics. Our organization profile covers our core business pillars—including 27,000+ hours of real-robot teleoperation and egocentric (EGO) datasets, vertical VLA policy training, and our modular consumer companion robot Moppy—alongside our featured repository (omnibotics), enterprise data licensing, and global contact channels.

---

## 1. Dataset Overview

The dataset consists of two parts: **real-robot teleoperation data** and **egocentric (EGO) first-person data**, both collected by real human operators.

| Dataset part | Task episodes | Reference duration (h) | Covered scenes |
| --- | ---: | ---: | --- |
| Real-robot teleoperation data | 1,119,781 | 15,563.03 | Household / Industrial / Service |
| Egocentric (EGO) first-person data | 6,292 (glove / V3) | 11,743.81 | Household / Industrial / Service / Education |

**Notes on conventions**

1. Task episodes count the number of data records; this is not the same as the number of task types. When one detailed entry covers multiple task names, its episode count and reference duration are the aggregated values for that entry.
2. Reference duration is measured in hours (h) and rounded to two decimal places in the tables; totals are computed from unrounded values, so summing the displayed figures may produce minor last-digit rounding differences.

---

## 2. Scene Coverage

### 2.1 Real-Robot Teleoperation Data

The real-robot teleoperation data are organized in a three-level hierarchy: **scene category → scene → sub-scene**, covering three scene categories.

**Scene category summary**

| Scene category | Task episodes | Reference duration (h) |
| --- | ---: | ---: |
| Household | 648,731 | 9,743.54 |
| Industrial | 348,574 | 4,365.40 |
| Service | 122,476 | 1,454.09 |
| **Total** | **1,119,781** | **15,563.03** |

**Scene-level breakdown**

<table>
<thead>
<tr><th>Scene category</th><th>Scene</th><th>Sub-scene</th><th align="right">Task episodes</th><th align="right">Reference duration (h)</th></tr>
</thead>
<tbody>
<tr><td align="center" rowspan="13"><strong>Household</strong></td><td>Office</td><td>Executive office, office</td><td align="right">3,006</td><td align="right">39.81</td></tr>
<tr><td>Healthcare</td><td>Hospital, pharmacy</td><td align="right">2,201</td><td align="right">7.63</td></tr>
<tr><td>Education</td><td>Living room, study</td><td align="right">50,802</td><td align="right">891.09</td></tr>
<tr><td>Household chores</td><td>Home (living room, dining room, etc.)</td><td align="right">518,230</td><td align="right">7,040.60</td></tr>
<tr><td>Household chores</td><td>Room (living room, dining room, etc.)</td><td align="right">2,819</td><td align="right">58.91</td></tr>
<tr><td>Pharmacy &amp; healthcare</td><td>Pharmacy</td><td align="right">3,991</td><td align="right">65.44</td></tr>
<tr><td>Household chores</td><td>Household tidying</td><td align="right">16,640</td><td align="right">544.10</td></tr>
<tr><td>Household chores</td><td>Dining room</td><td align="right">40,003</td><td align="right">877.52</td></tr>
<tr><td>Education &amp; training</td><td>Block building</td><td align="right">1,601</td><td align="right">20.21</td></tr>
<tr><td>Creative workshop</td><td>Candle-making workshop</td><td align="right">7,497</td><td align="right">163.44</td></tr>
<tr><td>Office setting</td><td>Office</td><td align="right">1,860</td><td align="right">29.57</td></tr>
<tr><td>Personal care</td><td>Beauty salon</td><td align="right">47</td><td align="right">2.51</td></tr>
<tr><td>Household chores</td><td>Living room</td><td align="right">34</td><td align="right">2.72</td></tr>
<tr><td align="center" rowspan="6"><strong>Industrial</strong></td><td>Logistics</td><td>Sorting station</td><td align="right">87,620</td><td align="right">828.82</td></tr>
<tr><td>Agriculture</td><td>Workshop room</td><td align="right">1,040</td><td align="right">8.51</td></tr>
<tr><td>Factory</td><td>Production workshop</td><td align="right">257,083</td><td align="right">3,482.16</td></tr>
<tr><td>Factory</td><td>Packaging line</td><td align="right">737</td><td align="right">11.41</td></tr>
<tr><td>Factory</td><td>Assembly line</td><td align="right">30</td><td align="right">0.99</td></tr>
<tr><td>Warehousing &amp; transport</td><td>Logistics warehouse</td><td align="right">2,064</td><td align="right">33.51</td></tr>
<tr><td align="center" rowspan="3"><strong>Service</strong></td><td>Supermarket retail</td><td>Supermarket</td><td align="right">113,196</td><td align="right">1,133.85</td></tr>
<tr><td>Retail &amp; consumer goods</td><td>Supermarket</td><td align="right">9,164</td><td align="right">313.38</td></tr>
<tr><td>Household chores</td><td>Household tidying</td><td align="right">116</td><td align="right">6.86</td></tr>
</tbody>
</table>

### 2.2 Egocentric (EGO) First-Person Data

The EGO first-person data cover four scene categories: **Household, Industrial, Service, and Education**. The scene distribution of each collection project is as follows:

| Project | Scene category | Scene | Sub-scene | Task episodes | Reference duration (h) |
| --- | --- | --- | --- | ---: | ---: |
| DJI (Action 5 Pro / Action 6) | Household | Household chores | Home, tabletop |  | 3,330.21 |
| RGB with depth | Household | Household chores | Home |  | 877.87 |
| RGB | Household | Household chores | Home |  | 2,491.22 |
| Insta360 | Household | Office | Home |  | 3,513.67 |
| Spatial capture | Education / Industrial / Household / Service | School; factory; office; foyer; workshop; healthcare; room | Teaching space; warehouse; factory workshop; personal work area; semi-outdoor transition area; administrative support area; creative workshop; healthcare service space; indoor space |  | 692.06 |
| EGO-EXO | Industrial / Service / Household | Household chores; healthcare; factory; shop; food store | Education, office, residential; medical (hospital, pharmacy); warehousing logistics (food); retail shops (supermarket, store); life-services repair (hardware, repair); food categories (pastry, restaurant); production workshop; industrial manufacturing workshop |  | 747.80 |
| Data-collection glove | Industrial / Service / Household | Factory; pharmacy & healthcare; household chores; education & training; retail & consumer goods | Production workshop; assembly line; pharmacy; household tidying; toy house; supermarket | 5,736 | 86.67 |
| Data-collection glove V3 | Industrial / Service / Household | Factory; office setting; pharmacy & healthcare; household chores; education & training; retail & consumer goods | Production workshop; office; pharmacy; home; toy house; supermarket | 556 | 4.31 |

### 2.3 Scene Photo Wall

> The four slots below will show real photos of each scene category; the placeholder images will be replaced one by one once the original photos are provided.

| Household scenes | Industrial scenes |
| --- | --- |
| ![Household scene placeholder](assets/scenes/life.png) | ![Industrial scene placeholder](assets/scenes/industry.png) |
| Home, living room, dining room, study, tidying & storage, cooking and housework, etc. | Production workshop, assembly line, packaging line, sorting station, logistics warehouse, etc. |

| Service scenes | Education scenes |
| --- | --- |
| ![Service scene placeholder](assets/scenes/service.png) | ![Education scene placeholder](assets/scenes/education.png) |
| Supermarket retail, pharmacy & healthcare, convenience repair, creative workshop, etc. | School teaching space, block building, handcraft workshop, puzzle-based operation, etc. |

### 2.4 Demo Videos

**Real-robot teleoperation demo clips**

Five representative one-take teleoperation clips are shown below as looped GIF previews (420–480p, 7–16 s). Each clip covers the full task chain, including repeated placements where applicable, rather than only a short excerpt. The full-resolution source videos are 68–196 MB each and exceed GitHub's 100 MB file-size limit, so they are not committed to this repository.

<table>
<tr>
<td align="center"><img src="assets/video/catering.gif" width="320" alt="Catering scene teleoperation demo"><br>Catering / food service · spoon into sink, pot onto stove · 16.5 s</td>
<td align="center"><img src="assets/video/sorting.gif" width="320" alt="Sorting scene teleoperation demo"><br>Sorting · scan and conveyor transfer · 16 s</td>
</tr>
<tr>
<td align="center"><img src="assets/video/household.gif" width="320" alt="Household chores teleoperation demo"><br>Household chores · 8 s</td>
<td align="center"><img src="assets/video/shelf-stocking.gif" width="320" alt="Shelf stocking teleoperation demo"><br>Shelf stocking · two placement cycles · 16 s</td>
</tr>
<tr>
<td align="center"><img src="assets/video/assembly.gif" width="320" alt="Assembly teleoperation demo"><br>Assembly · 7 s</td>
<td></td>
</tr>
</table>

Full-resolution source files (not committed because each exceeds GitHub's 100 MB file-size limit): `餐饮场景.mp4` (67.9 MB), `分拣场景.mp4` (189.7 MB), `家政场景.mp4` (171.3 MB), `理货场景.mp4` (193.1 MB), `装配场景.mp4` (196.4 MB).

**EGO first-person demo clip**

> EGO first-person clips from the data-collection glove, handheld cameras, and spatial capture (10–30 seconds each, covering home, office, factory, and shop scenes) are not yet provided; the placeholder poster below will be replaced once the clips and hosting links are available.

![EGO first-person clip placeholder](assets/video/ego-egocentric.png)

---

## 3. Real-Robot Configurations and Collection Setup

The real-robot teleoperation data cover **16 configurations**, all collected at 30fps.

| # | Configuration | Arm type | End effector | Force/tactile | Cameras (count & placement) | Camera resolution | Depth cameras (count & placement) | Depth resolution | Detailed entries | Task episodes | Reference duration (h) |
| ---: | --- | --- | --- | :---: | --- | --- | --- | --- | ---: | ---: | ---: |
| 1 | KUAVO |  | Gripper / dexterous hand (two groups) | No | 1 head, 2 wrist | 848×480 | 1 head, 2 wrist | 848×480 | 12 | 1,026,881 | 13,342.84 |
| 2 | ROKAE single-arm AR5 + DH-Robotics | Single-arm | Desktop single arm + gripper | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 10 | 10,606 | 180.33 |
| 3 | ROKAE single-arm AR5 + Inspire Robots | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 6 | 2,502 | 48.43 |
| 4 | ROKAE single-arm CR7 + DH-Robotics | Single-arm | Desktop single arm + gripper | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 9 | 9,014 | 216.91 |
| 5 | ROKAE single-arm CR7 + Inspire Robots | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 2 | 21 | 0.18 |
| 6 | ROKAE single-arm SR5 + DexRobot | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 1 | 37 | 1.16 |
| 7 | ROKAE single-arm SR5 + BrainCo | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 5 | 4,263 | 72.41 |
| 8 | ROKAE single-arm SR5 + Inspire Robots | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 7 | 8,522 | 165.18 |
| 9 | ROKAE dual-arm AR5 + DH-Robotics | Dual-arm | Desktop dual arm + gripper | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 10 | 9,674 | 303.45 |
| 10 | ROKAE dual-arm AR5 + Inspire Robots | Dual-arm | Desktop dual arm + dexterous hand | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 5 | 2,861 | 68.43 |
| 11 | UR single-arm UR7e + Inspire Robots | Single-arm | Desktop single arm + dexterous hand | Yes | 1 wrist | 640×480 | 1 wrist | 640×480 | 5 | 1,535 | 18.46 |
| 12 | UR dual-arm UR7e + Pika | Dual-arm | Desktop dual arm + gripper | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 9 | 7,688 | 211.03 |
| 13 | UR dual-arm UR7e + DH-Robotics | Dual-arm | Desktop dual arm + gripper | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 8 | 7,266 | 209.23 |
| 14 | UR dual-arm UR7e + Inspire Robots | Dual-arm | Desktop dual arm + dexterous hand | Yes | 1 head / 2 wrist | 640×480 | 1 head / 2 wrist | 640×480 | 8 | 21,077 | 562.26 |
| 15 | UR modular dual-arm UR7e + Pika | Modular dual-arm | Desktop dual arm + gripper | Yes | 2 wrist | 640×480 | 2 wrist | 640×480 | 5 | 2,292 | 37.98 |
| 16 | UR modular dual-arm UR7e + Inspire Robots | Modular dual-arm | Desktop dual arm + dexterous hand | Yes | 2 wrist | 640×480 | 2 wrist | 640×480 | 6 | 5,542 | 124.75 |
|  | **Total** |  |  |  |  |  |  |  | **108** | **1,119,781** | **15,563.03** |

**KUAVO end-effector breakdown**

| End effector | Detailed entries | Task episodes | Reference duration (h) |
| --- | ---: | ---: | ---: |
| Gripper | 8 | 916,872 | 12,266.09 |
| Dexterous hand | 4 | 110,009 | 1,076.75 |
| **Total** | **12** | **1,026,881** | **13,342.84** |

**Setup notes**

- **Force/tactile sensing**: KUAVO has no force/tactile sensing; the other 15 configurations are annotated as having force/tactile collection.
- **Arm type**: The 15 ROKAE / UR configurations are divided into single-arm, dual-arm, and modular dual-arm.
- **Data source**: All data are collected by real human operators, not replayed from simulation.

**Configuration photos**

The two end-effectors used across the real-robot configurations are shown below: a dexterous hand with a wrist-mounted camera (left) and a parallel gripper (right). Additional per-configuration photos (robot body, end effector, and workbench) will be added as they are provided.

| Dexterous hand with wrist camera | Parallel gripper |
| --- | --- |
| ![Dexterous hand with wrist camera](assets/configs/dexterous-hand.jpg) | ![Parallel gripper](assets/configs/parallel-gripper.jpg) |

**Collection sites**

Representative teleoperation and collection scenes: retail-shelf picking, tabletop manipulation, parcel sorting on a conveyor, and household tabletop tasks.

| Retail shelf (daily consumer goods) | Tabletop manipulation |
| --- | --- |
| ![Teleoperation at a retail shelf](assets/collection/teleop-retail.jpg) | ![Tabletop manipulation with a VR headset](assets/collection/teleop-tabletop.jpg) |
| Parcel sorting and conveyor handling | Household tabletop tasks |
| ![Parcel sorting on a conveyor](assets/collection/parcel-sorting.jpg) | ![Household tabletop operation](assets/collection/household-tabletop.jpg) |

**Task catalog**

The 108 detailed task entries of the real-robot teleoperation data are available in [data/robot-task-catalog.csv](data/robot-task-catalog.csv).

---

## 4. Egocentric (EGO) First-Person Data

The EGO first-person data record hand operations and scene roaming across household, industrial, service, and education scenes, supporting cross-embodiment learning, action pretraining, and scene understanding.

**Collection projects and scale**

- There are 8 collection projects: DJI (Action 5 Pro / Action 6), RGB with depth, RGB, Insta360, Spatial capture, EGO-EXO, Data-collection glove, and Data-collection glove V3, with a combined reference duration of 11,743.81 hours.
- The data-collection glove and glove V3 carry task names and episode counts, totaling 6,292 episodes; the other six projects are summarized by project-level reference duration and scene coverage.

**Collection setup**

- Data-collection glove / glove V3: hand actions and force/tactile signals recorded synchronously; 1 head RGB stream at 1920×1080 and 1 head depth stream at 848×480, 30fps.
- DJI (Action 5 Pro / Action 6), RGB with depth, RGB: human-hand operation with 1 head RGB camera.
- Spatial capture: 1 handheld RGB camera, covering education, industrial, household, and service sub-scenes.
- Insta360, EGO-EXO: first-person scene recording, covering household, industrial, and service sub-scenes.

**Data catalog**

The scene coverage, collection setup, and task details of all 8 EGO collection projects are available in [data/ego-catalog.csv](data/ego-catalog.csv).

---

## 5. Tasks and Operation Types

Based on the 108 task names in the real-robot teleoperation data and the task names in the glove / V3 data, the operation types can be grouped into the following families:

- **Household tidying & storage**: tidying, storing, folding clothes, book organizing, placing modules, placing boxes, arranging / stacking water bottles, arranging bottles and jars, storing fruit / goods, storing tools, placing paper cups / paper balls, plant care
- **Cleaning & sweeping**: cleaning, floor sweeping, waste disposal, tossing waste paper into the bin, grasping paper balls, lint-roller dusting, personal cleaning
- **Dining & kitchen operations**: cookware handling, pouring water / soup, stirring and mixing, opening cans / bottles, adding condiments, grasping ladles, grasping pot lids, plating / fruit plating, grasping steamed buns, steamed twisted rolls, steamed bread, and xiaolongbao, grasping food, picking seaweed packages
- **Object grasping & retail stocking**: grasping / picking fruit (apples, bananas, potatoes, etc.), water bottles, batteries, snacks, eggs, parts and loose items; stocking / arranging goods, inventory organizing; grasping toys, dolls, plush figures, cosmetics, models, pipes, clips, and other objects
- **Factory assembly & loading/unloading**: feeding, unloading, assembling tools, picking parts, packing parts, twisting bottle caps, placing bottle caps, putting tools into a bag, arranging / storing tools, unwrapping packages, removing packaging bags, picking up rubber tubes
- **Logistics sorting & carrying**: parcel sorting, barcode scanning, grasping / carrying blocks, grasping cubes, carrying building blocks, rubber tube handling
- **Medicine bottle & medical assistance**: grasping / stacking / placing / boxing medicine bottles, picking medicine bottles, medication and expiry-date management
- **Building & manipulation**: building blocks, placing / grasping / picking blocks, grasping Lego; appliance control; pressing buttons, inserting power strips / sockets / plug boards; twisting door locks / keys; lighting candles; pruning and seedling care; document delivery and reception; writing

**Task combination summaries**

The detailed entry counts, task episodes, reference duration, and average episode duration aggregated by task-name combination are in the two tables below:

- Real-robot teleoperation task combination summary (66 task combinations covering 108 detailed entries): [data/task-summary-robot.csv](data/task-summary-robot.csv)
- EGO task combination summary (9 task combinations covering 12 detailed entries of the glove / V3): [data/task-summary-ego.csv](data/task-summary-ego.csv)

**Task thumbnails**

> The slots below will show single-frame thumbnails of representative tasks; the placeholder images will be replaced one by one once task videos / single frames are provided.

| Household tidying & storage | Cleaning & sweeping | Dining & kitchen operations |
| --- | --- | --- |
| ![Task thumbnail placeholder 01](assets/gallery/task-thumb-01.png) | ![Task thumbnail placeholder 02](assets/gallery/task-thumb-02.png) | ![Task thumbnail placeholder 03](assets/gallery/task-thumb-03.png) |

| Object grasping & stocking | Assembly & loading/unloading | Sorting & carrying |
| --- | --- | --- |
| ![Task thumbnail placeholder 04](assets/gallery/task-thumb-04.png) | ![Task thumbnail placeholder 05](assets/gallery/task-thumb-05.png) | ![Task thumbnail placeholder 06](assets/gallery/task-thumb-06.png) |

---

## 6. Collection Modalities and Data Organization

**Confirmed collection modalities**

- Multi-stream RGB video: head-view and wrist-view cameras (arranged according to single-arm / dual-arm configuration).
- Depth images: same source and resolution as the RGB streams, aligned frame by frame (annotated entries).
- Force/tactile data: configurations with force sensing include six-axis force / gripping force collection; KUAVO has no force sensing.
- Hand-action synchronization: the data-collection glove / V3 records human-hand actions and force/tactile signals.

Data field specifications, units, coordinate-system definitions, sampling alignment, and the real directory structure will be provided together with the official dataset release.

---

## 7. Samples and Access

**Commercial Licensing & Sample Requests**

Distributed globally by **OMNIBOTICS LTD** (Registered in England & Wales, Company No. 17431902). To request free raw evaluation samples (HDF5 / LeRobot format) or custom data collection, contact **data@omnibotics.ai** (or **tech@omnibotics.ai**) | Web: [www.omnibotics.ai](https://www.omnibotics.ai).

A sanitized **LeRobot v2.1 schema example** for one real-robot episode (KUAVO 4Pro, 30 fps, 3 head/wrist cameras at 848×480, 20-dimensional state/action) is available in [`data/sample-lerobot/`](data/sample-lerobot/README.md). It includes `info.json`, task/episode metadata, the episode parquet, and the robot URDF.

The full sample pack is planned to contain one complete record each of: gripper configuration, dexterous-hand configuration, data-collection glove, and EGO-EXO, preserving the original directory structure. Episode videos and the ROS bag are not committed because of their size and internal metadata; they are distributed on request through the contact channels above. The sample download entry will be opened at the official release.

---

## 8. License

This repository currently serves as a dataset introduction framework. The data usage license and copyright terms are subject to the company's written agreement at the official release; the license type, commercial-use terms, application procedure, and redistribution rules will be specified in this section and in the [`LICENSE`](LICENSE) file at that time.

---

## 9. Citation

The official English and Chinese dataset names, author and institution attribution order, DOI, and BibTeX citation information will be announced in this section upon the official dataset release.

---

## Appendix: Repository File Index

| File | Contents |
| --- | --- |
| [data/robot-task-catalog.csv](data/robot-task-catalog.csv) | 108 detailed task entries of the real-robot teleoperation data: configuration, arm type, end effector, scene hierarchy, task episodes, reference duration, average episode duration (s), frame rate, cameras, resolution, force/tactile sensing |
| [data/ego-catalog.csv](data/ego-catalog.csv) | All 8 EGO collection projects: scene coverage, collection setup, task episodes, reference duration, and average episode duration |
| [data/sample-lerobot/](data/sample-lerobot/README.md) | Sanitized LeRobot v2.1 single-episode schema example: `info.json`, task/episode metadata, episode parquet, and robot URDF; large videos and ROS bag excluded |
| [data/task-summary-robot.csv](data/task-summary-robot.csv) | Real-robot teleoperation task combination summary: detailed entry counts, task episodes, reference duration, and average episode duration for 66 task combinations |
| [data/task-summary-ego.csv](data/task-summary-ego.csv) | EGO task combination summary: detailed entry counts, task episodes, reference duration, and average episode duration for 9 task combinations |

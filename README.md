# Pathological Gait Datasets

3D skeleton datasets of **one normal and five pathological gaits** – antalgic, stiff-legged, lurching, steppage and Trendelenburg – recorded with a multiperspective Kinect v2 system and released for research on skeleton-based pathological gait classification.

**Paper:** *Pathological Gait Classification Using Kinect v2 and Gated Recurrent Neural Networks*
Kooksung Jun, Yongwoo Lee, Sanghyub Lee, Deok-Won Lee, and Mun Sang Kim
IEEE Access, vol. 8, pp. 139881–139891, 2020
DOI: [10.1109/ACCESS.2020.3013029](https://doi.org/10.1109/ACCESS.2020.3013029) · [IEEE Xplore (Open Access)](https://ieeexplore.ieee.org/document/9152991)

<img width=900 src="https://user-images.githubusercontent.com/4926634/89141517-c754ae80-d57f-11ea-94c0-08650fb902bd.PNG" title="Skeleton">

## Contents

- [Gait classes](#gait-classes)
- [Dataset at a glance](#dataset-at-a-glance)
- [Repository layout](#repository-layout)
- [Data format](#data-format)
- [Data collection](#data-collection)
- [Paper summary](#paper-summary)
- [Loading the data](#loading-the-data)
- [Citation](#citation)
- [Contact](#contact)

## Gait classes

Each folder is labelled with one of the six gait classes below. The pathological gaits were simulated by healthy participants following the guidelines given in the paper (Section II-A):

| Label in folder name | Gait | How the gait was simulated |
|---|---|---|
| `normal` | Normal | Normal walking |
| `antalgic` | Antalgic | Keep the weight off one leg and minimize the time during which that leg touches the ground. |
| `stiff_legged` | Stiff-legged | Do not bend the knee of one leg and make an outward semicircle when swinging that leg. |
| `lurch` | Lurching | Lurch the trunk backward upon heel strike of one leg. |
| `steppage` | Steppage | Scrape the ground with the toe of one leg and lift the knee of that leg higher than normal. |
| `trendelenburg` | Trendelenburg | Raise the hip of one leg and lurch the trunk toward the side of the leg when the foot of the leg touches the ground. |

> Note: the folder names use `stiff_legged` and `lurch` for the stiff-legged and lurching gaits.

## Dataset at a glance

| | |
|---|---|
| Participants | 10 healthy people (`human1` … `human10`) |
| Gait types | 6 (1 normal + 5 pathological) |
| Walks per person per gait | 20 |
| Sensors per walk | 6 Kinect v2 sensors (one skeleton sequence per sensor) |
| Skeleton sequences | 7,200 CSV files (10 people × 6 gaits × 20 walks × 6 sensors) |
| Frames per sequence | approx. 80–90 on average (paper); files in this repository have 52–324 rows (mean ≈ 123) |
| Skeleton | 25 joints, 3D coordinates |
| Format | tab-separated CSV, no header row, 101 columns |

## Repository layout

```
Pathological_Gaits/
└── human{i}_{gait}{k}/                          # i = 1..10 (person), k = 1..20 (walk)
    ├── human{i}_{gait}{k}_SkeletonData1.csv     # skeleton sequence from sensor 1
    ├── human{i}_{gait}{k}_SkeletonData2.csv     # skeleton sequence from sensor 2
    ├── ...
    └── human{i}_{gait}{k}_SkeletonData6.csv     # skeleton sequence from sensor 6
```

- `i` – participant number (1–10)
- `gait` – `normal`, `antalgic`, `stiff_legged`, `lurch`, `steppage`, or `trendelenburg`
- `k` – walk (trial) number for that person and gait (1–20)
- `SkeletonData{s}.csv` – skeleton sequence recorded by sensor `s` (1–6) during that walk

Example: `Pathological_Gaits/human10_antalgic1/human10_antalgic1_SkeletonData1.csv`

## Data format

Each CSV file is **tab-separated** and has **no header row**. A row contains **101 values**: the frame time, followed by 25 joints × 4 values (joint index, x, y, z).

```
time    j0  j0_x  j0_y  j0_z   j1  j1_x  j1_y  j1_z   ...   j24  j24_x  j24_y  j24_z
```

- `time` – frame timestamp in seconds (frames are captured at the Kinect v2 frame rate, about 30 Hz)
- `j0` … `j24` – joint index (0–24)
- `x`, `y`, `z` – 3D position of the joint in metres, in the calibrated coordinate system

### Joint indices (Kinect v2 25-joint skeleton)

Joint indices follow the Kinect v2 skeleton joint numbering (Fig. 4(a) of the paper):

| Index | Joint | Index | Joint | Index | Joint |
|---:|---|---:|---|---:|---|
| 0 | SpineBase | 9 | ElbowRight | 18 | AnkleRight |
| 1 | SpineMid | 10 | WristRight | 19 | FootRight |
| 2 | Neck | 11 | HandRight | 20 | SpineShoulder |
| 3 | Head | 12 | HipLeft | 21 | HandTipLeft |
| 4 | ShoulderLeft | 13 | KneeLeft | 22 | ThumbLeft |
| 5 | ElbowLeft | 14 | AnkleLeft | 23 | HandTipRight |
| 6 | WristLeft | 15 | FootLeft | 24 | ThumbRight |
| 7 | HandLeft | 16 | HipRight |  |  |
| 8 | ShoulderRight | 17 | KneeRight |  |  |

## Data collection

<img width=900 src="https://user-images.githubusercontent.com/4926634/89141548-d2a7da00-d57f-11ea-8a69-0bcee1d5dc6b.PNG" title="Data Collection">

- **Sensors** – six Kinect v2 sensors arranged along a walkway (multiperspective Kinect system). Each sensor was connected to an Intel NUC PC; a desktop PC controlled the six NUC PCs over TCP/IP, starting the recording for a walk and stopping it when the walker came within 1 m of the sensor.
- **Skeleton data** – the Microsoft Kinect SDK provides the 3D coordinates of 25 joints per skeleton. Each sensor produced its own skeleton, so one walk yields six skeleton sequences (sensors 1–6).
- **Calibration** – three ArUco markers were attached to the ground. Each sensor's coordinate system was transformed into the coordinate system of the ArUco marker (rotation and translation matrix), and sensors on the same line were calibrated to the same marker, so all sensors collected direction-consistent data.
- **Participants** – ten healthy people took part and were asked to simulate the five pathological gaits after practising the guidelines above. Each person walked 20 times for each gait: 10 people × 6 gait types × 120 instances = 7,200 skeleton sequences (20 walks × 6 sensors = 120 per person and gait).
- **Preprocessing in the paper** – the first 10 frames of each sequence were not used because of noise and the next 50 frames were used as the classifier input. Sequences with fewer than 60 frames were excluded, so 7,157 of the 7,200 sequences were used in the experiments.

## Paper summary

- **Objective** – classify one normal and five pathological gaits (antalgic, stiff-legged, lurching, steppage and Trendelenburg) from 3D skeleton data. Earlier skeleton-based methods mostly distinguished normal from abnormal gait, or handled only simple abnormal gaits; this work addresses five complicated gait patterns and identifies the joints that matter for classification.
- **Classifier** – a 4-layer gated recurrent unit (GRU) network with 125 hidden neurons per layer. A sequence of 50 frames is fed to the network (input activation by ReLU) and the last hidden state goes through a fully connected layer and a softmax over the six classes. The model was trained with cross-entropy loss and L2 regularization using the Adam optimizer (TensorFlow); leave-one-subject-out cross-validation over the 10 participants was used for evaluation.
- **Joint groups** – to identify important and irrelevant joints, 20 joint groups were evaluated: all joints (A), only specific joint groups (O groups, e.g. feet only = O9, legs only = O10) and all joints except one group (E groups, e.g. except elbows = E4, except hands = E5, except arm joints = E6).
- **Results** – with all joints, the GRU classifier achieved **90.13%** accuracy, ahead of the LSTM classifier (87.25%) and the other compared classifiers (basic RNN, CNN, DNN, k-NN, k-means and random forest). Accuracy rose to **91.18%** with only foot joints (O9) and to **93.67%** with only leg joints (O10), the best result; excluding the leg joints dropped accuracy to 75.68%, the lowest of the E groups, while excluding arm joints improved it (92.15% for E6). The results indicate that leg joints are the most informative for pathological gait classification, that arm joints can degrade performance, and that a reduced joint set can help when only limited data are available.

## Loading the data

```python
import numpy as np
import pandas as pd

path = "Pathological_Gaits/human10_antalgic1/human10_antalgic1_SkeletonData1.csv"

# tab-separated, no header: time + 25 joints x [joint index, x, y, z]
df = pd.read_csv(path, sep="\t", header=None)

time = df.iloc[:, 0].to_numpy()                    # (frames,)
joints = df.iloc[:, 1:].to_numpy().reshape(len(df), 25, 4)
xyz = joints[:, :, 1:]                             # (frames, 25 joints, 3)

print(time.shape, xyz.shape)                       # e.g. (98,) (98, 25, 3)
```

## Citation

If you use this dataset, please cite the paper:

```bibtex
@article{jun2020pathological,
  author  = {Jun, Kooksung and Lee, Yongwoo and Lee, Sanghyub and Lee, Deok-Won and Kim, Mun Sang},
  title   = {Pathological Gait Classification Using Kinect v2 and Gated Recurrent Neural Networks},
  journal = {IEEE Access},
  volume  = {8},
  pages   = {139881--139891},
  year    = {2020},
  doi     = {10.1109/ACCESS.2020.3013029}
}
```

A dataset record is also available on IEEE DataPort: *Kinect v2 skeleton datasets of simulated abnormal gaits* (DOI: [10.21227/21wx-kh75](https://doi.org/10.21227/21wx-kh75)).

```bibtex
@misc{jun2021kinectv2,
  author       = {Jun, Kooksung and Lee, Yongwoo and Lee, Sanghyub and Lee, Deok-Won and Kim, Mun Sang},
  title        = {Kinect v2 skeleton datasets of simulated abnormal gaits},
  howpublished = {IEEE DataPort},
  year         = {2021},
  doi          = {10.21227/21wx-kh75}
}
```

## Contact

Kooksung Jun – kooksung930@gm.gist.ac.kr

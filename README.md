# Apple Leaf Disease Detection: DSSA across YOLO11n, YOLOv12n and YOLO26n

Code, trained weights and results for the **seed 0** runs of our paper, *Does sparse attention transfer across YOLO generations? DSSA for apple leaf disease detection*.

> **This repository contains the seed 0 runs only.** The paper trains each DSSA model with three seeds (0, 1 and 2) and reports the mean, so its DSSA numbers differ slightly from the ones here. The baselines were trained once, with seed 0, so their numbers are the same in both. See [How these results relate to the paper](#how-these-results-relate-to-the-paper).

We add one attention module, **Dual Sparse Selection Attention (DSSA)**, to three YOLO generations and compare each one with its own plain baseline. All six models use the same data, training settings and evaluation, and all are trained from scratch.

**Main finding (seed 0, test split):** DSSA improved YOLOv12n (+2.29 mAP50) and YOLO11n (+1.04 mAP50), but not YOLO26n (−0.85 mAP50). The plain YOLO26n baseline has the highest test score of all six models.

## Results

All values are percentages, measured with `best.pt` at 640×640. Bold marks the best value in each column.

### Test split (968 images)

| Model | Precision | Recall | F1 | mAP50 | mAP50-95 |
|---|---:|---:|---:|---:|---:|
| YOLO11n | 84.27 | 80.69 | 82.44 | 86.03 | 45.68 |
| YOLO11n + DSSA | 85.25 | 81.59 | 83.38 | 87.07 | 46.69 |
| YOLOv12n | 84.63 | 78.87 | 81.65 | 85.04 | 45.35 |
| YOLOv12n + DSSA | **86.81** | 81.58 | 84.12 | 87.33 | 46.69 |
| YOLO26n | 85.07 | **83.27** | **84.16** | **87.59** | **46.96** |
| YOLO26n + DSSA | 85.06 | 81.57 | 83.28 | 86.74 | 46.31 |

### Validation split (960 images)

| Model | Precision | Recall | F1 | mAP50 | mAP50-95 |
|---|---:|---:|---:|---:|---:|
| YOLO11n | 86.09 | 82.57 | 84.29 | 88.28 | 48.67 |
| YOLO11n + DSSA | 85.99 | 83.39 | **84.67** | **89.11** | 49.15 |
| YOLOv12n | 85.45 | 80.74 | 83.03 | 86.69 | 47.97 |
| YOLOv12n + DSSA | **87.35** | 81.79 | 84.48 | 88.40 | **49.18** |
| YOLO26n | 85.45 | **83.73** | 84.58 | 87.68 | 48.48 |
| YOLO26n + DSSA | 85.42 | 81.78 | 83.56 | 87.82 | 48.14 |

### Effect of adding DSSA (test split, percentage points)

| Model | Precision | Recall | F1 | mAP50 | mAP50-95 |
|---|---:|---:|---:|---:|---:|
| YOLO11n | +0.98 | +0.90 | +0.94 | +1.04 | +1.01 |
| YOLOv12n | +2.18 | +2.71 | +2.47 | +2.29 | +1.34 |
| YOLO26n | −0.01 | −1.70 | −0.88 | −0.85 | −0.65 |

### Per-class AP50 (test split)

| Model | Alternaria leaf spot | Rust | Frogeye leaf spot | Grey spot |
|---|---:|---:|---:|---:|
| YOLO11n | 83.62 | 91.95 | 94.69 | 73.86 |
| YOLO11n + DSSA | 84.38 | 92.40 | **96.11** | 75.39 |
| YOLOv12n | 81.51 | 91.96 | 94.25 | 72.45 |
| YOLOv12n + DSSA | 85.28 | **92.60** | 95.50 | **75.95** |
| YOLO26n | **87.31** | 92.55 | 94.99 | 75.49 |
| YOLO26n + DSSA | 86.35 | 92.22 | 94.81 | 73.59 |

Grey spot is the hardest class for every model. It is often confused with Alternaria leaf spot, as the confusion matrix below shows.

### How these results relate to the paper

Test split. The paper's DSSA values are mean ± SD over three seeds.

| Model | mAP50, here (seed 0) | mAP50, paper | mAP50-95, here (seed 0) | mAP50-95, paper |
|---|---:|---:|---:|---:|
| YOLO11n | 86.03 | 86.03 | 45.68 | 45.68 |
| YOLO11n + DSSA | 87.07 | 87.40 ± 0.31 | 46.69 | 46.84 ± 0.19 |
| YOLOv12n | 85.04 | 85.04 | 45.35 | 45.35 |
| YOLOv12n + DSSA | 87.33 | 87.48 ± 0.22 | 46.69 | 46.93 ± 0.21 |
| YOLO26n | 87.59 | 87.59 | 46.96 | 46.96 |
| YOLO26n + DSSA | 86.74 | 87.08 ± 0.49 | 46.31 | 46.27 ± 0.32 |

The conclusion is the same in both: DSSA helps YOLO11n and YOLOv12n. On YOLO26n it gives no measurable benefit, and the paper finds the small drop is within seed noise. Files for seeds 1 and 2 are not included here.

### Size, speed and training

| Model | Params (M) | GFLOPs* | Weights (MB) | FPS† | Epochs run | Best epoch | Training time (h) |
|---|---:|---:|---:|---:|---:|---:|---:|
| YOLO11n | 2.591 | 6.375 | 5.48 | 573.3 | 78 | 63 | 3.75‡ |
| YOLO11n + DSSA | 2.607 | 6.347 | 5.51 | 553.0 | 90 | 75 | 3.13 |
| YOLOv12n | 2.569 | 7.304 | 5.52 | 412.0 | 71 | 56 | 3.98 |
| YOLOv12n + DSSA | 2.835 | 7.535 | 6.09 | 388.8 | 130 | 115 | 5.62 |
| YOLO26n | 2.505 | 5.747 | 5.40 | 512.2 | 101 | 86 | 3.86 |
| YOLO26n + DSSA | 2.522 | 5.719 | 5.43 | 525.5 | 95 | 80 | 3.64 |

\* GFLOPs are from the paper, which uses the same counter for both models in a pair. The baseline `summary.json` files show slightly different values (6.5, 7.46 and 5.9) because the baseline notebooks use Ultralytics' `get_flops`.
† Model forward pass only, batch 32, FP16, RTX 4050 Laptop GPU.
‡ Taken from `results.csv`; the run's `summary.json` has no training time.

### Example figures (YOLOv12n + DSSA)

Normalized confusion matrix, test split:

![Confusion matrix](yolov12n_dssa/eval/yolov12n_dssa_s0_20260930_102223/val_test/confusion_matrix_normalized.png)

Regions selected by DSSA on one test image:

![DSSA region selection](yolov12n_dssa/eval/yolov12n_dssa_s0_20260930_102223/dssa_region_selection.png)

## Method

DSSA makes attention sparse in two steps:

1. **Region selection:** the feature map is split into 4×4 regions, and each region keeps its 4 most relevant regions out of 16 (`k1 = 0.25`).
2. **Pixel selection:** within those regions, each pixel attends only to the top 50% of pixels (`k2 = 0.5`).

At 640×640 input, the 20×20 map has 400 positions, and each pixel attends to 50 of them.

| Model | Where DSSA is added |
|---|---|
| YOLO11n | Replaces the `C2PSA` block at layer 10 |
| YOLO26n | Replaces the `C2PSA` block at layer 10 |
| YOLOv12n | Inserted as a new layer 9 at the end of the backbone, since YOLOv12n has no `C2PSA` |

We wrote DSSA from its description in the Plants paper [2]. Details the paper does not specify (64-dimensional heads, 3×3 depthwise positional encoding) follow Ultralytics' own attention block. They are listed at the top of each `aldsod_dssa*.py` file.

## Dataset

ALDSOD [1], in YOLO format with 6,412 images and 4 classes. The dataset is **not included** here.

| Split | Images | Alternaria leaf spot | Rust | Frogeye leaf spot | Grey spot |
|---|---:|---:|---:|---:|---:|
| Train | 4,484 | 2,182 | 7,148 | 4,208 | 2,964 |
| Val | 960 | 528 | 1,720 | 966 | 536 |
| Test | 968 | 466 | 1,688 | 948 | 546 |

Class columns count labelled boxes. Expected layout:

```
ALDSOD DATASET/
├── train/images, train/labels
├── val/images,   val/labels
└── test/images,  test/labels
```

## Repository structure

```
├── ALDSOD_YOLO11n_baseline.ipynb     one notebook per model
├── ALDSOD_YOLO11n_DSSA.ipynb
├── ALDSOD_YOLOv12n_baseline.ipynb
├── ALDSOD_YOLOv12n_DSSA.ipynb
├── ALDSOD_YOLO26n_baseline.ipynb
├── ALDSOD_YOLO26n_DSSA.ipynb
└── <model>_baseline/ and <model>_dssa/
    ├── code/                DSSA module (DSSA folders only)
    ├── config/              data.yaml, training arguments, environment, DSSA model YAML
    ├── runs/<run>/          results.csv, curves, weights/best.pt and last.pt
    ├── eval/<run>/          metrics, per-class results, speed, plots
    ├── predictions/<run>/   12 sample test detections
    └── weights/yolo26n.pt   downloaded by Ultralytics for its AMP check, not used for training
```

In each `eval/<run>/` folder, start with `summary.json` (all main numbers), `per_class_metrics.csv` and, for DSSA models, `delta_vs_baseline.csv`.

## How to run

### 1. Install

These runs used Python 3.12.14, PyTorch 2.14.0 (CUDA 12.6) and Ultralytics 8.4.165 on Windows 11 with an RTX 4050 Laptop GPU. Install a CUDA build of PyTorch first, then:

```bash
pip install ultralytics==8.4.165 pandas matplotlib pyyaml jupyter
```

### 2. Set the paths and batch size

In the configuration cell (section 2) of each notebook:

- Set `DATASET_ROOT` and `OUTPUT_ROOT` to your own folders.
- Set `BATCH = 16` and `WORKERS = 0` to match these runs. **The notebooks default to `BATCH = 32` and `WORKERS = 4`**, but the saved training arguments show 16 and 0 for all six models.

### 3. Train and evaluate

Run each notebook from top to bottom in a fresh kernel. Run a baseline before its DSSA version, because the DSSA notebook reads the baseline's `summary.json` for the comparison. Each run gets a new timestamped name, so earlier results are not overwritten.

### 4. Use the trained weights

Baseline models load directly. DSSA models need their module imported first:

```python
import sys
sys.path.insert(0, "yolov12n_dssa/code")
import aldsod_dssa_v12  # needed to load the DSSA weights

from ultralytics import YOLO

model = YOLO("yolov12n_dssa/runs/yolov12n_dssa_s0_20260930_102223/weights/best.pt")
model.predict("leaf.jpg", imgsz=640, conf=0.25, save=True)
```

| Model | Module to import |
|---|---|
| YOLO11n + DSSA | `yolo11n_dssa/code/aldsod_dssa_v11.py` |
| YOLOv12n + DSSA | `yolov12n_dssa/code/aldsod_dssa_v12.py` |
| YOLO26n + DSSA | `yolo26n_dssa/code/aldsod_dssa.py` |

## Training settings

The same for all six models, following the protocol in [1] except for the batch size:

| Setting | Value |
|---|---|
| Epochs | 200 maximum, early stopping after 15 epochs without improvement |
| Batch / image size | 16 (gradients accumulated to a nominal 64) / 640 |
| Optimizer | SGD, momentum 0.937, weight decay 0.0005 |
| Learning rate | 0.01, linear decay to 0.0001, 3 warmup epochs |
| Augmentation | Mosaic (off for the last 10 scheduled epochs), horizontal flip, HSV, translation, scaling, random erasing |
| Pretrained weights | None |
| Seed | 0, deterministic mode |

## Limitations

- These are **single-seed** results. Differences of around one point can come from the random seed alone, so use the three-seed results in the paper for conclusions.
- The baselines have one seed only, both here and in the paper.
- Results cover one dataset and only the nano (`n`) model size.
- The batch size (16) differs from the 32 used in [1], so comparisons with that paper's numbers are approximate.

## References

1. Qin et al., *Lightweight real-time detectors of apple-leaf diseases operating on embedded devices*, PLOS ONE 21(7): e0352500, 2026. [doi:10.1371/journal.pone.0352500](https://doi.org/10.1371/journal.pone.0352500)
2. Zhang, Tian and Zhang, *Apple Leaf Disease Detection Based on Improved YOLOv11 with DSSA Mechanism*, Plants 15(12): 1928, 2026. [mdpi.com/2223-7747/15/12/1928](https://www.mdpi.com/2223-7747/15/12/1928)

## Paper

Ayush Sonkar, Ayush Verma, Dheeraj Baheti, Gunjan Kosta and Deepak Rao Khadatkar. *Does sparse attention transfer across YOLO generations? DSSA for apple leaf disease detection.* Presented at ICRIEMSD 2026, 19–20 November 2026.

Department of Computer Science and Engineering, Shri Shankaracharya Institute of Professional Management & Technology, Raipur, Chhattisgarh, India.

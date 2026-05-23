# RBC Faster R-CNN Backbone Comparison

This repository contains a controlled object detection experiment for RBC 3-class detection.

The experiment fixes the **Faster R-CNN detection framework** and compares three CNN backbones:

- ConvNeXt-Tiny
- EfficientNet-B0
- MobileNetV3-Large

The goal is not to claim that these CNNs are standalone object detectors. Instead, each model is used as the **feature extraction backbone** inside Faster R-CNN.

---

## Task

| Item | Setting |
|---|---|
| Task | RBC 3-class Object Detection |
| Classes | Normal RBC / Sickle Cell Anemia / Thalassemia |
| Dataset Format | YOLO annotation |
| Input Size | 512 × 512 |
| Detector | Faster R-CNN |
| Pretraining | ImageNet-pretrained backbone |
| Epochs | 15 |
| Batch Size | 4 |
| Optimizer | AdamW |
| Learning Rate | 0.0003 |
| Weight Decay | 0.05 |

---

## Evaluation

The team-defined score is:

```text
total = Precision × 0.1 + Recall × 0.1 + mAP50-95 × 0.8
```

Precision and recall were computed with:

- score threshold: 0.25
- IoU threshold: 0.5

---

## Results

| Model                            |   Params(M) |   Best Epoch |   Precision |   Recall |   mAP50-95 |   mAP50 |   mAP75 |   Total |
|:---------------------------------|------------:|-------------:|------------:|---------:|-----------:|--------:|--------:|--------:|
| ConvNeXt-Tiny + Faster R-CNN     |       45.06 |            7 |      0.3036 |   0.7583 |     0.3284 |  0.5405 |  0.3351 |  0.3689 |
| EfficientNet-B0 + Faster R-CNN   |       20.59 |           12 |      0.3717 |   0.7457 |     0.3349 |  0.5462 |  0.3368 |  0.3796 |
| MobileNetV3-Large + Faster R-CNN |       20.13 |           15 |      0.386  |   0.7279 |     0.3387 |  0.5514 |  0.3419 |  0.3824 |

---

## Key Finding

**MobileNetV3-Large + Faster R-CNN** achieved the highest total score (0.3824) with 20.13M parameters.

Current results should be interpreted as a **backbone ablation study under a fixed Faster R-CNN framework**. The total scores are in the 0.36-0.38 range, so this is a useful baseline comparison rather than a fully optimized detector.

---

## Repository Structure

```text
.
├── notebooks/
│   └── faster_rcnn_backbone_comparison.ipynb
├── results/
│   ├── backbone_comparison.csv
│   ├── figures/
│   ├── histories/
│   └── summaries/
├── docs/
│   └── faster_rcnn_backbone_result_summary.md
├── checkpoints/
│   └── README.md
├── data/
│   └── README.md
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Data

The dataset is not included in this repository.

Expected Kaggle-style dataset structure:

```text
tpdataset/
├── data.yaml
├── train/
│   ├── images/
│   └── labels/
└── valid/
    ├── images/
    └── labels/
```

---

## Notes

- Large checkpoint files are not included in the repository package.
- If checkpoints are needed, store them separately using Git LFS, cloud storage, or GitHub Releases.
- The uploaded notebook is output-stripped for cleaner GitHub tracking.

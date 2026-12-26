# License Plate OCR Dataset

This repository contains a dataset for **license plate text recognition (OCR)**.

The dataset is organized in a format compatible with the custom training pipeline of [docTR](https://github.com/mindee/doctr).

## Dataset Structure

```text
dataset/
├── train/
│   ├── images/
│   └── labels.json
│
└── val/
    ├── images/
    └── labels.json
```

## Dataset Description

- **Task:** License plate text recognition (OCR).
- **Training set:** Images and corresponding text annotations.
- **Validation set:** Images and corresponding text annotations.
- **Annotation format:** JSON (`labels.json`).
- **Framework compatibility:** [docTR](https://github.com/mindee/doctr).

Each image represents a cropped license plate, and its corresponding annotation provides the ground-truth text transcription.

## Dataset Source

The dataset was prepared using Roboflow:

[License Plate Project – Roboflow](https://app.roboflow.com/cells-iqa2a/licence-plat-project)

## Intended Use

This dataset can be used for:
- Training custom OCR recognition models.
- Evaluating license plate recognition architectures.
- Comparing OCR model performance.
- Research on automatic license plate recognition (ALPR).

## Acknowledgment

If you use this dataset in your research, please acknowledge its source and refer to the original Roboflow project.
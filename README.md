# Cross-Frequency Generalization in Side-Scan Sonar Pipeline Detection

This repository contains the Python scripts, experimental configurations, and results associated with my bachelor's thesis in Cognitive Science and Artificial Intelligence at Tilburg University (2026).

**Author:** Julian van Dijk  
**Supervisor:** Dr. Silvy Collin

## Research Objective

This study investigates the extent to which changing side-scan sonar frequency affects the generalization performance of a deep-learning pipeline detector.

Two YOLO11s models were trained separately on low-frequency (455 kHz) and high-frequency (900 kHz) sonar images and evaluated within and across their respective frequency domains.

## Dataset

The SubPipe dataset (Álvarez-Tuñón et al., 2024) was used for this study.

- Dataset: https://zenodo.org/records/10808161
- Research paper: https://doi.org/10.48550/arXiv.2401.17907

The original dataset is not included in this repository and must be downloaded separately.

## Repository Structure

- `scripts/` — Dataset exploration, preprocessing, chronological splitting, model training, and evaluation.
- `configs/` — YOLO dataset configuration files.
- `results/` — Experimental results, training configurations, and training curves.
- `requirements.txt` — Python packages and their versions.

## Experimental Results

| Training → Testing | Precision | Recall | mAP50 | mAP50–95 |
|---|---:|---:|---:|---:|
| LF → LF | 0.988 | 0.950 | 0.975 | 0.396 |
| LF → HF | 0.856 | 0.832 | 0.899 | 0.451 |
| HF → LF | 0.309 | 0.412 | 0.195 | 0.021 |
| HF → HF | 0.986 | 0.953 | 0.967 | 0.544 |

The results demonstrate asymmetric cross-frequency generalization under the investigated conditions. The LF-trained model demonstrated stronger cross-frequency generalization than the HF-trained model.

## Experimental Environment

- Python 3.11.7
- Ultralytics 8.4.172
- PyTorch 2.14.1+cu126
- NVIDIA GeForce RTX 4090 (24 GB)
- CUDA 12.6

## Reproducing the Experiments

1. Download the original SubPipe dataset.
2. Create a Python virtual environment and install the required dependencies.
3. Run the dataset preparation and chronological splitting scripts.
4. Train the LF and HF models separately using the provided training configurations.
5. Evaluate both models on the LF and HF test sets.

File paths in the scripts and configuration files may need to be adjusted to match the local environment. A compatible CUDA-enabled PyTorch installation is required to reproduce the original GPU training setup.
The scripts reflect the original experimental implementation. File paths and model checkpoint locations may need to be adjusted when reproducing the experiments. Running split_daatset.py replaces the previously generated YOLO dataset.

## Acknowledgements

I would like to thank my thesis supervisor, Dr. Silvy Collin, for her guidance and feedback throughout this research. I also acknowledge the creators of the SubPipe dataset for making their data publicly available.

ChatGPT and assistance from fellow students were used during code development and debugging, as disclosed in the thesis.

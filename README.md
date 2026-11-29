# Deep Learning for Breast Cancer Image Classification

Final project for the **Predictive and Descriptive Learning** course — *Jorida Milaqi*, January 2026.

The project explores the fundamentals of deep learning through controlled experiments on breast ultrasound images (binary classification: **benign vs malignant**).

## Models compared
1. **Feed-forward neural network (FFNN)** — baseline, to show the limits of fully connected layers on images
2. **Convolutional neural network (CNN)** — spatial feature learning
3. **Transfer learning with MobileNetV2** — pretrained architecture

Regularization (dropout, data augmentation) and normalization are analysed along the way, with learning curves for each model and a final comparison.

## Dataset
[Breast Ultrasound Images Dataset](https://www.kaggle.com/datasets/aryashah2k/breast-ultrasound-images-dataset) (Kaggle). It is downloaded automatically in the notebook via `kagglehub`; "normal" images and segmentation masks are excluded. The data is not included in this repository.

## Contents
| File | Description |
|---|---|
| `PRDL_MILAQI.ipynb` | Full notebook (code, outputs, comments) |
| `report/PRDL_report_Milaqi.pdf` | Final written report |
| `requirements.txt` | Python dependencies |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook PRDL_MILAQI.ipynb
```
A Kaggle account may be required for `kagglehub` to download the dataset.

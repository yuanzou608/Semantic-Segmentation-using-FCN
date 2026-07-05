# Semantic Segmentation using Fully Convolutional Networks (FCN)

Semantic segmentation project implemented with **PyTorch**, based on an **EfficientNet-B0 backbone** and an improved multi-scale FCN architecture.

This project was completed for **FIT5215 Deep Learning** at **Monash University**.

---

## Overview

This project implements a Fully Convolutional Network (FCN) for semantic segmentation on the **PASCAL VOC 2012** dataset.

Starting from a baseline FCN model, the network is further improved by introducing multi-scale feature fusion and skip connections to enhance segmentation accuracy, particularly around object boundaries.

---

![Front](docs/images/front.png)

## Dataset

**PASCAL VOC 2012**

- 20 object classes + background
- 1,464 training images
- 1,449 validation images

Example classes include:

- Person
- Car
- Dog
- Cat
- Bicycle
- Bus
- Bottle
- Chair
- Sofa
- TV Monitor

---

## Pipeline

```text
Input Image
      │
      ▼
EfficientNet-B0 Backbone
      │
      ▼
Multi-scale Feature Extraction
      │
      ▼
Feature Fusion
      │
      ▼
FCN Decoder
      │
      ▼
Segmentation Mask
```

---

## Features

- Fully Convolutional Network (FCN)
- EfficientNet-B0 pretrained backbone
- Multi-scale feature fusion
- Skip connections
- Dice Loss
- Cross Entropy Loss
- Polynomial Learning Rate Scheduler
- PyTorch implementation

---

## Project Structure

```text
Semantic-Segmentation/
│
├── README.md
├── notebooks/
│   └── semantic_segmentation.ipynb
│
├── docs/
│   └── images/
│       ├── front.png
│       ├── loss&mIoU.png

```

---

## Baseline Model

The baseline model consists of

- EfficientNet-B0 backbone
- FCN decoder
- Bilinear upsampling
- Cross Entropy Loss

---

## Improved Model

Compared with the baseline FCN, the improved model introduces

- Multi-scale feature fusion
- Skip connections
- Dice Loss
- Better feature refinement
- Improved object boundary segmentation

These modifications improve the segmentation performance while keeping the model lightweight.

---

## Evaluation Metrics

The following metrics are used for evaluation.

- Mean IoU (mIoU)
- Pixel Accuracy
- Precision
- Recall
- Dice Score
- Loss

---

## Results

![Front](docs/images/results.png)

### Training Curve



![Front](docs/images/loss&miou.png)

### Prediction Examples

Input Image -> Ground Truth -> Prediction

![Front](docs/images/example1.png)
![Front](docs/images/example2.png)
![Front](docs/images/example3.png)
![Front](docs/images/example4.png)
![Front](docs/images/example5.png)

---

### Baseline vs Improved Model

The improved FCN demonstrates

- Higher Mean IoU
- Better object boundary recovery
- More accurate small-object segmentation

---

## Technologies

- Python
- PyTorch
- torchvision
- NumPy
- Matplotlib

---

## Skills Demonstrated

- Semantic Segmentation
- Transfer Learning
- Fully Convolutional Networks
- Multi-scale Feature Fusion
- Deep Learning
- Computer Vision
- Model Evaluation
- PyTorch


---

## Author

**Yuan Zou**

Master of Artificial Intelligence

Monash University
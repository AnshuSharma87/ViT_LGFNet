# ViT-LGFNet: Hybrid Local–Global Vision Transformer Framework for Robust Plant Disease Detection

## Overview

ViT-LGFNet is a hybrid deep learning framework that combines the strengths of Convolutional Neural Networks (CNNs) and Vision Transformers (ViTs) for accurate plant disease classification. The model integrates local texture information and global contextual representations through a novel **bidirectional Cross-Attention Fusion** mechanism, providing both high classification performance and improved interpretability.

The framework has been developed for plant disease recognition using the **PlantVillage** dataset and includes explainable AI (XAI) visualizations such as Grad-CAM and Transformer Attention Rollout.

---

## Key Features

- Hybrid CNN–Vision Transformer architecture
- Local CNN Stem for fine-grained feature extraction
- Vision Transformer Encoder for global contextual learning
- Bidirectional Cross-Attention Fusion module
- Explainable AI using:
  - Grad-CAM
  - Transformer Attention Rollout
- Multi-seed statistical reproducibility analysis
- Computational complexity analysis
- Training convergence analysis

---

## Repository Structure

```
ViT-LGFNet/
│
├── Figures/
│   ├── Model Architecture ViT-LGFNet.jpg
│   ├── CNN with Attention Mechanism.jpg
│   ├── Cross Attention Mechanism.jpg
│   └── Vision Transformer.jpg
│
├── Notebooks/
│   ├── ViT-LGFNet_Epoch 8.ipynb
│   ├── ViT-LGFNet_Epoch 15 Convergence.ipynb
│   └── revisions_mobilevit_SEEDS.ipynb
│
├── Sample_Results/
│   ├── Training Vs Validation Accuracy-Loss Curves
│   ├── Visual Predictions
│   ├── Grad-CAM Interpretability Analysis
│   ├── Transformer Attention Rollout
│   ├── Heatmap
│   └── Performance Analysis
│
├── Requirements.txt
└── README.md
```

---

## Dataset

This work uses the **PlantVillage** dataset.

Original Dataset

> Hughes, D. P., & Salathé, M. (2015). *An Open Access Repository of Images on Plant Health to Enable the Development of Mobile Disease Diagnostics.*

Kaggle Mirror

https://www.kaggle.com/datasets/emmarex/plantdisease

---

## Model Architecture

The proposed ViT-LGFNet consists of:

1. Local CNN Stem
2. Vision Transformer Encoder
3. Bidirectional Cross-Attention Fusion Module
4. Feature Aggregation Module
5. Classification Head

The architecture effectively combines:

- Local texture features
- Global contextual dependencies
- Cross-modal feature interaction

---

## Experimental Setup

- Framework: PyTorch
- Programming Language: Python
- Platform: Kaggle
- GPU: NVIDIA Tesla T4 / P100
- Image Size: 224 × 224
- Optimizer: AdamW
- Learning Rate Scheduler: Cosine Annealing
- Loss Function: Cross-Entropy with Label Smoothing

---

## Performance

| Metric | Value |
|---------|------:|
| Mean Validation Accuracy | **95.15% ± 0.74** |
| Best Validation Accuracy | **96.28%** |
| Parameters | **4.08 Million** |
| GFLOPs | **1.8** |
| Inference Time | ~20 ms/image |

---

## Explainability

The repository includes visualization results generated using:

- Grad-CAM
- Transformer Attention Rollout
- Prediction Visualizations
- Training and Validation Curves
- Statistical Performance Analysis

These visualizations help interpret the learned representations and validate the decision-making process of the proposed model.

---

## Requirements

Install all required packages using:

```bash
pip install -r Requirements.txt
```


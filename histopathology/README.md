# Histopathology 7-Class Tissue Classification

> Classify microscopy tissue slides into 7 tissue types.

[Kaggle competition](https://www.kaggle.com/competitions/Histopathology-classification-alpha-ai-2-k-25)

## What's the problem?

Given a histopathology image (a microscopy slide of biological tissue), classify it into one of 7 tissue categories. This kind of classification has real medical applications since pathologists use tissue type to diagnose diseases.

The tricky part is that histopathology images look very similar to the untrained eye, and the dataset is small, so the model needs strong priors from pretrained weights to generalize at all.

## My approach

### Pretrained backbone via timm
I used a pretrained backbone from the `timm` library (PyTorch Image Models). `timm` gives you access to a lot of pretrained architectures with basically one line. You pick the model, set `pretrained=True`, and it loads weights trained on ImageNet.

The idea: a model that already knows how to detect textures, edges, and visual patterns from ImageNet can adapt those features to the medical domain with relatively little data.

### Augmentation with albumentations
Since the dataset is small, augmentation is critical. Albumentations applies random transforms during training (flips, rotations, color jitter, etc.) to artificially expand the dataset and reduce overfitting.

### Evaluation: Cohen's Kappa
The competition used Cohen's Kappa instead of plain accuracy. It accounts for the possibility of agreement by chance. A Kappa of 1.0 is perfect, 0.0 means the model is no better than random guessing.

### Config
- Input size: 224x224
- Batch size: 16
- Epochs: 12
- Device: CUDA if available, falls back to CPU

## Stack

`timm` `torch` `albumentations` `scikit-learn` `cv2`

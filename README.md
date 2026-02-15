# Image-Classification-using-ResNet50-with-Architectural-Enhancement

This project presents a deep learning framework for multi-class image classification of campus scenes.

The model combines a pretrained ResNet50 backbone with a lightweight Inception-style classification head and introduces a patch-based inference strategy for identifying dominant and secondary scene elements.

## Features

- Transfer learning with ResNet50
- Lightweight Inception-style head
- Two-stage fine-tuning strategy
- Patch-based inference for multi-class presence
- Class imbalance handling using weighted loss

## Dataset

- 1,872 real-world images collected by students
- 5 classes:
  - Buildings
  - Cars
  - Labs
  - People
  - Trees

## Training Details

- Image size: 224×224
- Batch size: 32
- Stage 1: frozen backbone training
- Stage 2: fine-tuning last layers

## Paper

The full research paper is available in the `/paper` folder.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

---

Created as part of a university deep learning project.

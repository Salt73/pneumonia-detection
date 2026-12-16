<h1 align="center">🩻 Pneumonia Detection — Custom Chest X-Ray CNN</h1>

<p align="center">
  <i>“Assisting clinical screening by spotting pneumonia patterns in chest X-rays with a custom Convolutional Neural Network.”</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TensorFlow-Keras_CNN-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow">
  <img src="https://img.shields.io/badge/Domain-Medical_Imaging-2a9d8f?style=for-the-badge" alt="Medical Imaging">
</p>

---

## 🎯 Project Overview

This project builds and trains a **custom Convolutional Neural Network (CNN)** in Keras/TensorFlow to classify pediatric chest X-ray radiographs into **Normal** vs. **Pneumonia** (`pneumonia detection.ipynb`).

### 🧪 Pipeline & Techniques
- **Image Preprocessing & Augmentation:** Rescaling, resizing, and data augmentation to improve generalization across varying X-ray exposures.
- **Custom CNN Architecture:** Stacked `Conv2D`, pooling, normalization, and dense classification layers tailored for binary medical image classification.
- **Evaluation:** Training/validation accuracy & loss curves plus confusion matrix and classification metrics.

> ⚠️ **Disclaimer:** Built for educational and research purposes only — not a substitute for professional medical diagnosis.

---

## 🚀 How to Run

```bash
git clone https://github.com/Salt73/pneumonia-detection.git
cd pneumonia-detection
pip install -r requirements.txt
jupyter notebook "pneumonia detection.ipynb"
```

---

<p align="center">Made with 🩻 and Python by <b>Mohammed Sultan</b></p>

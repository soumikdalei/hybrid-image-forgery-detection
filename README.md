# 🔍 Hybrid Image Forgery Detection using Deep Learning & Digital Watermarking

> A hybrid image forgery detection framework that combines **Deep Learning**, **Error Level Analysis (ELA)**, **Digital Watermarking**, and **Explainable AI (Grad-CAM)** to accurately detect manipulated images and verify their authenticity.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10-blue?logo=python">
  <img src="https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow">
  <img src="https://img.shields.io/badge/OpenCV-Image%20Processing-green?logo=opencv">
  <img src="https://img.shields.io/badge/License-MIT-blue">
  <img src="https://img.shields.io/badge/Status-Completed-success">
</p>

---

## 📌 Overview

With the rapid advancement of AI-powered image generation and editing tools, distinguishing authentic images from manipulated ones has become increasingly challenging.

This project presents a **hybrid image forgery detection system** that integrates multiple techniques to improve both **detection accuracy** and **image authenticity verification**.

The proposed framework combines:

- 🧠 Deep Learning (Transfer Learning)
- 🖼️ Error Level Analysis (ELA)
- 🔐 Digital Watermarking (DWT-DCT-SVD)
- 📊 Grad-CAM Explainability
- 📈 BER & Correlation Analysis

---

# 🚀 Features

- ✅ Fake Image Detection
- ✅ Error Level Analysis (ELA) Preprocessing
- ✅ Transfer Learning using CNN Models
- ✅ Digital Watermark Authentication
- ✅ Grad-CAM Heatmap Visualization
- ✅ Watermark Robustness Evaluation
- ✅ Hybrid Decision Framework
- ✅ Performance Comparison of Multiple CNN Models

---

# 🏗️ System Architecture

```text
                 Input Image
                      │
                      ▼
          Error Level Analysis (ELA)
                      │
                      ▼
        CNN Feature Extraction
   (ResNet50 | Xception | EfficientNet)
                      │
          ┌───────────┴───────────┐
          │                       │
          ▼                       ▼
 Image Classification     Digital Watermark
                              Verification
          │                       │
          └───────────┬───────────┘
                      ▼
             Fusion Decision Engine
                      │
                      ▼
     Authentic / Suspicious / Forged
                      │
                      ▼
          Grad-CAM Visualization
```

---

# 🛠️ Tech Stack

| Category | Technologies |
|----------|--------------|
| Language | Python |
| Deep Learning | TensorFlow, Keras |
| Computer Vision | OpenCV |
| Numerical Computing | NumPy |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Wavelet Processing | PyWavelets |
| Development Platform | Google Colab |

---

# 🧠 Deep Learning Models

The following Transfer Learning models were implemented:

- ✅ Xception
- ✅ ResNet50
- ✅ EfficientNet

Each model was trained and evaluated for image forgery detection.

---

# 🔐 Digital Watermarking

The authentication pipeline uses a hybrid watermarking approach based on:

- DWT (Discrete Wavelet Transform)
- DCT (Discrete Cosine Transform)
- SVD (Singular Value Decomposition)

Evaluation Metrics:

- Bit Error Rate (BER)
- Correlation Coefficient

---

# 📂 Dataset

**CASIA 2.0 Image Tampering Dataset**

Contains:

- Authentic Images
- Tampered Images

Forgery Types:

- Copy-Move
- Image Splicing
- Object Removal

---

# 📊 Explainable AI

To improve model interpretability, the project integrates **Grad-CAM**.

Grad-CAM helps visualize:

- Regions responsible for predictions
- Forged image locations
- CNN attention maps

---







---

# 📈 Evaluation Metrics

The project evaluates performance using:

- Accuracy
- Precision
- Recall
- F1 Score
- Validation Loss
- Bit Error Rate (BER)
- Correlation Coefficient

---

# 📷 Results

The project includes:

- Training Accuracy Graphs
- Validation Loss Graphs
- Confusion Matrices
- Grad-CAM Heatmaps
- Watermark Robustness Analysis
- Comparative Performance of CNN Models


# 🔮 Future Improvements

- Vision Transformer (ViT)
- Real-Time Image Forgery Detection
- Deepfake Video Detection
- REST API Deployment
- Web Application using Flask/FastAPI
- Mobile Application Support

---

# 🤝 Contributors

- **Soumik Dalei**
- **Sumit Bhanj**
- **Tusharkanta Bhal**
- **Rishav Singh**

---

# 📜 License

This project is licensed under the MIT License.

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

It helps others discover the project and motivates further development.

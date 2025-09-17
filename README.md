# Brain-Tumor-Classification
Developed a brain tumor classification system using MRI scans with deep learning (CNN) and machine learning models (PCA+SVM, Logistic Regression). Achieved 95.7% accuracy with CNN, surpassing ML baselines. Built preprocessing pipelines, visualized results, and deployed a Gradio web app for real-time detection.

# 🧠 Brain Tumor Classification using Deep Learning & Machine Learning

This project focuses on **classifying MRI brain scans** into tumor vs non-tumor categories using **deep learning (CNNs)** and **traditional machine learning (PCA + SVM, Logistic Regression)** approaches.  
The goal is to build a robust, interpretable, and deployable diagnostic system that assists in early tumor detection.

---

## 📌 Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Models Implemented](#models-implemented)
- [Results](#results)
- [Deployment](#deployment)
- [Installation & Usage](#installation--usage)
- [Visualizations](#visualizations)
- [Future Improvements](#future-improvements)
- [Acknowledgments](#acknowledgments)

---

## 📖 Overview
Brain tumors are life-threatening, and **early detection through MRI analysis** is crucial.  
This project demonstrates:
- Building and training **Convolutional Neural Networks (CNNs)** for image-based tumor classification.
- Comparing CNNs against **traditional ML approaches** (PCA + SVM, Logistic Regression).
- Designing **preprocessing pipelines** for medical imaging.
- Deploying the model using **Gradio** for real-time diagnostic prediction.
- Visualizing model performance using **confusion matrices & ROC curves** for clinical interpretability.

---

## 📊 Dataset
- MRI Brain Scans dataset (commonly available Kaggle dataset).  
- Categories: **Tumor** vs **Non-Tumor**.  
- Size: ~3,000+ MRI images.  
- Preprocessing steps:
  - Resizing images (128x128).
  - Normalization (pixel intensity scaling).
  - Data augmentation (rotation, flipping, zooming).

---

## ⚙️ Methodology
1. **Data Preprocessing**
   - Image normalization & augmentation.
   - Splitting into training/validation/testing sets.

2. **Model Building**
   - Deep Learning: Custom **CNN architecture**.
   - Traditional ML: **PCA + SVM** and **Logistic Regression** for baseline comparison.

3. **Evaluation Metrics**
   - Accuracy
   - Confusion Matrix
   - ROC-AUC Curve
   - MAE (for regression-style outputs, if any)

4. **Deployment**
   - Built a **Gradio interface** for real-time image classification.

---

## 🤖 Models Implemented

### 1. Convolutional Neural Network (CNN)
- Custom deep learning architecture using **TensorFlow/Keras**.
- Achieved **95.7% accuracy** on test data.
- Strong generalization and robustness.

### 2. PCA + Support Vector Machine (SVM)
- Dimensionality reduction with **PCA**.
- Classification with **SVM**.
- **Training Accuracy:** 93.5%  
- **Testing Accuracy:** 80.8%

### 3. Logistic Regression
- Simple baseline model.
- **Training Accuracy:** 100%  
- **Testing Accuracy:** 77.3%  
- Overfitting observed, highlighting CNN’s superior generalization.

---

## 📈 Results

| Model              | Training Accuracy | Testing Accuracy |
|--------------------|------------------:|-----------------:|
| CNN (Deep Learning)| -                 | **95.7%**        |
| PCA + SVM          | 93.5%             | 80.8%            |
| Logistic Regression| 100%              | 77.3%            |

✅ **CNN significantly outperforms traditional ML approaches**, making it more reliable for clinical applications.

---

## 🚀 Deployment
The project includes a **Gradio web application**:
- Upload an MRI scan.
- Model predicts **Tumor** or **Non-Tumor** in real-time.
- Built for **interactive diagnostic support**.

Run locally:
```bash
python app.py


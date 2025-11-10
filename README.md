# 🧬 Cervical Cancer Detection using Deep Learning

### 🩺 A Comparative Study of Machine & Deep Learning Models for Early Diagnosis

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)](https://www.tensorflow.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-red?logo=pytorch)](https://pytorch.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## 📘 Project Overview

Cervical cancer remains one of the leading causes of cancer-related deaths among women worldwide — yet it is **largely preventable** when detected early.  
This project presents a **comparative deep learning analysis** for predicting cervical cancer risk using the **UCI Cervical Cancer (Risk Factors) Dataset**.  

Five neural architectures were developed and evaluated:
- **Artificial Neural Network (ANN)**
- **Simple Recurrent Neural Network (RNN)**
- **Long Short-Term Memory (LSTM)**
- **1D Convolutional Neural Network (1D-CNN)**
- **TabNet (PyTorch)**

The goal was to assess the effectiveness of these models on structured health data and identify key risk factors contributing to cervical cancer.

---

## 🚀 Features

- Comprehensive **data preprocessing pipeline** (handling missing values, class imbalance, feature scaling).  
- Implementation of **five deep learning models** with TensorFlow/Keras and PyTorch TabNet.  
- **Hyperparameter tuning** using Keras Tuner (learning rate, dropout, neurons).  
- **Comparative evaluation** using Accuracy, Precision, Recall, F1-Score, and ROC–AUC metrics.  
- **Explainability & interpretability** — identifies key clinical risk factors (HPV infection, smoking duration, hormonal contraceptive use).  
- **Visual insights**: correlation heatmaps, confusion matrices, ROC curves, and training curves.

---

## 🧩 Dataset

**Source:** [UCI Machine Learning Repository – Cervical Cancer (Risk Factors)](https://archive.ics.uci.edu/dataset/383/cervical+cancer+risk+factors)

| Attribute | Description |
|------------|--------------|
| Records | 858 |
| Features | 36 |
| Target | Biopsy (1 = Cancer, 0 = No Cancer) |
| Type | Clinical tabular data |

---

## ⚙️ Tech Stack

| Category | Tools / Libraries |
|-----------|------------------|
| Language | Python 3.12 |
| Frameworks | TensorFlow, Keras, PyTorch TabNet |
| ML Utilities | Scikit-learn, Keras Tuner, Imbalanced-learn |
| Visualization | Matplotlib, Seaborn, Plotly |
| Environment | Google Colab |

---

## 🧠 Models & Results

| Model | Accuracy | Precision | Recall | F1-Score | AUC |
|--------|-----------|-----------|---------|-----------|------|
| ANN | **95.3%** | 0.67 | 0.55 | 0.60 | **0.97** |
| LSTM | 94.2% | 0.60 | 0.27 | 0.38 | 0.95 |
| TabNet | 94.7% | 0.75 | 0.27 | 0.40 | 0.63 |
| RNN | 93.6% | 0.47 | 0.50 | 0.48 | 0.97 |
| 1D-CNN | 93.6% | 0.47 | 0.50 | 0.48 | 0.82 |

> **Best Performing Model:** Optimized ANN with 95.3% accuracy and 0.97 AUC.

---


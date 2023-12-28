# Skin Cancer Classification via PSO-Optimized CNN

This project implements an advanced deep learning approach for the automated classification of skin lesions. By leveraging a **Convolutional Neural Network (CNN)** enhanced by **Particle Swarm Optimization (PSO)**, the system autonomously determines the most effective hyperparameters to maximize diagnostic precision.

## 📌 Project Overview
Developed as a terminal research project for the **Software Engineering** Machine Learning course, this study addresses the challenges of manual hyperparameter tuning in deep learning. The integration of PSO allows for a more robust search of the model's parameter space, specifically for the **HAM10000** dataset.

## 🛠️ Technical Implementation
* **Optimized Architecture:** A deep CNN architecture designed for high-dimensional dermoscopic feature extraction.
* **Evolutionary Optimization:** PSO-driven tuning of learning rates, filter sizes, and dense layer configurations.
* **Automated Pipeline:** Full end-to-end processing from image normalization to multi-class prediction.
* **Comparative Analysis:** Benchmarked against traditional Decision Tree models to validate neural network superiority.

---

## 📊 Analytical Results

### Model Topology
The optimized layer configuration ensures computational efficiency without compromising sensitivity.
![Model Architecture](images/model_summary.png)

### Learning Metrics
The following plots illustrate the convergence of the model during the PSO-optimized training phase.

| Training Accuracy | Training Loss |
| :---: | :---: |
| ![Model Accuracy](images/model_accuracy.png) | ![Model Loss](images/model_loss.png) |

---

## 🎯 Model Validation & Inference
The system was validated using a hold-out test set, demonstrating high categorical accuracy across Melanoma, Nevus, Basal Cell Carcinoma, and Benign Keratosis.

### Sample Classifications
![Predict 1](images/model_predict.png)
![Predict 2](images/model_predict2.png)

---

## 🧰 Engineering Stack
* **Language:** Python 3.x
* **Deep Learning:** TensorFlow / Keras
* **Image Processing:** OpenCV (Open Source Computer Vision Library)
* **Optimization:** Particle Swarm Optimization (PSO) Algorithm
* **Data Science:** NumPy, Pandas, Scikit-learn
* **Visualization:** Matplotlib, Seaborn

## 📂 Project Assets
* `/notebooks`: Core implementation of the CNN+PSO hybrid model.
* `/documents`: Comprehensive technical report (PDF) and presentation materials.
* `/images`: Visual performance metrics and architectural summaries.
* `/sample_images`: Raw input samples for local inference testing.

---
*Disclaimer: This repository does not host the raw HAM10000 dataset due to storage limitations. Please refer to Kaggle for data access.*
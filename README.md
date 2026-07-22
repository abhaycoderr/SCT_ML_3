# 🐱🐶 Dog vs Cat Classifier

**Machine Learning Project** | Image Classification

This project classifies images as either **Dog** or **Cat** using **HOG (Histogram of Oriented Gradients)** features and an **SVM (Support Vector Machine)** classifier.

---

## 📌 Project Overview

A classic **binary image classification** task implemented using traditional Computer Vision + Machine Learning techniques. 

Instead of heavy deep learning models, this project uses **manual feature extraction (HOG)** + **SVM**, making it lightweight, fast, and great for learning the fundamentals of image classification.

---

## ✨ Features

- HOG feature extraction for robust image representation
- Support Vector Machine (SVM) classifier
- Real-time prediction via Streamlit web app
- Easy-to-use prediction script
- Trained on Kaggle Dogs vs Cats dataset

---

## 🚀 Quick Start

### 1. Clone the Repository

git clone https://github.com/abhaycoderr/Classifier.git
cd Classifier


Train the Model:
python train_svm_project.py


Prediction (Single Image)
python predict.py



Launch Web App
streamlit run app.py



📊 Dataset

Dataset: Kaggle — Dogs vs Cats
Structure:textdata/
└── PetImages/
    ├── Cat/
    └── Dog/
Images are resized to 128x128 and converted to grayscale.




🛠️ Technical Approach

Preprocessing — Load → Grayscale → Resize
Feature Extraction — HOG Descriptor
Model — SVM with RBF kernel
Evaluation — Accuracy + Classification Report
Deployment — Streamlit Web Interface





Classifier/
├── data/PetImages/
│   ├── Cat/
│   └── Dog/
├── train_svm_project.py
├── predict.py
├── app.py
├── svm_model.joblib          # (Generated after training)
├── requirements.txt
└── README.md



📈 Expected Performance

Accuracy: Usually 85% – 92% (depending on the number of training images used)
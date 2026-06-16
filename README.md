# 🦠 COVID-19 Detection using Chest X-Ray Images

A Deep Learning project that detects **COVID-19 infection from Chest X-Ray images** using **TensorFlow** and **DenseNet architecture**.

This project was trained using Chest X-Ray image datasets and performs image-based prediction to classify different respiratory conditions.

---

## 📌 Project Overview

This project uses:

* TensorFlow / Keras
* DenseNet Preprocessing
* Transfer Learning
* Python
* Chest X-Ray Image Classification

The model predicts the disease category from an input X-Ray image and returns:

* Predicted Disease Type
* Confidence Score

---

## 📂 Dataset

Dataset used:

**COVID-19 Image Dataset**

Dataset contains multiple categories of Chest X-Ray images for disease classification.

### Classes

* COVID
* Viral Pneumonia
* Normal

---

## 🏗️ Project Structure

```plaintext
Covid_19_Model/
│
├── Covid_19_Main.py              # Prediction Script
├── Covid_19_Detection.ipynb      # Training Notebook
├── Covid_19_Detection.keras      # Saved Model
├── covid_train.csv               # Training Metadata
├── covid_test.csv                # Testing Metadata
├── Data/
│   ├── train/
│   └── test/
│
├── README.md
└── requirements.txt
```

---

## ⚙️ Installation

Clone repository:

```bash
git clone https://github.com/HanumeshGupta/Covid-19_Detection_Model
cd Covid_19_Model
```

Create virtual environment:

```bash
py -3.10 -m venv .venv
```

Activate environment:

### Windows

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## 📦 Requirements

Create `requirements.txt`

```txt
tensorflow
numpy
pandas
matplotlib
scikit-learn
```

Install:

```bash
pip install -r requirements.txt
```

---

## 🚀 Run Prediction

Update image path:

```python
img_path = r"your_image_path.jpeg"
```

Run:

```bash
python Covid_19_Main.py
```

Example Output:

```plaintext
Prediction: COVID
Confidence: 98.42%
```

---

## 🧠 Model Pipeline

1. Load Dataset
2. Encode Labels
3. Preprocess Chest X-Ray Images
4. Train Deep Learning Model
5. Save `.keras` Model
6. Load Model
7. Predict New Image

---

## 📊 Model Features

* DenseNet preprocessing
* Label Encoding for classes
* Confidence score prediction
* Image resizing to `224 × 224`
* TensorFlow inference pipeline
* Saved `.keras` model deployment

---

## 🔬 Future Improvements

* Streamlit Web App
* Grad-CAM Explainability
* Upload X-Ray Interface
* Cloud Deployment
* Better Evaluation Metrics
* Mobile App Integration

---

## 📚 Dataset Source

Kaggle Dataset:

https://www.kaggle.com/datasets/pranavraikokte/covid19-image-dataset

---


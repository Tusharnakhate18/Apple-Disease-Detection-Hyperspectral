# Apple-Disease-Detection-Hyperspectral
Apple disease classification using synthetic hyperspectral imaging and deep learning (ResNet50).

# 🍎 Apple Disease Detection using Hyperspectral Imaging

This project presents a deep learning–based approach for **apple disease classification** using **synthetic hyperspectral images generated from RGB images**. A **ResNet50** model is trained to classify healthy and diseased apples with improved accuracy.

---

## 🚀 Project Highlights
- RGB → Synthetic hyperspectral image generation (10 bands)
- PCA-based channel reduction
- ResNet50 transfer learning
- Confusion matrix & classification report
- Single image disease prediction

---

## 🧠 Methodology
1. Load and preprocess RGB apple images
2. Generate synthetic hyperspectral images
3. Save hyperspectral data as `.npy` files
4. Reduce spectral bands using PCA
5. Train ResNet50 deep learning model
6. Evaluate using accuracy, confusion matrix, and F1-score
7. Predict disease on new apple images

---

## 🗂 Dataset Structure
Train/
├── Normal_Apple/
├── Rot_Apple/
└── Other_Classes/

Test/
├── Normal_Apple/
├── Rot_Apple/
└── Other_Classes/

## After preprocessing:
hyperspectral_image/
├── Train/Class_Name/.npy
└── Test/Class_Name/.npy

---

## 🏗 Model Architecture
- ResNet50 (ImageNet pretrained)
- Global Average Pooling
- Dense (ReLU)
- Softmax output layer

---

## 📊 Evaluation Metrics
- Accuracy & Loss curves
- Confusion Matrix
- Precision, Recall, F1-score

---

## 🖼 Single Image Prediction
- Input: RGB apple image
- Output: Predicted disease class
- Visualized with label on image

---

## 🛠 Technologies Used
- Python
- OpenCV
- NumPy, Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

---

## ▶️ How to Run
```bash
pip install numpy opencv-python matplotlib tensorflow scikit-learn
```
- 1. Generate hyperspectral images

- 2. Train the model

- 3. Evaluate and test on new images


---

## ✅ Final Steps on GitHub
1. Go to **github.com → New Repository**
2. Paste the **repository name**
3. Add the **description**
4. Choose **Public**
5. Upload:
   - Notebooks (`.ipynb`)
   - Model (`.h5`)
   - README.md

---



# 🐱🐶 Image Classification using Convolutional Neural Networks (CNN)

## Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow/Keras to classify images of cats and dogs.

---

## Training History

The following graph shows the training and validation accuracy/loss during model training.

![Training History](training_history.png)

---

## Confusion Matrix

The confusion matrix illustrates the model's prediction performance on the test dataset.

![Confusion Matrix](confusion_matrix%20(1).png)

> **Note:** Since your filename contains a space and parentheses (`confusion_matrix (1).png`), use `%20` for the space. Alternatively, rename it to `confusion_matrix.png` and update the link.

---

## CNN Feature Maps

### Feature Maps - Convolution Layer 1

![Conv Layer 1](conv2d_feature_maps.png)

---

### Feature Maps - Convolution Layer 2

![Conv Layer 2](conv2d_2_feature_maps.png)

---

### Feature Maps - Convolution Layer 3

![Conv Layer 3](conv2d_3_feature_maps.png)

---

## Project Structure

```
ImageClassification_Demo/
│
├── ImageClassification_commented_updated (2).ipynb
├── README.md
├── training_history.png
├── confusion_matrix.png
├── conv2d_feature_maps.png
├── conv2d_2_feature_maps.png
└── conv2d_3_feature_maps.png
```

---

## Model Pipeline

```
Dataset
   ↓
Data Preprocessing
   ↓
CNN Model
   ↓
Training
   ↓
Evaluation
   ↓
Prediction
```

---

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- OpenCV
- Scikit-learn

---

## Results

- High classification accuracy
- Visualized learning curves
- Confusion matrix evaluation
- CNN feature map visualization

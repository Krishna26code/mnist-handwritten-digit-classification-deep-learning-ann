# MNIST Handwritten Digit Classification (ANN)

A simple **Artificial Neural Network (ANN)** built with TensorFlow/Keras to classify handwritten digits (0–9) using the classic **MNIST dataset**. The model also includes a predictive system that lets you test it on your own custom handwritten digit images.

## 📌 Overview

This project trains a deep learning model to recognize handwritten digits. It covers the complete pipeline — from loading and preprocessing data, building and training a neural network, evaluating performance, to running predictions on new custom images.

## 📊 Dataset

- **Source:** MNIST dataset (via `keras.datasets`)
- **Training data:** 60,000 grayscale images
- **Test data:** 10,000 grayscale images
- **Image dimensions:** 28x28 pixels, single channel (grayscale)
- **Classes:** 10 (digits 0–9)

## 🧠 Model Architecture

A simple feed-forward Artificial Neural Network (ANN):

```
Input (28x28) → Flatten → Dense(50, ReLU) → Dense(50, ReLU) → Dense(10, Sigmoid)
```

- **Optimizer:** Adam
- **Loss function:** Sparse Categorical Crossentropy
- **Epochs:** 10

## ✅ Results

| Metric | Accuracy |
|---|---|
| Training Accuracy | 98.9% |
| Test Accuracy | 97.2% |

A confusion matrix (visualized using a Seaborn heatmap) is included to analyze class-wise prediction performance.

## 🔍 Predictive System

The notebook includes a custom predictive pipeline that:
1. Takes an input image path
2. Converts it to grayscale
3. Resizes it to 28x28
4. Normalizes pixel values
5. Feeds it to the trained model
6. Outputs the predicted digit

This allows testing the model on your own handwritten digit images, not just the MNIST test set.

## 🛠️ Tech Stack

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib & Seaborn
- PIL (Pillow)

## 🚀 How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/mnist-digit-classification-ann.git
   ```
2. Open the notebook in Jupyter Notebook / Google Colab
3. Run all cells sequentially
4. To test on a custom image, provide its path when prompted in the predictive system section

## 📂 Project Structure

```
├── MNIST_Handwritten_Digit_Classification.ipynb
└── README.md
```

## 🔮 Future Improvements

- Implement a **CNN (Convolutional Neural Network)** for improved accuracy over the current ANN
- Add **data augmentation** (rotation, zoom, shift) to make the model more robust on custom handwritten images
- Add **Dropout / Batch Normalization** layers to reduce overfitting
- Perform **hyperparameter tuning** (learning rate, number of layers, neurons per layer)
- Build and deploy a **Streamlit web app** for a live, interactive digit prediction demo
- Add support for **batch predictions** on multiple custom images at once

## 🙋‍♂️ Author

**Krishna Sharma**

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

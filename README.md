# 🦴 Bone Fracture Classification Using Deep Learning

<p align="center">
  <b>AI-Based Bone X-Ray Image Classification using CNN</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/TensorFlow-Deep%20Learning-orange?logo=tensorflow" />
  <img src="https://img.shields.io/badge/Keras-CNN-red?logo=keras" />
  <img src="https://img.shields.io/badge/Platform-Google%20Colab-yellow?logo=googlecolab" />
</p>

---

## 📌 About The Project

Bone Fracture Classification is a Deep Learning project that uses **Convolutional Neural Networks (CNN)** to analyze bone X-ray images and identify whether a bone is fractured or non-fractured.

The system processes X-ray images and predicts the corresponding category using a trained CNN model.

## 🎯 Project Objectives

- Detect bone fractures from X-ray images.
- Classify images into Fractured and Non-Fractured categories.
- Apply CNN for medical image classification.
- Generate predictions from new X-ray images.

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| TensorFlow | Deep Learning |
| Keras | CNN Model |
| NumPy | Numerical Processing |
| Matplotlib | Image Visualization |
| PIL | Image Processing |
| Google Colab | Model Development |

## 🧠 CNN Architecture

The project uses a Sequential CNN architecture.

**Model Workflow:**

```text
Input X-Ray Image
       ↓
Image Preprocessing
       ↓
Convolutional Layer (32)
       ↓
Max Pooling
       ↓
Convolutional Layer (64)
       ↓
Max Pooling
       ↓
Convolutional Layer (128)
       ↓
Max Pooling
       ↓
Flatten Layer
       ↓
Dense Layer (128)
       ↓
Dropout (0.5)
       ↓
Sigmoid Output
       ↓
Classification Result
```

## 📂 Dataset

**Dataset:** FracAtlas Original Dataset

Source: [Kaggle - FracAtlas Original Dataset](https://www.kaggle.com/datasets/mahmudulhasantasin/fracatlas-original-dataset)

The dataset contains bone X-ray images used for fracture classification.

**Classification Categories:**
- 🦴 Fractured
- ✅ Non-Fractured

## 🔬 Model Configuration

| Parameter | Value |
|---|---|
| Image Size | 224 × 224 |
| Batch Size | 32 |
| Epochs | 10 |
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Activation | ReLU, Sigmoid |
| Dropout | 0.5 |
| Validation Split | 20% |

## 🚀 How to Run the Project

1. Clone this repository.
2. Open the `.ipynb` notebook in Google Colab.
3. Install the required dependencies.
4. Download the dataset using KaggleHub.
5. Run the image preprocessing cells.
6. Train the CNN model.
7. Save and load the trained model.
8. Upload an X-ray image for prediction.
9. View the classification result.

## 📊 Prediction Output

The trained model provides one of the following outputs:

| Input | Prediction |
|---|---|
| Bone X-ray with fracture | FRACTURE |
| Normal bone X-ray | NON-FRACTURE |

## 🔮 Future Enhancements

- Improve classification performance.
- Add prediction confidence scores.
- Develop a web-based interface.
- Test with independent X-ray images.
- Explore advanced CNN architectures.

## 👩‍💻 Project Information

**Project Name:** Bone Fracture Classification Using CNN

**Domain:** Artificial Intelligence | Deep Learning | Medical Image Processing

**Development Platform:** Google Colab

---

## ⚠️ Disclaimer

This project is developed for educational and research purposes only. It is not intended to replace professional medical diagnosis.

---

<p align="center">
  <b>Built with ❤️ using Python and Deep Learning</b>
</p>

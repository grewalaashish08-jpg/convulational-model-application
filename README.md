# CNN Model Applications

This repository contains implementations of Convolutional Neural Networks (CNNs) for image classification tasks using TensorFlow/Keras.

Two applications are implemented:

• **Happy Face Detection** – Binary classification (happy vs not happy)  
• **Hand Sign Recognition** – Multi-class classification for sign language digits

The project demonstrates how CNN architectures can be used to learn spatial features from images and perform accurate classification.

---

# Project Structure
conv-model-application
│
├── datasets
│ ├── train-happy.h5
│ ├── test-happy.h5
│ ├── train-signs.h5
│ └── test-signs.h5
│
├── notebooks
│ └── cnn-model-application.ipynb
│
├── results
│
├── requirements.txt
├── README.md
└── LICENSE


---

# CNN Architecture

The CNN model follows this architecture:

Input Image (64x64x3)
↓
Zero Padding
↓
Conv2D (32 filters, 7x7)
↓
Batch Normalization
↓
ReLU
↓
MaxPooling (2x2)
↓
Flatten
↓
Dense (Sigmoid)


For the **sign language classifier**, the architecture is:

Conv2D → ReLU → MaxPool
Conv2D → ReLU → MaxPool
Flatten
Dense (Softmax)


---

# Dataset

### Happy Face Dataset
Images labeled as:

* Happy
* Not Happy

Image size: **64x64 RGB**

---

### Sign Language Dataset

Images represent hand gestures for digits **0–5**.

Classes:

0 1 2 3 4 5


---

# Training Results

Happy Face Classifier:

• Training Accuracy: **~98%**  
• Test Accuracy: **~75%**

Sign Language Classifier:

• Multi-class classification using **softmax output layer**

---

# Technologies Used

- Python
- NumPy
- TensorFlow / Keras
- Matplotlib
- HDF5 datasets

---

# How to Run

Install dependencies:
pip install -r requirements.txt


Run the notebook:
jupyter notebook notebooks/cnn-model-application.ipynb


---

# Key Concepts Demonstrated

• Convolutional Neural Networks  
• Image preprocessing  
• Forward propagation  
• CNN architecture design  
• Binary classification  
• Multi-class classification  

---

# Future Improvements

- Data augmentation
- Hyperparameter tuning
- Model comparison (ResNet / EfficientNet)
- Deployment using FastAPI

---

# Author

Aashish Grewal

Machine Learning | Deep Learning

# Handwritten Digit Recognition using ANN

## About
This project uses an Artificial Neural Network (ANN) to recognize handwritten digits from 0 to 9.

## Dataset
- Kaggle Digit Recognizer
- 42,000 training images
- 28 × 28 pixel images
- 784 input features

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- TensorFlow / Keras
- Scikit-learn

## ANN Architecture
- Input Layer: 784 neurons
- Hidden Layer 1: 128 neurons (ReLU)
- Hidden Layer 2: 84 neurons (ReLU)
- Output Layer: 10 neurons (Softmax)

## Model Configuration
- Optimizer: Adam
- Loss: Sparse Categorical Crossentropy
- Dropout: 0.3 and 0.2

## Model Performance
- Training Accuracy: 99.29%
- Validation Accuracy: 97.46%

## Workflow
1. Data Loading
2. Data Preprocessing
3. Pixel Normalization
4. Train-Test Split
5. ANN Model Building
6. Model Training
7. Model Evaluation
8. Digit Prediction

## Conclusion
Built a handwritten digit recognition model using ANN with TensorFlow and Keras.

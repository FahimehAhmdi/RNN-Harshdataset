# Human Activity Recognition using RNN (LSTM & GRU)

## Overview

This project implements a Human Activity Recognition (HAR) system using Recurrent Neural Networks (RNNs). The goal is to classify human activities based on time-series sensor data collected from smartphone accelerometers and gyroscopes.

In this project, different RNN-based architectures are explored, including:

* LSTM (Long Short-Term Memory)
* GRU (Gated Recurrent Unit)

The models are trained and evaluated on the **UCI Human Activity Recognition Using Smartphones Dataset**.

---

## Dataset

The project uses the UCI HAR Dataset:

**Dataset:** Human Activity Recognition Using Smartphones
**Source:** UCI Machine Learning Repository

The dataset contains sensor measurements from smartphones worn by participants performing different activities.

### Activities

The model classifies six human activities:

1. WALKING
2. WALKING_UPSTAIRS
3. WALKING_DOWNSTAIRS
4. SITTING
5. STANDING
6. LAYING

---

## Project Workflow

The main steps of this project are:

1. Download and extract the UCI HAR dataset
2. Prepare and preprocess time-series sensor data
3. Split data into:

   * Training set
   * Validation set (90/10 split)
4. Build RNN-based classification models
5. Train models using PyTorch
6. Evaluate model performance

---

## Model Architecture

The implemented model is a configurable RNN classifier.

### Features:

* LSTM / GRU support
* Bidirectional RNN layers
* Multiple recurrent layers
* Dropout regularization
* Layer normalization
* Fully connected classification head

Architecture:

```
Input Sequence
      |
      ↓
Bidirectional LSTM / GRU
      |
      ↓
Dropout
      |
      ↓
Layer Normalization
      |
      ↓
Fully Connected Layers
      |
      ↓
Activity Classification
```

---

## Training

The models are trained using:

* Optimizer: AdamW
* Loss Function: Cross Entropy Loss
* Learning Rate: 1e-3
* Weight Decay: 1e-4
* Epochs: 10

Training process includes:

* Forward propagation
* Loss calculation
* Backpropagation
* Parameter optimization
* Validation accuracy monitoring

---

## Models

Two different models are trained:

### 1. Bidirectional LSTM

Configuration:

* Hidden size: 128
* Number of layers: 2
* Bidirectional: True

### 2. Bidirectional GRU

Configuration:

* Hidden size: 128
* Number of layers: 2
* Bidirectional: True

---

## Technologies Used

* Python
* PyTorch
* NumPy
* Matplotlib
* Jupyter Notebook

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/your-repository-name.git
```

Install required libraries:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## Project Structure

```
.
├── OnAcadamy_RNN_HARUS.ipynb
├── README.md
├── data/
└── requirements.txt
```

---

## Results

The models are evaluated based on classification accuracy on the validation dataset.

The notebook provides training logs for:

* Training loss
* Training accuracy
* Validation loss
* Validation accuracy

---

## Future Improvements

Possible improvements:

* Add confusion matrix visualization
* Perform hyperparameter tuning
* Add early stopping
* Compare with Transformer-based models
* Improve feature extraction methods

---

## Author

Developed as a Deep Learning project focused on time-series classification using Recurrent Neural Networks.

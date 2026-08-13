# Network Intrusion Detection Using Machine Learning

A machine learning-based **Network Intrusion Detection System (NIDS)** designed to identify normal and malicious network traffic using the **NSL-KDD dataset**.

The project explores both supervised and unsupervised machine learning approaches for detecting network attacks and analyzing patterns in network traffic.

## Overview

Network intrusion detection is an important cybersecurity task that involves identifying malicious or abnormal activity in network traffic.

This project uses the NSL-KDD benchmark dataset to develop and evaluate machine learning models for network traffic classification and anomaly detection.

The workflow includes:

```text
NSL-KDD Dataset
       ↓
Data Preprocessing
       ↓
Feature Encoding
       ↓
Feature Selection / Dimensionality Reduction
       ↓
Class Balancing
       ↓
Machine Learning Models
       ↓
Model Evaluation
       ↓
Intrusion / Attack Classification
```

## Dataset

### NSL-KDD

The **NSL-KDD dataset** is a widely used benchmark dataset for network intrusion detection research.

It contains network connection records belonging to different categories of network activity, including normal traffic and multiple types of attacks.

The attack categories include:

* DoS
* Probe
* R2L
* U2R
* Normal

The project also explores classification at the individual attack-class level.

## Data Preprocessing

The preprocessing pipeline includes:

* Handling categorical network features
* Encoding categorical variables
* Feature scaling
* Data cleaning
* Feature selection
* Dimensionality reduction using PCA
* Class balancing using SMOTE
* Train-test splitting

## Machine Learning Models

Multiple supervised and unsupervised approaches are explored.

### Supervised Learning

* Naive Bayes
* Decision Tree
* Random Forest
* AdaBoost
* Perceptron
* MLP Classifier
* XGBoost

### Unsupervised / Anomaly Detection

* K-Means
* DBSCAN
* Isolation Forest

### Dimensionality Reduction

* Principal Component Analysis (PCA)

## Model Evaluation

The models are evaluated using classification and anomaly-detection metrics including:

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC
* Confusion Matrix

The evaluation focuses on identifying how effectively different models distinguish normal network activity from malicious traffic.

## Key Components

### Classification

Supervised models are trained to classify network traffic into normal and attack categories.

### Anomaly Detection

Unsupervised techniques are explored to identify unusual network behavior without relying entirely on labeled attack classes.

### Class Imbalance

The dataset contains highly imbalanced attack classes. SMOTE is explored to improve representation of minority classes during model training.

### Feature Analysis

PCA is used to investigate dimensionality reduction and its effect on model performance.

## Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib
* Seaborn
* NSL-KDD
* Machine Learning
* Network Security

## Project Structure

```text
Network-Intrusion-Detection/
│
├── README.md
├── data/
│   └── README.md
│
├── notebooks/
│   └── network_intrusion_detection.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── feature_engineering.py
│   ├── models.py
│   └── evaluation.py
│
├── results/
│   ├── confusion_matrix.png
│   └── model_comparison.png
│
└── requirements.txt
```

## Results

The project compares multiple machine learning algorithms to understand their effectiveness for network intrusion detection.

Model performance is analyzed using:

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC

A model comparison is included in the `results/` directory.

> Results shown in this repository should correspond to the experiments actually performed in the project.

## Applications

The techniques explored in this project can be applied to:

* Network intrusion detection
* Cybersecurity monitoring
* Malicious traffic detection
* Network anomaly detection
* Security analytics
* Threat detection systems

## Skills Demonstrated

**Machine Learning | Network Security | Anomaly Detection | Classification | Feature Engineering | Dimensionality Reduction | Class Imbalance Handling | Model Evaluation | Python | Scikit-learn**

## Author

**Keerthana Nellyeri**

B.Tech Computer Science and Engineering (Artificial Intelligence)
Amrita Vishwa Vidyapeetham

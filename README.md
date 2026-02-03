# ECG Time-Series Classification

This repository contains an academic project focused on the classification of ECG time-series signals using classical machine learning techniques and signal-based feature extraction.

The project explores the full machine-learning pipeline for time-series data, from dataset analysis and preprocessing to feature engineering, model training, and performance evaluation, with particular attention to class imbalance and model reliability.

---

## Project Overview

The goal of this project is to classify ECG signals into multiple arrhythmia classes using a feature-based supervised learning approach.  
Rather than applying end-to-end deep learning, the focus is placed on **signal understanding**, **feature extraction**, and **model interpretability**, which are critical aspects in many audio and biomedical signal-processing applications.

Key aspects of the project include:
- Time-series signal analysis in the time and frequency domains  
- Feature engineering driven by signal-processing principles  
- Supervised classification using Support Vector Machines (SVM)  
- Rigorous model evaluation beyond accuracy metrics  

---

## Dataset

The dataset consists of ECG time-series signals sampled at **360 Hz**, organized as fixed-length segments.  
Each sample is labeled according to one of five arrhythmia classes.

- Training set: ~87k samples  
- Test set: ~22k samples  
- Each sample contains 187 signal values + 1 label  

The dataset is **highly imbalanced**, which motivates the use of balancing and augmentation strategies.

---

## Preprocessing

The following preprocessing steps are applied:

- Exploratory data analysis and waveform visualization  
- Train/test split handling  
- Feature normalization using **Min-Max scaling**, applied correctly to avoid data leakage  
- Separation of signal data and labels  

---

## Feature Extraction

A custom feature-extraction pipeline is implemented for each ECG signal, combining:

### Time-domain features
- Mean value  
- Standard deviation  
- Zero-Crossing Rate (ZCR), including mean and standard deviation  

### Frequency-domain features
- Spectral Flux and its statistics, computed from short-time spectral representations  

The resulting feature vectors capture both **morphological** and **rhythmic** characteristics of the signals.

---

## Machine Learning Model

- **Model:** Support Vector Machine (SVM)  
- **Kernels explored:** RBF and Polynomial  
- **Hyperparameters:** Tuned through empirical evaluation  

The model is trained on the extracted feature vectors rather than raw signals, emphasizing interpretability and robustness.

---

## Handling Class Imbalance

To address the strong class imbalance in the dataset, the following strategies are applied:

- Dataset balancing through class-wise sampling  
- Signal-level data augmentation, including:
  - Time stretching  
  - Amplitude scaling  

Augmentation is applied probabilistically to increase dataset diversity while preserving signal structure.

---

## Evaluation Metrics

Model performance is evaluated using:

- Accuracy (train and test sets)  
- Confusion matrix  
- Precision, recall, and F1-score  
- False-negative analysis (particularly critical for ECG classification)  

This evaluation highlights the trade-offs between overall accuracy and class-wise reliability, especially for minority classes.

---

## Results

After dataset balancing and augmentation:
- The classifier achieves more **balanced performance across all classes**  
- Recall and F1-score improve significantly for minority classes  
- The total number of false negatives is reduced  

The project demonstrates how **signal-aware feature engineering and data handling** can substantially improve ML performance on time-series data.

---

## Technologies Used

- Python  
- NumPy, Pandas  
- Scikit-learn  
- Librosa (for spectral features)  
- Matplotlib  

---

## Context

This project was developed as part of an academic course in machine learning and signal processing.  
It reflects a research-oriented approach to applying machine learning to structured signal data, with methodologies that are transferable to **audio signal processing**, **sound analysis**, and **music technology research**.

---

## Author

**Alessandro Antonio Lillo**  
MSc student in Music and Acoustic Engineering  
Politecnico di Milano

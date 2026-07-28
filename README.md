
# 📧 Spam Email Classification Using Machine Learning

## Overview

This project implements an Artificial Intelligence-based spam email filtering system using binary classification techniques. The objective is to automatically classify incoming emails as **Spam** or **Non-Spam (Ham)** by applying Natural Language Processing (NLP) and Machine Learning algorithms.

Developed as part of the **CP70069O Artificial Intelligence** coursework, the project evaluates multiple machine learning models and compares their performance using standard classification metrics.

---

## Project Information

* **Module:** Artificial Intelligence
* **Module Code:** CP70069O
* **Student Name:** Yasmeen Azmat Ali
* **Student ID:** 33150878

---

## Problem Statement

Email spam remains one of the most common cybersecurity and productivity challenges. This project aims to build an intelligent filtering system capable of identifying unwanted emails with high accuracy while minimizing false positives and false negatives.

The classification task is formulated as a binary problem:

* **Spam (1)**
* **Non-Spam / Ham (0)**

---

## Dataset

The project uses the **SMS Spam Collection Dataset** from Kaggle containing **5,574 labelled messages**.

Each record consists of:

* Email/SMS text
* Label (Spam or Ham)

Dataset preprocessing and feature extraction techniques are applied before model training.

---

## Methodology

### 1. Data Wrangling

* Dataset loading
* Missing value handling
* Duplicate removal

### 2. Exploratory Data Analysis (EDA)

* Class distribution analysis
* Text pattern exploration
* Spam vs Ham comparison

### 3. Data Preprocessing

* Lowercasing
* Punctuation removal
* Stopword removal
* Tokenization
* Lemmatization

### 4. Feature Engineering

* Count Vectorization (Bag of Words)
* TF-IDF Vectorization

### 5. Data Splitting

* Training Set: 80%
* Testing Set: 20%

---

## Machine Learning Models

The following binary classification algorithms were implemented and evaluated:

### Support Vector Machine (SVM)

* High-dimensional text classification
* Maximum-margin classifier

### Random Forest (RF)

* Ensemble learning approach
* Multiple decision trees

### Decision Tree (DT)

* Rule-based classification model
* Easy to interpret

### Naive Bayes (NB)

* Probabilistic classifier
* Efficient for text classification

---

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix

---

## Results

| Model         | Accuracy | Precision | Recall | F1-Score | AUC   |
| ------------- | -------- | --------- | ------ | -------- | ----- |
| SVM           | 98.95%   | 99.23%    | 96.25% | 97.72%   | 0.980 |
| Random Forest | 98.16%   | 99.20%    | 92.88% | 95.94%   | 0.963 |
| Decision Tree | 95.61%   | 90.04%    | 91.39% | 90.71%   | 0.941 |
| Naive Bayes   | 95.61%   | 90.04%    | 91.39% | 90.71%   | 0.941 |

### Best Performing Model

✅ **Support Vector Machine (SVM)** achieved the highest overall performance:

* Accuracy: 98.95%
* Precision: 99.23%
* Recall: 96.25%
* F1-Score: 97.72%
* AUC: 0.980

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* NLTK
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## Project Workflow

Dataset → Data Cleaning → Text Preprocessing → TF-IDF Feature Extraction → Model Training → Evaluation → Spam Classification

---

## Future Improvements

* Deep Learning-based Spam Detection
* BERT and Transformer Models
* Real-Time Email Classification
* Explainable AI (XAI) for prediction interpretation
* Deployment using Flask or Streamlit

---

## Repository Structure

```text
spam-email-classification/
│
├── Assesment_Project.ipynb   # Complete machine learning workflow
├── emails.csv               # Dataset used for training and testing
└── README.md                # Project documentation
```
---

## Author

**Yasmeen Azmat Ali**

MSc Artificial Intelligence
University of West London

---

## License

This project is developed for academic and educational purposes.

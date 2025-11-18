# 🛡️ Credit Card Fraud Detection  
_Using Softmax Regression + SMOTE for Imbalanced Classification_

---

## 📌 Project Overview
This project focuses on detecting fraudulent credit card transactions in a **highly imbalanced dataset**, where legitimate transactions overwhelmingly dominate fraud cases.  

While binary classification tasks often use Logistic Regression with sigmoid activation, this project applies **Softmax Regression with 2 classes** to demonstrate its performance in binary scenarios — and provide a foundation for scaling to multi-class problems.

To improve fraud detection accuracy, **SMOTE (Synthetic Minority Over-Sampling Technique)** is applied to rebalance the training set without leaking information from validation and test data.

---

## 🎯 Objectives

- Detect rare fraudulent activities among thousands of legitimate transactions
- Handle severe data imbalance using SMOTE
- Train a probability-based classifier using Softmax Regression
- Track metrics on train/validation sets to ensure generalization
- Demonstrate awareness of data leakage prevention during preprocessing

---

## 🧠 Methods and Techniques

| Component | Description |
|----------|-------------|
| Model | Softmax Regression (2-class classification) |
| Loss Function | Cross-Entropy Loss |
| Data Balancing | SMOTE applied only to training set |
| Feature Scaling | StandardScaler (fit on train only) |
| Metrics | Accuracy, Precision, Recall, F1-Score, Confusion Matrix |

---

## ❓ Why SMOTE?
Fraud cases represent **less than 0.2%** of the dataset.  
Without balancing, the model tends to always predict **Not Fraud**, resulting in:

> 🔺 High accuracy but ❌ zero ability to detect actual fraud  
> (which is operationally unacceptable)

SMOTE generates synthetic minority samples → gives the model more opportunity to learn fraud patterns.

---

## 📊 Dataset
- Source: Kaggle — *Credit Card Fraud Detection*
- Contains PCA-transformed anonymized features
- Target labels:
  - `0` → Legitimate
  - `1` → Fraud

---

## 🏗️ Project Structure

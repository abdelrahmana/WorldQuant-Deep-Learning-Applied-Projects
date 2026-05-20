# Yeast Protein Classification using Deep Learning

This project focuses on classifying yeast proteins into their respective cellular locations using Deep Learning. A major emphasis of this repository is handling high-dimensional data, combating **Overfitting**, and optimizing model performance using various **Regularization** techniques.

## 🧬 Project Overview
Predicting the localization site of proteins is a crucial task in bioinformatics. This project implements an optimized Deep Neural Network (DNN) to accurately classify yeast proteins based on their cellular features while ensuring the model generalizes well to unseen data.

## 🛡️ Overfitting & Regularization Techniques
To prevent the model from memorizing the training data (Overfitting) and ensure robust validation performance, the following regularizers were implemented and evaluated:
* **Dropout Layers:** Randomly deactivating neurons during training to prevent co-adaptation.
* **L1 & L2 Regularization (Weight Decay):** Penalizing large weights to keep the model simpler.
* **Early Stopping:** Halting the training process once the validation loss stops improving.
* **Batch Normalization:** Stabilizing learning and accelerating convergence.

## 📊 Dataset Features
The dataset contains structural and chemical attributes of yeast proteins, including:
* **McGeoch's method:** Signal sequence recognition.
* **von Heijne's method:** Signal peptidase cleavage site.
* **Score of hydrophobic patches** and amino acid content analysis.

## 🚀 Getting Started

### Prerequisites
Make sure you have the following libraries installed:
```bash
pip install tensorflow keras numpy pandas scikit-learn matplotlib
```

### How to Run
Clone the repository and run the main notebook or script:
```bash
git clone git@github.com-newaccount:abdelrahmana/WorldQuant-Deep-Learning-Applied-Projects.git
cd Yeast-Protein-Classification-Regularization
```

## 📈 Results & Insights
* **Without Regularization:** The model achieved high training accuracy but suffered from severe overfitting (large gap between training and validation loss).
* **With Regularization:** Implementing Dropout and L2 regularization successfully closed the generalization gap, resulting in a stable and reliable classifier.

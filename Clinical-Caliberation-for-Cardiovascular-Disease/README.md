# Clinical Calibration and Trustworthiness of ML Models for Cardiovascular Disease Prediction

## 📌 Overview

This project focuses on evaluating the **clinical reliability (calibration)** of machine learning models used for **cardiovascular disease (CVD) prediction**. Unlike traditional approaches that emphasize only accuracy, this work highlights the importance of **well-calibrated probabilities** for real-world clinical decision-making.

---

## 🎯 Objectives

* Evaluate multiple ML and DL models for CVD prediction
* Analyze **probability calibration** using Brier Score and reliability diagrams
* Perform **multi-dataset validation** for generalization
* Study the impact of **feature engineering (13 → 57 features)**
* Compare models using both **accuracy and clinical reliability**

---

## 📊 Datasets Used

* UCI Cleveland Dataset
* UCI Statlog Dataset
* UCI Hungarian Dataset
* MIMIC-IV (cardiac subset)

---

## ⚙️ Methodology

* Data preprocessing & feature engineering
* SMOTE-Tomek for class balancing
* Ensemble feature selection
* Hyperparameter tuning using **Optuna**
* Models used:

  * Traditional ML (Logistic Regression, Random Forest, SVM, etc.)
  * Gradient Boosting (XGBoost, LightGBM, CatBoost)
  * Deep Learning (Transformer-BiLSTM, TabNet-inspired)
  * Ensemble Models (Stacking, Voting)

---

## 📈 Evaluation Metrics

* Accuracy, Precision, Recall, F1-score
* ROC-AUC, MCC
* **Brier Score (Calibration)**
* Reliability Diagrams
* 10-Fold Cross Validation
* McNemar Statistical Test

---

## 🔬 Key Highlights

* Demonstrates that **high accuracy ≠ reliable probabilities**
* Stacking ensemble achieved strong balance of accuracy and calibration
* Multi-dataset validation improves robustness
* Feature engineering significantly improves performance

---

## 🚀 Results (Summary)

* Best Accuracy: ~90%
* Best AUC: ~0.95
* Best Calibration (Brier Score): ~0.086

---

## 📁 Project Structure

```
├── data/
├── notebooks/
├── models/
├── results/
├── figures/
├── src/
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone <https://github.com/Valamala/Final-year-project--2>
cd <Final year project-2>
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the main script / notebook

```bash
python main.py
```

---

## 📌 Future Work

* Model recalibration techniques (Platt scaling, isotonic regression)
* Federated learning for privacy-preserving healthcare
* Larger real-world datasets



---

## 📜 License

This project is for academic and research purposes.

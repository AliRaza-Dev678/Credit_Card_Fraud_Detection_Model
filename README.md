# 💳 Credit Card Fraud Detection Model

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=flat-square&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat-square&logo=jupyter)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-yellow?style=flat-square&logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)

A machine learning project that detects fraudulent credit card transactions using classification algorithms. The model is trained on a highly imbalanced dataset and applies techniques to handle class imbalance, achieving high accuracy in identifying fraudulent activity.

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Technologies Used](#-technologies-used)
- [Model Performance](#-model-performance)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Key Findings](#-key-findings)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🔍 Overview

Credit card fraud is a significant financial problem that costs consumers and financial institutions billions of dollars annually. This project builds a binary classification model to automatically identify whether a given transaction is **legitimate** or **fraudulent**, enabling real-time fraud prevention.

---

## 🎯 Problem Statement

Given a dataset of credit card transactions, the goal is to:

- Correctly classify each transaction as **fraudulent (1)** or **legitimate (0)**
- Handle the severe **class imbalance** (fraudulent transactions are rare)
- Minimize **false negatives** (missed fraud) while keeping false positives low

---

## 📊 Dataset

The project uses the popular [Kaggle Credit Card Fraud Detection dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud).

| Property | Details |
|---|---|
| Total Transactions | 284,807 |
| Fraudulent Transactions | 492 (~0.17%) |
| Legitimate Transactions | 284,315 (~99.83%) |
| Features | 30 (V1–V28 PCA components + `Time` + `Amount`) |
| Target Column | `Class` (0 = Legitimate, 1 = Fraud) |

> **Note:** Due to confidentiality, the original features have been transformed using PCA. Only `Time` and `Amount` are in their original form.

---

## 🔄 Project Workflow

```
Data Loading → Exploratory Data Analysis → Data Preprocessing
     → Handling Class Imbalance → Model Training → Evaluation → Conclusion
```

1. **Data Loading & EDA** — Understanding distribution, missing values, and class imbalance
2. **Data Preprocessing** — Feature scaling (`Amount`, `Time`), dropping irrelevant columns
3. **Handling Imbalance** — Applying under-sampling / SMOTE to balance the dataset
4. **Model Training** — Training classification algorithms on the processed data
5. **Model Evaluation** — Using Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrix
6. **Conclusion** — Identifying the best-performing model

---

## 🛠 Technologies Used

| Tool / Library | Purpose |
|---|---|
| **Python 3.8+** | Core programming language |
| **Jupyter Notebook** | Interactive development environment |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib / Seaborn** | Data visualization |
| **Scikit-learn** | ML models, preprocessing, and evaluation |
| **Imbalanced-learn** | Handling class imbalance (SMOTE / under-sampling) |

---

## 📈 Model Performance

The model was evaluated using metrics suitable for imbalanced classification:

| Metric | Score |
|---|---|
| **Accuracy** | ~99% |
| **Precision** | High |
| **Recall** | High |
| **F1-Score** | High |
| **ROC-AUC** | ~0.97+ |

> *Exact values can be found in the notebook output cells.*

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.8+ installed.

### 1. Clone the Repository

```bash
git clone https://github.com/AliRaza-Dev678/Credit_Card_Fraud_Detection_Model.git
cd Credit_Card_Fraud_Detection_Model
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn jupyter
```

### 3. Download the Dataset

Download the dataset from Kaggle:
👉 [Credit Card Fraud Detection – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

Place the `creditcard.csv` file in the project root directory.

### 4. Run the Notebook

```bash
jupyter notebook Credit_Card_Fraud_Detection_Model.ipynb
```

---

## 📁 Project Structure

```
Credit_Card_Fraud_Detection_Model/
│
├── Credit_Card_Fraud_Detection_Model.ipynb   # Main Jupyter Notebook
├── creditcard.csv                            # Dataset (download separately)
└── README.md                                 # Project documentation
```

---

## 💡 Key Findings

- The dataset is **heavily imbalanced** — naive models would classify everything as legitimate and still achieve ~99.8% accuracy, making standard accuracy a misleading metric.
- Applying **under-sampling or SMOTE** significantly improves the model's ability to detect fraud.
- **Recall** is the most critical metric here — missing a fraudulent transaction (false negative) is far more costly than a false alarm.
- Tree-based models (e.g., Random Forest, Decision Tree) tend to perform well on this type of tabular fraud data.

---

## 🔮 Future Improvements

- [ ] Deploy as a REST API using **Flask** or **FastAPI**
- [ ] Experiment with **XGBoost / LightGBM** for better performance
- [ ] Implement **real-time prediction** on a streaming data pipeline
- [ ] Add **cross-validation** and hyperparameter tuning with GridSearchCV
- [ ] Build an interactive dashboard using **Streamlit**

---

## 👤 Author

**Ali Raza**
- GitHub: [@AliRaza-Dev678](https://github.com/AliRaza-Dev678)

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use, modify, and distribute it.

---

> ⭐ If you found this project helpful, please give it a star on GitHub!

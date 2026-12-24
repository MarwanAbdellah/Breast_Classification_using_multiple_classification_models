# 🎗️ Breast Cancer Classification - Multiple Classification Models

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)]()
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.x-blue.svg)]()
[![XGBoost](https://img.shields.io/badge/XGBoost-green.svg)]()
[![Pandas](https://img.shields.io/badge/pandas-2.x-orange.svg)]()
[![Plotly](https://img.shields.io/badge/Plotly-purple.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Breast Cancer Classification using Multiple Classification Models** is a machine learning project that predicts whether a breast tumor is **malignant** or **benign** using seven classification models - Logistic Regression, Support Vector Classifier, Random Forest, XGBoost, Decision Tree, Gaussian Naive Bayes, and K-Nearest Neighbors. It covers full data preprocessing, exploratory data analysis, model comparison, and joblib-based model persistence, where the best model, Logistic Regression, reaches **97.5% accuracy** and finds **96% of malignant tumors** in repeated cross-validation.

---

## ✨ Key Features

### 🎯 1. Seven Classification Models
- **Logistic Regression**, **SVC**, **Random Forest**, **XGBoost**, **Decision Tree**, **Gaussian Naive Bayes**, and **K-Nearest Neighbors**.
- Model comparison across the full ensemble in the 98% notebook.

### ⚡ 2. Data Preprocessing
- Handling missing values, feature scaling, and normalization.
- Explicit comparison of **StandardScaler** vs. **Normalizer** impact on accuracy.

### 🔍 3. Exploratory Data Analysis
- Visualizations built with **Matplotlib**, **Seaborn**, and **Plotly**.
- Pre-generated charts in `Visualizations/` - histograms of mean radius/texture/area, scatter plots of worst compactness/concavity, and more.

### 📊 4. Performance Evaluation
- Metrics via accuracy score, confusion matrix, and classification report.
- Repeated 5-fold cross-validation (25 runs), so the scores don't depend on one lucky split.

### 📦 5. Model Persistence
- Trained models saved with **joblib** for later reuse.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Breast Cancer Dataset] --> B[EDA & Visualization]
    A --> C[Preprocessing StandardScaler/Normalizer]
    C --> D[Train/Test Split]
    D --> E[7 Classification Models]
    E --> F[Accuracy + Confusion Matrix + Report]
    F --> G[joblib Model Persistence]
```

---

## 🛠️ Technology Stack

### Backend / Core
- **Machine Learning**: scikit-learn (LogisticRegression, SVC, RandomForest, DecisionTree, GaussianNB, KNeighbors), XGBoost
- **Data Manipulation**: pandas, numpy

### Data & Processing
- **Preprocessing**: StandardScaler, Normalizer, train_test_split
- **Metrics**: accuracy_score, confusion_matrix, classification_report

### Visualization
- **Plotting**: matplotlib, seaborn, plotly express
- **Persistence**: joblib

---

## 🚀 Getting Started

### Prerequisites
- **Python 3.x**
- **Dataset**: Breast Cancer dataset (e.g., Kaggle `breast-cancer.csv`) with cell-nucleus diagnostic features. The notebooks load it from `/kaggle/input/breast-cancer-dataset/breast-cancer.csv`.

### 1. Repository Setup
```bash
git clone https://github.com/MarwanAbdellah/Breast_Classification_using_multiple_classification_models.git
cd Breast_Classification_using_multiple_classification_models
```

### 2. Install Dependencies
```bash
pip install numpy pandas matplotlib seaborn scikit-learn plotly joblib xgboost imbalanced-learn
```

### 3. Run the Notebooks
```bash
jupyter notebook breast-cancer-classification.ipynb        # Logistic Regression, 97% accuracy
jupyter notebook breast-cancer-classification-98.ipynb     # All models compared, with cross-validation
```
Run the cells sequentially to preprocess the data, train each model, and evaluate the results.

---

## 📏 Results

Repeated 5-fold cross-validation on all 569 rows (5 repeats). Balancing and scaling are fitted again inside each training fold. The ± value is the spread between the 25 runs.

| Model | Accuracy | Malignant recall | Malignant precision |
|---|---|---|---|
| **Logistic Regression** | **0.975 ± 0.011** | **0.961 ± 0.025** | 0.973 |
| SVC | 0.972 ± 0.014 | 0.960 ± 0.028 | 0.964 |
| K-Nearest Neighbors | 0.962 ± 0.012 | 0.946 ± 0.029 | 0.953 |
| XGBoost | 0.961 ± 0.017 | 0.953 ± 0.030 | 0.944 |
| Random Forest | 0.957 ± 0.021 | 0.944 ± 0.043 | 0.944 |
| Naive Bayes | 0.938 ± 0.018 | 0.900 ± 0.047 | 0.932 |
| Decision Tree | 0.938 ± 0.023 | 0.924 ± 0.043 | 0.913 |

Always answering "benign" would score 0.627. The 98% in the notebook name is Logistic Regression on a single split of 114 rows.

---

## 🧪 Testing & Verification

No automated test suite is included; verify results directly in the notebooks:

- **Classification reports** with precision, recall, and F1-score for Malignant (1) and Benign (0) classes.
- **Confusion matrices** rendered as Seaborn heatmaps.
- **Cross-validation table** - mean and spread for all seven models in `breast-cancer-classification-98.ipynb`.

---

## 📁 Project Structure

```text
Breast_Classification_using_multiple_classification_models/
├── breast-cancer-classification.ipynb       # Logistic Regression pipeline (97% accuracy)
├── breast-cancer-classification-98.ipynb    # Multi-model comparison pipeline (98% accuracy)
├── Visualizations/                          # EDA plots (pre-generated)
│   ├── radius_mean_hist.png
│   ├── texture_mean_hist.png
│   ├── perimeter_mean_hist.png
│   ├── area_mean_hist.png
│   ├── smoothness_mean_hist.png
│   ├── compactness_worst_scatter.png
│   ├── concavity_worst_scatter.png
│   ├── fractal_dimension_scatter.png
│   └── barplot.png
└── README.md
```

---

## 👤 Author

**Marwan Abdellah**
- **GitHub**: [@MarwanAbdellah](https://github.com/MarwanAbdellah)
- **LinkedIn**: [Marwan Abdellah](https://www.linkedin.com/in/marwan-abdellah/)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

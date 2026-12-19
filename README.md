# PageLeaf Customer Churn Prediction

## Project Overview
This project focuses on predicting customer churn for PageLeaf, a fictional subscription-based reading platform, using Machine Learning techniques.

## Objectives
- Explore and understand customer churn data.
- Build a baseline churn prediction model.
- Compare multiple machine learning algorithms.
- Tune model hyperparameters using Grid Search.
- Explain model predictions using feature importance.
- Perform an initial fairness analysis across customer regions.

## Tasks Completed

### Task 1 – Data Exploration and Baseline Model
- Dataset exploration and visualization.
- Missing value handling and categorical encoding.
- Logistic Regression baseline.
- Dummy Classifier comparison.
- Accuracy, precision, recall and confusion matrix evaluation.

### Task 2 – Model Comparison and Tuning
- Logistic Regression.
- Decision Tree.
- Random Forest.
- 5-fold stratified cross-validation.
- Random Forest hyperparameter tuning using Grid Search.

### Task 3 – Explainability and Fairness
- Logistic Regression coefficient analysis.
- Permutation feature importance.
- Region-wise performance comparison.
- Fairness observations and recommendations.

## Key Results
- Logistic Regression test accuracy: 75.62%
- Precision: 62.50%
- Recall: 51.02%
- F1-score: 56.18%
- ROC-AUC: 78.25%

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Repository Structure
```text
PageLeaf-Customer-Churn-Prediction/
├── README.md
├── requirements.txt
└── notebooks/
    ├── 01_Data_Exploration_and_Baseline.ipynb
    ├── 02_Model_Comparison_and_Tuning.ipynb
    └── 03_Explainability_Fairness.ipynb
```

## Disclaimer
This project uses a sample dataset for educational purposes. Model results are preliminary and should not be treated as production-ready predictions.

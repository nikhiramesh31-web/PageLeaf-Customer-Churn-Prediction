# PageLeaf Customer Churn Prediction

## Project Overview

This project focuses on predicting customer churn for **PageLeaf**, a fictional subscription-based reading platform, using Machine Learning techniques.

The goal is to identify customers who are likely to discontinue their subscriptions by analyzing customer behavior, subscription details, and engagement patterns.

This project demonstrates a complete machine learning workflow, including data exploration, preprocessing, model building, model comparison, hyperparameter tuning, explainability, and fairness analysis.


## Project Notebooks

### 1. Data Exploration and Baseline
[01_Data_Exploration_and_Baseline.ipynb](01_Data_Exploration_and_Baseline.ipynb)

Dataset exploration, data preprocessing, and baseline model development.

### 2. Model Comparison and Tuning
[02_Model_Comparison_and_Tuning.ipynb](02_Model_Comparison_and_Tuning.ipynb)

Comparing machine learning models and performing hyperparameter tuning.

### 3. Explainability and Fairness
[03_Explainability_Fairness.ipynb](03_Explainability_Fairness.ipynb)

Understanding feature importance, individual predictions, and fairness across customer groups.

## Model Performance

- **Selected Model:** Logistic Regression
- **Accuracy:** 75.62%
- **Precision:** 62.50%
- **Recall:** 51.02%
- **F1-Score:** 56.18%
- **ROC-AUC:** 78.25%

## Objectives

- Explore and understand customer churn data.
- Perform data cleaning and preprocessing.
- Build a baseline churn prediction model.
- Compare multiple machine learning algorithms.
- Tune model hyperparameters using Grid Search.
- Explain model predictions using feature importance.
- Evaluate model performance across different customer regions.
- Identify potential fairness concerns.

## Tasks Completed

### Task 1 – Data Exploration and Baseline Model

- Explored the customer churn dataset.
- Analyzed customer distribution and churn patterns.
- Identified and handled missing values.
- Applied categorical encoding and feature scaling.
- Built a Dummy Classifier as a baseline.
- Developed a Logistic Regression model.
- Evaluated performance using accuracy, precision, recall, and confusion matrix.

### Task 2 – Model Comparison and Tuning

Compared the following machine learning algorithms:

- Logistic Regression
- Decision Tree
- Random Forest

### Final Test Set Comparison

| Model | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.625 | 0.510 | 0.562 | 0.782 |
| Tuned Random Forest | 0.600 | 0.184 | 0.281 | 0.776 |

Logistic Regression was selected as the preferred model because it achieved higher recall, F1-score, and ROC-AUC than the tuned Random Forest on the test set. This makes it more suitable for identifying customers at risk of churn in this initial experiment.

Additional activities:

- Performed 5-fold Stratified Cross-Validation.
- Compared models using Precision, Recall, F1-score, and ROC-AUC.
- Applied Grid Search for Random Forest hyperparameter tuning.
- Evaluated the tuned model on test data.
- Identified Logistic Regression as the stronger overall model based on cross-validation results.

### Task 3 – Explainability and Fairness

- Analyzed Logistic Regression coefficients to understand feature influence.
- Identified important features associated with customer churn.
- Visualized the top 10 influential features.
- Evaluated model performance across different customer regions.
- Compared region-wise Precision, Recall, and F1-score.
- Visualized churn detection recall across customer regions.
- Documented potential fairness concerns and recommendations.

## Key Results

### Logistic Regression – Test Performance

| Metric | Score |
|---|---:|
| Accuracy | 75.62% |
| Precision | 62.50% |
| Recall | 51.02% |
| F1-score | 56.18% |
| ROC-AUC | 78.25% |

### Important Findings

- App rating was an important feature associated with customer churn predictions.
- Days since last login was another important churn indicator.
- Autopay status and recent reading activity also influenced predictions.
- Model performance varied across customer regions.
- Further investigation is required before drawing conclusions about fairness.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook
- GitHub

## Repository Structure

PageLeaf-Customer-Churn-Prediction/
│
├── 01_Data_Exploration_and_Baseline.ipynb
├── 02_Model_Comparison_and_Tuning.ipynb
├── 03_Explainability_Fairness.ipynb
├── subscription-churn-sample.csv
├── README.md
└── requirements.txt

## Installation and Usage

### 1. Clone the Repository

```bash
git clone https://github.com/nikhiramesh31-web/PageLeaf-Customer-Churn-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd PageLeaf-Customer-Churn-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Notebooks

Open the notebooks using Jupyter Notebook or Google Colab and execute the cells sequentially.

## Dataset Information

The project uses a sample customer subscription dataset created for educational and machine learning practice purposes.

**Dataset file:** `subscription-churn-sample.csv`

The dataset contains 800 customer records and 13 columns, including:

- Subscription plan
- Monthly fee
- Customer tenure
- App rating
- Reading activity
- Login activity
- Autopay status
- Customer region
- Churn status

### Loading the Dataset

After cloning the repository, load the CSV file using Pandas:

```python
import pandas as pd

df = pd.read_csv('subscription-churn-sample.csv')

print(df.shape)
display(df.head())
```

Expected dataset shape: `(800, 13)`.

The CSV file is included in this repository, so no separate dataset download is required.

## Disclaimer

This project is developed for educational purposes as part of a machine learning learning task.

The dataset is fictional, and the model is a preliminary predictive system. Its results should not be considered production-ready without further validation, testing, and monitoring.

## Author

**Nikhilesh Ramesh**

GitHub: [nikhiramesh31-web](https://github.com/nikhiramesh31-web)

---

If you find this project useful, feel free to explore the notebooks and learn from the implementation.

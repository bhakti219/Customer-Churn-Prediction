## Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to leave a service (churn) based on their account information, service subscriptions, and usage-related attributes.

The project uses the **IBM Telco Customer Churn dataset** containing over 7,000 customer records to explore churn patterns, preprocess customer data, train classification models, and evaluate their ability to identify customers at risk of leaving.

### Project Highlights

- Performed Exploratory Data Analysis (EDA) to understand customer behavior and identify patterns associated with churn.
- Cleaned and prepared the dataset, including handling missing values and removing irrelevant features.
- Applied feature preprocessing using `StandardScaler` for numerical features and `OneHotEncoder` for categorical features.
- Built and compared three classification models:
  - Logistic Regression
  - Decision Tree
  - Random Forest
- Evaluated model performance using Accuracy, Precision, Recall, F1-score, Confusion Matrix, and ROC-AUC.
- Experimented with different classification thresholds to study the trade-off between precision and recall.
- Created an end-to-end Scikit-learn Pipeline combining preprocessing and model training.

### Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Environment:** Jupyter Notebook
- **Model Persistence:** Joblib

### Dataset

IBM Telco Customer Churn dataset.

[Download dataset from Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

### Objective

The objective is to use customer data to identify patterns associated with churn and build a classification model that can help businesses identify customers who may be at risk of leaving their services.

# Credit Card Fraud Detection

A machine learning project that detects fraudulent credit card transactions using supervised learning techniques. The project includes data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and business insights through data visualization.

## Overview

Credit card fraud causes significant financial losses for banks and customers. This project builds a fraud detection pipeline that analyzes historical transaction data and predicts whether a transaction is fraudulent. Multiple machine learning models are trained and compared to identify the best-performing classifier.

## Features

* Data cleaning and preprocessing
* Exploratory Data Analysis (EDA)
* Handling class imbalance
* Feature engineering
* Fraud detection using multiple ML algorithms
* Model evaluation using standard classification metrics
* Feature importance analysis
* Visualizations for fraud patterns

## Dataset

The dataset contains historical credit card transactions with the following information:

* Transaction Amount
* Transaction Time
* Customer Features
* Transaction Features
* Fraud Label (0 = Legitimate, 1 = Fraud)

> **Note:** Fraudulent transactions are highly imbalanced compared to legitimate transactions.

## Machine Learning Models

The following models are implemented and compared:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

## Evaluation Metrics

Models are evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC Score
* Confusion Matrix

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

## Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── data/
│   └── creditcard.csv
│
├── notebooks/
│   └── fraud_detection.ipynb
│
├── images/
│
├── requirements.txt
├── README.md
└── LICENSE
```

## Workflow

1. Load and inspect the dataset.
2. Clean and preprocess the data.
3. Perform exploratory data analysis.
4. Handle class imbalance.
5. Train multiple machine learning models.
6. Evaluate model performance.
7. Compare results and identify the best model.
8. Visualize fraud trends and feature importance.

## Results

* Successfully trained multiple classification models for fraud detection.
* Compared models using Precision, Recall, F1-Score, and ROC-AUC.
* Generated visualizations to understand fraudulent transaction patterns.
* Identified the best-performing model for fraud prediction.

## Future Improvements

* Implement XGBoost and LightGBM.
* Perform hyperparameter tuning.
* Deploy the model using FastAPI or Flask.
* Add real-time fraud prediction.
* Explain predictions using SHAP.

## Tech Stack

**Python • Pandas • NumPy • Scikit-learn • Matplotlib • Seaborn**

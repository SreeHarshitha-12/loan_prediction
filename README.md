

**Loan Approval Prediction System**

---

### 📖 Description

This project aims to predict whether a loan application will be **approved or rejected** based on applicant details like income, credit history, employment status, and loan amount.

It is a **classification problem**, where the output is:

* `1 → Loan Approved`
* `0 → Loan Rejected`

---

### 🎯 Objective

To build a machine learning model that helps banks or financial institutions **automatically decide loan eligibility**, reducing manual work and improving decision accuracy.

---

### 📊 Dataset Description

Typical features used:

* **ApplicantIncome** → Income of applicant
* **CoapplicantIncome** → Income of co-applicant
* **LoanAmount** → Requested loan amount
* **Loan_Amount_Term** → Duration of loan
* **Credit_History** → 0 or 1 (important feature)
* **Gender** → Male/Female
* **Married** → Yes/No
* **Education** → Graduate/Not Graduate
* **Self_Employed** → Yes/No
* **Property_Area** → Urban/Semiurban/Rural

**Target Variable:**

* **Loan_Status** → Approved (Y) / Not Approved (N)

---

### ⚙️ ML Pipeline (What you do step-by-step)

1. **Data Collection**

   * Use dataset (Kaggle Loan Prediction dataset)

2. **Data Preprocessing**

   * Handle missing values (mean/mode)
   * Convert categorical → numerical (Label Encoding / One-Hot)
   * Feature scaling (if needed)

3. **Exploratory Data Analysis (EDA)**

   * Check distributions
   * Find important features (credit history is key)

4. **Train-Test Split**

   * Usually 80% train, 20% test

5. **Model Building**
   Use multiple models:

   * Logistic Regression
   * Decision Tree
   * Random Forest
   * SVM

6. **Hyperparameter Tuning**

   * Improve performance (GridSearchCV / RandomSearch)

7. **Model Evaluation**

   * Accuracy
   * Confusion Matrix
   * Precision / Recall

8. **Prediction**

   * Input new applicant data → predict approval

---

### 🧠 Key Insight

* **Credit History** is the most important factor
* Higher income + lower loan amount → higher chances
* Stable employment improves approval probability

---

### 🚀 Applications

* Banking systems
* Loan approval automation
* Risk assessment systems


# Loan-Prediction
# SreeHarshitha-12-loan_prediction
# loan
# loan_prediction

# laon

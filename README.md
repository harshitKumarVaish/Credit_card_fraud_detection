# Credit Card Fraud Detection

## Project Overview

In the modern banking ecosystem, the rapid growth of digital transactions has significantly increased the risk of fraudulent activities. Detecting credit card fraud in real time has become a critical necessity for financial institutions to minimize financial losses, reduce chargebacks, and maintain customer trust.

This project focuses on building a machine learning–based fraud detection system using historical transactional data. The dataset consists of approximately 1.85 million transactions from around 1,000 cardholders across 800 merchants over a two-year period. Among these, only 0.52% of transactions are fraudulent, making this a highly imbalanced classification problem.

The primary objective of this project is to develop a robust predictive model that can accurately identify fraudulent transactions while minimizing false positives. In addition to model development, a detailed cost-benefit analysis is performed to evaluate the financial impact of deploying such a system in a real-world banking environment.

---

## Objectives

- To analyze and understand transactional data for fraud detection  
- To handle class imbalance effectively using appropriate techniques (e.g., SMOTE)  
- To build and compare multiple machine learning models (Logistic Regression, KNN, Random Forest, XGBoost)  
- To optimize model performance with a focus on fraud detection (Recall)  
- To perform a cost-benefit analysis and quantify business savings  

---

## Business Significance

Fraud detection is not just a technical challenge but a business-critical function. An effective fraud detection system helps banks:

- Reduce financial losses due to fraudulent transactions  
- Minimize manual review efforts and operational costs  
- Improve customer experience by avoiding unnecessary transaction declines  
- Strengthen trust and security in digital payment systems  

---

## Tech Stack

- **Data Manipulation & Analysis:** `pandas`, `numpy`
- **Data Visualization:** `matplotlib`, `seaborn`
- **Machine Learning & Modeling:** `scikit-learn`, `xgboost`, `statsmodels`
- **Imbalanced Data Handling:** `imblearn` (SMOTE, ImbPipeline)

---

## Methodology

### 1. Data Understanding & Preprocessing
- **Dataset:** Included `fraudTrain.csv` (1.3M+ records) and `fraudTest.csv` (555K+ records).
- **Feature Engineering:** Derived new features such as `hour` and `day` from transaction timestamps, and `age` from the Date of Birth (`dob`).
- **Data Cleaning:** Removed high cardinality or non-predictive identifiers such as `first`, `last`, `cc_num`, `trans_num`, `street`, `merchant`, `zip`, and `unix_time`.
- **Handling Data Types:** Type-casted object columns into categories for efficient processing.

### 2. Exploratory Data Analysis (EDA)
- Analyzed transaction distributions and confirmed extreme class imbalance (99.42% normal vs. 0.58% fraud).
- Conducted univariate and bivariate analysis on transaction amounts, geographical locations, and demographic statistics.

### 3. Model Building & Evaluation
- Managed the imbalanced nature of the dataset utilizing **SMOTE** (Synthetic Minority Over-sampling Technique).
- Cross-validated and tuned various classifiers, including Logistic Regression, K-Nearest Neighbors, Random Forest, and XGBoost.
- Optimized heavily for **Recall** to minimize False Negatives (missed fraud).

### 4. Cost-Benefit Analysis
- Translated model evaluation metrics into tangible business value.
- Demonstrated expected cost reduction and net monthly savings resulting from the deployed fraud detection model.

---

## Author
**Harshit Kumar Vaish**


# Motor Insurance Fraud Detection | AI-Powered Risk Assessment

## Project Overview

An AI-powered fraud detection system developed during my training at SALAMA Cooperative Insurance Company.

The project focuses on transforming traditional fraud detection processes into an intelligent, data-driven solution using Artificial Intelligence (AI), Machine Learning, and predictive analytics.

The system analyzes motor insurance claims, identifies suspicious patterns, estimates fraud risk, and classifies claims into different risk levels to support fraud investigation teams.

## Problem Statement

Traditional fraud detection processes require employees to collect information from multiple systems, organize claim records, and manually investigate suspicious patterns.

This process can be time-consuming and may affect operational efficiency.

The proposed solution automates the initial risk assessment process using Machine Learning and fraud indicators, allowing investigators to prioritize suspicious claims before proceeding with further investigation.

## Project Objectives

- Leverage Artificial Intelligence to identify suspicious motor insurance claims.
- Transform manual fraud detection into a data-driven process.
- Analyze insurance claims and identify suspicious patterns.
- Develop and compare multiple Machine Learning models.
- Address class imbalance in fraud detection.
- Optimize classification thresholds.
- Develop an intelligent fraud risk scoring system.
- Support fraud investigation and operational decision-making.

## Dataset

The project uses a synthetic motor insurance claims dataset designed to simulate realistic insurance claim scenarios and fraud indicators.

| Dataset Information | Value |
|---|---:|
| Total Records | 10,000 |
| Non-Fraud Records | 8,793 |
| Fraud-Labeled Records | 1,207 |
| Non-Fraud Percentage | 87.93% |
| Fraud-Labeled Percentage | 12.07% |

The dataset is imbalanced, reflecting the challenge of detecting relatively rare suspicious claims.

No confidential customer information or actual insurance claim records are included.

## Fraud Indicators

The system analyzes multiple risk indicators, including:

- Vehicle ownership transfer history.
- Previous accidents involving vehicle owners.
- Luxury vehicle accident history.
- Frequency of vehicle accidents.
- Accident time and location.
- Claim damage amount.
- Accident history of involved parties.
- Previously rejected insurance claims.
- Insurance policy coverage gaps.
- Time between policy activation and claim reporting.

## Project Workflow

### 1. Data Preprocessing

- Data cleaning and validation.
- Missing values and duplicate analysis.
- Numerical and categorical feature preparation.
- One-Hot Encoding.
- Feature scaling using StandardScaler.
- Binary feature representation.

### 2. Exploratory Data Analysis (EDA)

- Fraud class distribution.
- Fraud indicator analysis.
- Feature distribution analysis.
- Comparison between fraud and non-fraud records.
- Identification of suspicious patterns.
- Data visualization.

### 3. Feature Engineering

Insurance claim characteristics and historical accident information were prepared as predictive features to support fraud risk assessment.

### 4. Dataset Splitting

| Dataset | Percentage |
|---|---:|
| Training | 70% |
| Validation | 15% |
| Testing | 15% |

The validation dataset was used for model comparison and classification threshold optimization.

### 5. Machine Learning Models

Multiple supervised Machine Learning models were developed and compared:

- Logistic Regression
- Random Forest
- XGBoost
- Voting Ensemble

### 6. Class Imbalance Handling

Class imbalance was addressed during model development to improve the detection of minority-class fraud cases.

### 7. Threshold Optimization

Instead of relying only on the default classification threshold of 0.5, alternative thresholds were evaluated to balance fraud detection performance and false-positive rates.

### 8. Model Evaluation

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Confusion Matrix

Special attention was given to Recall and Precision-Recall AUC due to the imbalanced nature of insurance fraud data.

## Fraud Risk Scoring System

The system converts model predictions into four fraud risk levels.

| Risk Level | Description |
|---|---|
| No Suspicion | No significant suspicious patterns identified |
| Low Risk | Limited suspicious indicators |
| Medium Risk | Multiple indicators requiring further review |
| High Risk | Strong suspicious patterns requiring priority investigation |

The risk scoring system supports investigators in prioritizing claims rather than relying solely on binary classification.

## Explainable AI (XAI)

Model interpretability was explored to improve transparency and support investigation decisions.

Decision tree path visualization was used to illustrate how individual claim characteristics contribute to risk assessment within the Random Forest model.

## Application Features

- Motor insurance claim risk assessment.
- Automated fraud risk estimation.
- Four-level risk classification.
- Fraud indicator analysis.
- Machine Learning-based predictions.
- Model performance evaluation.
- Decision support for fraud investigation teams.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Machine Learning
- Artificial Intelligence
- Predictive Analytics
- Google Colab
- Jupyter Notebook

## Business Value

The proposed solution demonstrates how Artificial Intelligence can support the insurance industry by:

- Reducing manual fraud screening efforts.
- Identifying potentially suspicious claims earlier.
- Prioritizing high-risk claims for investigation.
- Supporting faster decision-making.
- Improving operational efficiency.
- Supporting fraud prevention before claim settlement.

## Data Privacy and Confidentiality

This project uses synthetic data for development and experimentation.

No confidential company information, personal customer data, or actual insurance claim records are included in this public repository.

## Limitations

- Model development and evaluation were conducted using synthetic data.
- Performance on real insurance claims requires further validation.
- A high fraud risk score does not confirm fraudulent activity.
- The system supports human investigation and does not replace professional judgment.

## Future Improvements

- Validate model performance using authorized real-world insurance data.
- Explore advanced fraud detection algorithms.
- Expand the number of fraud indicators.
- Improve model interpretability.
- Integrate automated claim monitoring.
- Monitor model performance and data drift.

## Project Context

Developed during my training at SALAMA Cooperative Insurance Company, focusing on the application of Artificial Intelligence and Machine Learning in motor insurance fraud detection.

## Developer

**Hams Bin Mahfouz**

Data Science | Artificial Intelligence | Machine Learning

# Customer Churn Prediction & Customer Segmentation

A Machine Learning project focused on identifying customers at risk of churn and discovering behavioral customer segments using transactional data from the UCI Online Retail dataset.

## Overview

Customer churn prediction is an important task for businesses seeking to improve customer retention and understand purchasing behavior.

This project develops a data-driven workflow to identify customers who are likely to become inactive, analyze customer behavior, and discover meaningful customer segments using machine learning techniques.

The project includes data auditing, preprocessing, feature engineering, clustering, classification, and model evaluation.

## Dataset

**Source:** UCI Machine Learning Repository – Online Retail

The dataset contains transactional records from a UK-based online retail business.

Key attributes include:

- Invoice number
- Product code
- Product description
- Quantity
- Invoice date
- Unit price
- Customer ID
- Country

The dataset contains transactions recorded between December 2010 and December 2011.

## Project Workflow

### 1. Data Auditing & Preprocessing

- Identified missing values and duplicate records.
- Investigated canceled invoices and negative quantities.
- Analyzed zero and invalid unit prices.
- Distinguished between cancellations, returns, and potential data quality issues.
- Prepared valid transactional records for further analysis.

### 2. Feature Engineering

Developed customer behavioral features including:

- Recency
- Frequency
- Monetary Value
- Total Quantity
- Average Order Value
- Purchase Days
- Customer Tenure
- Recent Purchase Activity
- Spending Trends
- Unique Products Purchased

### 3. Customer Churn Definition

Customer churn was defined analytically as the absence of a valid purchase during a 90-day prediction window.

Multiple reference dates were used to construct churn labels.

Features were extracted from the 180-day observation period preceding each reference date.

### 4. Customer Segmentation

Applied K-Means clustering to standardized customer features.

The optimal number of clusters was selected using the Silhouette Score.

**Selected Configuration:**
- Algorithm: K-Means
- Number of Clusters: 4
- Silhouette Score: 0.4035

Cluster-level churn rates were analyzed to identify differences in customer behavior and churn risk.

### 5. Predictive Modeling

The following classification algorithms were evaluated:

- Logistic Regression
- Random Forest
- Gradient Boosting

Model evaluation included:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

Customer-level train-test separation was used to prevent customer overlap between training and testing datasets.

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 68.52% | 64.04% | 69.93% | 66.85% | 74.55% |
| Gradient Boosting | 68.39% | — | — | — | 74.95% |

Gradient Boosting achieved the highest ROC-AUC among the evaluated models.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Objectives

- Identify customers at risk of becoming inactive.
- Analyze purchasing behavior using transactional data.
- Discover behavioral customer segments.
- Evaluate machine learning models for churn prediction.
- Develop a reproducible data science workflow.

## Author

**Sepehr Beigzadeh**

Computer Engineering Student  
Islamic Azad University – Karaj Branch

Interested in Machine Learning, Artificial Intelligence, and Data Science.


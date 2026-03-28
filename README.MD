# Fraud Detection Model Benchmarking

This project presents a comparative study of ensemble aggregation strategies and advanced supervised models for detecting fraudulent e-commerce transactions in a highly imbalanced dataset.

---

## 1. Introduction

Fraud detection in e-commerce is a critical business problem that involves financial risk, operational cost, and customer experience. Fraudulent transactions lead to direct financial loss and reputational damage, while overly strict detection systems may incorrectly block legitimate users.

This project approaches fraud detection as a **binary classification problem**. The goal is not only to build accurate models, but also to evaluate how different modelling approaches perform in terms of **fraud detection (recall), prediction reliability (precision), and overall usability in a real-world setting**.

---

## 2. Objective

The main objective of this project is:

> To compare baseline ensemble methods and advanced supervised models in order to identify the most effective approach for detecting fraud while balancing performance and operational constraints.

The study focuses on:

* Evaluating multiple models using a consistent framework
* Understanding trade-offs between false positives and false negatives
* Identifying models suitable for different business scenarios

---

## 3. Dataset Description

The dataset contains anonymised e-commerce transaction data with the following characteristics:

* Approximately **300,000 transactions**
* Around **6,000 users**
* Final dataset size: **~299,695 observations with 15 features**
* Each user has approximately **40–60 transactions**

### Feature Categories

* **Transaction details**: amount, merchant category, channel
* **User behaviour**: average transaction amount, total transactions
* **Security features**: CVV result, AVS match, 3DS flag
* **Geographical data**: country, BIN country, shipping distance
* **Time-related features**: transaction timestamp

### Class Distribution

* Fraudulent transactions: ~2%
* Legitimate transactions: ~98%

This strong class imbalance significantly affects model evaluation and selection.

---

## 4. Data Preparation

Data preprocessing and feature engineering were performed in **R**, while modelling was carried out in **Python**.

### 4.1 Data Cleaning

* Removed identifier columns (`transaction_id`, `user_id`) to prevent data leakage
* Verified that the dataset contains:

  * No missing values
  * No duplicate records
  * No invalid transaction amounts

### 4.2 Feature Engineering

The following features were created:

* **Time-based features**:

  * Hour, day, month, and weekday
  * Weekend indicator
  * Evening indicator

* **Cyclical encoding**:

  * Sine and cosine transformations for time variables

* **Categorical encoding**:

  * Conversion of categorical variables into encoded formats

* **Channel encoding**:

  * Binary representation for web and app transactions

### 4.3 Data Splitting and Balancing

* Stratified 80/20 train-test split
* Class imbalance handled using **SMOTE-based resampling techniques**

---

## 5. Exploratory Data Analysis

The exploratory analysis revealed several important patterns:

### 5.1 Class Imbalance

Fraudulent transactions make up a very small proportion of the data (~2%), which means accuracy alone is not a reliable performance measure.

### 5.2 Transaction Amount Patterns

Fraudulent transactions tend to appear in two main regions:

* **Low-value transactions**: often associated with card testing
* **High-value transactions**: associated with account exploitation

Mid-range transactions show overlap between fraud and legitimate activity, making them harder to classify.

### 5.3 Shipping Distance

Fraudulent transactions are generally associated with:

* Larger shipping distances
* More extreme outliers

### 5.4 Merchant Categories

Higher fraud rates were observed in categories such as:

* Travel
* Electronics

### 5.5 Time Patterns

Fraudulent activity is more frequent during **late-night hours**, unlike legitimate transactions which follow typical daily patterns.

### 5.6 Security Indicators

Transactions with **AVS mismatches**, particularly on web channels, are more likely to be fraudulent.

---

## 6. Modelling Approach

The project uses two main modelling strategies.

### 6.1 Baseline Ensemble Framework

A shared two-layer ensemble was used to allow fair comparison across aggregation methods.

#### Layer 1: Base Models

* Logistic Regression
* K-Nearest Neighbours
* Random Forest
* Gaussian Naive Bayes

These models capture different types of relationships in the data.

#### Layer 2: Aggregation Strategies

The following methods were used to combine predictions:

* Entropy-Based Confidence Weighting
* Max Probability Aggregation
* Threshold-Aware Aggregation
* Weighted Average Aggregation
* Trimmed Mean Aggregation

This allows analysis of how different aggregation strategies influence performance.

---

### 6.2 Advanced Models

The following standalone models were also implemented:

* XGBoost
* Linear SVM
* LDA (Linear Discriminant Analysis)
* RIPPER (rule-based model)
* Autoencoder + MLP

These models provide a comparison with the ensemble approach.

---

## 7. Evaluation Methodology

Due to class imbalance, the following metrics were used:

* **Recall** – ability to detect fraudulent transactions
* **Precision** – accuracy of fraud predictions
* **F1-score** – balance between precision and recall
* **ROC-AUC** – overall classification performance
* **PR-AUC (Average Precision)** – performance on imbalanced data
* **Confusion matrix** – interpretation of prediction outcomes

Accuracy was not used as a primary metric.

---

## 8. Results

### 8.1 Best Balanced Model

**Trimmed Mean Aggregation**

* Achieves a good balance between recall and precision
* Suitable for practical deployment

---

### 8.2 Best Individual Model

**XGBoost**

* Strong overall performance
* High fraud detection with controlled false positives

---

### 8.3 High Recall Models

* Max Probability
* Threshold-Aware Aggregation

These models achieve very high recall but generate many false positives, making them more suitable for initial screening.

---

## 9. Business Implications

The results show that model selection depends on business priorities:

| Objective                       | Recommended Approach            |
| ------------------------------- | ------------------------------- |
| Maximise fraud detection        | Recall-focused ensemble methods |
| Balanced performance            | Trimmed Mean aggregation        |
| Risk scoring and prioritisation | XGBoost                         |

In practice, an effective fraud detection system should combine:

* A high-recall screening model
* A ranking model for prioritisation
* Human review processes

---

## 10. Project Structure

```text
FRAUD-DETECTION-MODEL-BENCHMARKING/
│
├── Advance Models/
│   ├── results/
│   ├── Autoencoder+MLP_model.ipynb
│   ├── LDA_Model.ipynb
│   ├── Linear_SVM_Model.ipynb
│   ├── RIPPER_model.ipynb
│   └── XGBoost_Model.ipynb
│
├── Baseline Models/
│   ├── results/
│   ├── Baseline_model_with_entropy_aggregation.ipynb
│   ├── Baseline_model_with_max_probability_aggregation.ipynb
│   ├── Baseline_model_with_threshold_aware_aggregation.ipynb
│   ├── Baseline_model_with_weighted_average_aggregation.ipynb
│   └── Trimmed_Mean_Aggregation_Baseline_model.ipynb
│
├── Comparative Evaluation of Advanced and Baseline Models/
│
├── Data Understanding, Exploration & Feature Engineering/
│   ├── Dataset & Feature Engineered data/
│   │   ├── transactions.csv
│   │   ├── transactions_pre_processed.csv
│   │   ├── train.csv
│   │   └── test.csv
│   │
│   ├── Figures/
│   └── Data_preprocessing.R
│
├── venv/
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 11. Technologies Used

* Python (scikit-learn, XGBoost, imbalanced-learn)
* R (tidyverse for data preprocessing and analysis)
* Jupyter Notebook
* Matplotlib and Seaborn

---

## 12. Conclusion

This project shows that no single model is optimal for fraud detection. The best approach depends on the balance between fraud detection performance and operational cost.

Key conclusions:

* Ensemble aggregation significantly influences performance
* XGBoost provides strong standalone performance
* High-recall models are useful but can generate excessive false positives
* A multi-stage approach combining different models is most effective

---


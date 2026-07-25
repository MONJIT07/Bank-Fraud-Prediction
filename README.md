# 🏦 Bank Fraud Detection Using Machine Learning

> **An end-to-end machine learning pipeline for detecting fraudulent financial transactions using the PaySim dataset.** This project leverages domain-driven feature engineering, ensemble learning, and business-oriented threshold optimization to maximize fraud detection performance while minimizing operational costs.

---

# 📌 Overview

Financial fraud has become a major challenge for digital payment platforms, where detecting fraudulent transactions accurately is critical for minimizing financial losses and maintaining customer trust. Due to the highly imbalanced nature of fraud datasets, conventional evaluation metrics such as **Accuracy** and **ROC-AUC** often fail to reflect real-world model performance.

This project presents a comprehensive fraud detection pipeline that prioritizes **business value over raw predictive accuracy**. Instead of relying on the default classification threshold, the final model is optimized using the **Precision-Recall Curve**, enabling it to detect **90% of fraudulent transactions** while substantially reducing false-positive alerts. The resulting solution balances fraud detection effectiveness with operational efficiency, making it more suitable for practical financial applications.

---

# 📊 Dataset

The project utilizes the **PaySim Synthetic Financial Dataset**, a benchmark dataset that simulates mobile money transactions based on real-world financial transaction logs from an African mobile money service.

### 📈 Dataset Statistics

| Metric | Value |
|--------|------:|
| 📄 Total Transactions | **6.36 Million** |
| 📊 Features | **11** |
| 🚨 Fraud Rate | **0.13%** |
| 🎯 Problem Type | Binary Classification |

### 📂 Features

- 💳 Transaction Type
- 💰 Transaction Amount
- 👤 Origin Account Balance (Before & After)
- 🏦 Destination Account Balance (Before & After)
- 🚨 Fraud Label

---

# 🛠️ Technology Stack

| Category | Technologies |
|----------|--------------|
| 💻 Programming Language | Python |
| 📊 Data Analysis | Pandas, NumPy |
| 🤖 Machine Learning | Scikit-learn, XGBoost |
| 📈 Data Visualization | Matplotlib, Seaborn |
| 💾 Model Serialization | Joblib |

---

# 🔍 Methodology

## 📊 1. Exploratory Data Analysis (EDA)

A comprehensive exploratory analysis was performed to understand transaction behavior and identify fraud-specific patterns within the dataset.

### 🔑 Key Findings

- Fraudulent transactions were concentrated primarily in **TRANSFER** and **CASH_OUT** transaction types.
- Destination balances associated with merchant accounts consistently contained **structural zeros**, representing valid system behavior rather than missing values.
- Transaction amounts exhibited significant right-skewness due to a small number of extremely large transactions.
- The dataset was highly imbalanced, with fraudulent transactions accounting for only **0.13%** of all observations.

### ⚙️ Data Preparation

- Applied **log1p transformation** to normalize the transaction amount distribution while preserving high-value fraud signals.
- Preserved structural zeros instead of performing inappropriate imputations to maintain data integrity.

---

## ⚙️ 2. Feature Engineering

To improve predictive performance, several domain-specific features were engineered based on transaction behavior.

### 💰 Balance Difference Features

Created new features representing changes in account balances before and after each transaction:

- `balance_diff_orig`
- `balance_diff_dest`

These features help identify inconsistencies commonly observed in fraudulent transactions.

### 🚩 High-Value Transaction Flag

Engineered a binary feature:

- `is_high_amount`

Transactions exceeding the **99th percentile** were flagged to explicitly capture unusually large financial transfers that may indicate fraudulent activity.

### 📉 Feature Selection

To improve model interpretability and reduce redundancy:

- Removed highly correlated balance-related features.
- Reduced multicollinearity among input variables.

---

## 🤖 3. Model Development

The fraud detection task was formulated as a **binary classification problem**.

Three supervised machine learning algorithms were benchmarked:

- 📈 Logistic Regression
- 🌲 Random Forest Classifier
- 🚀 XGBoost Classifier

Considering the severe class imbalance, appropriate class balancing strategies were incorporated during model training to improve minority class detection.

---

## 📏 4. Model Evaluation

Because fraudulent transactions represent only **0.13%** of the dataset, traditional metrics such as **Accuracy** and **ROC-AUC** provide an overly optimistic assessment.

The primary evaluation metric used in this project was:

- ⭐ Precision-Recall Area Under the Curve (PR-AUC)

Additional evaluation metrics included:

- 🎯 Precision
- 🔍 Recall
- ⚖️ F1-Score

### 📊 Model Comparison

| Model | Precision | Recall | PR-AUC |
|--------|----------:|--------:|--------:|
| Logistic Regression | 0.18 | 0.81 | 0.61 |
| Random Forest | 0.29 | 0.87 | 0.79 |
| **🚀 XGBoost** | **0.35** | **0.90** | **0.87** |

Among all evaluated models, **XGBoost** delivered the strongest overall performance and was selected as the final production model.

---

## 🎯 5. Business-Driven Threshold Optimization

Instead of using the default probability threshold of **0.50**, the decision boundary was optimized using the **Precision-Recall Curve** to better align with business objectives.

### 📌 Optimal Decision Threshold

**0.9084**

### 📈 Final Performance

| Metric | Value |
|--------|------:|
| 🎯 Recall | **90%** |
| 🎯 Precision | **35%** |
| ⭐ PR-AUC | **0.87** |

At this optimized threshold, the model successfully detects **9 out of every 10 fraudulent transactions** while substantially reducing false-positive alerts. This balance enables fraud investigation teams to focus on genuinely suspicious transactions without being overwhelmed by unnecessary reviews.

---

# 💼 Business Impact

Fraud detection is not solely a machine learning challenge—it is a business optimization problem where both missed fraud and false alarms carry significant costs. This project demonstrates how data-driven threshold optimization can improve operational decision-making while maintaining high fraud detection capability.

### 🚀 Business Value Delivered

- ✅ Detects **90% of fraudulent transactions**, helping reduce potential financial losses.
- ✅ Significantly reduces false-positive alerts through optimized decision threshold selection.
- ✅ Improves operational efficiency by prioritizing high-risk transactions for manual investigation.
- ✅ Demonstrates the effectiveness of **Precision-Recall optimization** for highly imbalanced classification problems.
- ✅ Provides a scalable fraud detection framework that can be adapted for real-world financial transaction monitoring systems.

---

# 🏆 Key Highlights

- 📊 Processed and analyzed **6.36 million+ financial transactions**.
- ⚖️ Addressed an extreme class imbalance of **0.13% fraudulent transactions**.
- 🛠️ Engineered domain-specific features to improve fraud detection performance.
- 🤖 Benchmarked multiple machine learning algorithms, including Logistic Regression, Random Forest, and XGBoost.
- 📈 Achieved a **PR-AUC of approximately 0.87** using XGBoost.
- 🎯 Optimized the classification threshold to achieve **90% fraud recall** while substantially reducing false-positive investigations.
- 💼 Built a business-oriented fraud detection pipeline focused on maximizing operational value rather than simply improving predictive accuracy.

---

## 👨‍💻 Author

**Monjit Tamuli**  
🎓 B.Tech, Electrical Engineering  
🏛 National Institute of Technology Silchar

If you found this project useful or insightful, consider ⭐ starring the repository.

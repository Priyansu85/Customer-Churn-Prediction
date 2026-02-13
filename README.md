# 📊 Customer Churn Prediction System

## 📌 Project Overview

This project implements an end-to-end Machine Learning pipeline to predict customer churn in the telecom industry. The system analyzes customer demographics, service usage, and billing information to identify customers likely to discontinue services and provides actionable business insights to improve retention strategies.

The final Random Forest model achieved approximately **92% accuracy**.

---

## 🎯 Objectives

- Predict whether a customer will churn or stay.
- Perform data preprocessing and feature engineering.
- Build and evaluate machine learning models.
- Identify key churn drivers using feature importance.
- Translate analytical results into business recommendations.

---

## 🛠 Tech Stack

- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib, Seaborn  
- Jupyter Notebook  

---

## 📂 Dataset

IBM Telco Customer Churn Dataset (Kaggle)

### Key Features:
- Customer demographics  
- Contract details  
- Monthly & total charges  
- Internet and support services  

### Target Variable:
- **Churn Value**  
  - 0 = Not Churned  
  - 1 = Churned  

---

## 🔄 Project Workflow

1. Data Loading & Exploration  
2. Data Cleaning and Preprocessing  
3. Categorical Encoding (One-Hot Encoding)  
4. Train/Test Split with Stratification  
5. Feature Scaling  
6. Model Training (Logistic Regression & Random Forest)  
7. Model Evaluation  
8. Feature Importance Analysis  
9. Business Insights & Recommendations  

---

## 🤖 Models Used

| Model | Accuracy |
|------|----------|
| Logistic Regression | ~88.8% |
| Random Forest | ~92.0% |

Random Forest delivered the best performance and was selected as the final model.

---

## 📈 Key Churn Drivers

- Churn Score  
- Tenure Months  
- Monthly Charges  
- Customer Lifetime Value (CLTV)  
- Geographic Location  
- Fiber Optic Internet Service  
- Electronic Check Payment Method  
- Contract Type  

---

## 💡 Business Insights

- Customers with low tenure are more likely to churn.  
- Higher monthly charges significantly increase churn probability.  
- Fiber optic users exhibit higher churn rates.  
- Long-term contracts reduce churn.  
- Geographic location impacts customer retention.

---

## ✅ Business Recommendations

- Provide loyalty discounts for high monthly charge customers.  
- Improve onboarding for new customers.  
- Promote long-term contracts with incentives.  
- Bundle tech support and security services.  
- Apply location-based retention strategies.

---
📊 Telecom Customer Churn Prediction
🔮 A Machine Learning Project to Predict Customer Loss in Telecom Industry
📌 Project Overview

Customer churn is one of the biggest challenges in the telecom industry.
This project uses Machine Learning to predict whether a customer is likely to leave (Churn) or stay with the company based on their demographic information, billing details, and service usage.

The model helps businesses take preventive actions to retain customers and reduce loss.

🎯 Project Aim

To build an accurate predictive model that identifies customers who are most likely to churn using the Telco Customer Churn Dataset.

📁 Dataset Information

The project uses the Telco Customer Churn Dataset from Kaggle.

📌 Dataset link:
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains:

7043 customers

21 features

Customer demographics

Services subscribed

Billing & payment info

Churn label (Yes/No)

🧠 What Is Churn?

Churn = Customer leaving the service

Non-Churn = Customer staying with the service

Example:
If a customer stops using Jio/Airtel → this is churn.

🛠️ Technologies Used

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-Learn

XGBoost

Joblib for model saving

Jupyter Notebook

🚀 Project Workflow
1️⃣ Import Libraries

Essential Python libraries for data handling, plotting, and ML.

2️⃣ Load the Dataset

Read CSV using pandas and explore:

shape

missing values

unique values

data types

3️⃣ Exploratory Data Analysis (EDA)

Performed:

Churn distribution chart

Gender count plot

Contract type distribution

Charges vs Churn relationship

Correlation heatmap for numerical features

4️⃣ Data Cleaning

Converted TotalCharges to numeric

Filled missing values

Dropped irrelevant columns (customerID)

Removed duplicates

5️⃣ Feature Engineering

One-Hot Encoding for categorical features

Standard Scaling for numerical features

Train-Test Split (80–20)

6️⃣ Model Training

Trained multiple models:

Model	Result
Logistic Regression	Good baseline
Random Forest	Better accuracy
XGBoost	⭐ Best performing

Final model used: XGBoost Classifier

7️⃣ Model Evaluation

Metrics used:

Accuracy

Precision

Recall

F1 Score

Confusion Matrix

XGBoost delivered the best balanced performance.

8️⃣ Saving the Model for Deployment

Saved using joblib:

churn_model.pkl     → trained ML model  
scaler.pkl          → StandardScaler  
encoder.pkl         → OneHotEncoder  


These files allow prediction in any new notebook or system.

9️⃣ Prediction on New Customers

Used:

Loaded model

Encoded + scaled new customer data

Model predicts:

1 → Churn

0 → Non-Churn

🗂️ Project Structure
Telecom-Churn-Prediction/
│
├── telecom_churn.ipynb
├── Telco-Customer-Churn.csv
├── churn_model.pkl
├── scaler.pkl
├── encoder.pkl
├── README.md
└── requirements.txt (optional)

📈 Key Insights

Month-to-month contract customers churn more

Fiber optic users have higher churn

Customers paying higher monthly charges are more likely to churn

Lack of security/backup services increases churn rate

🚧 Future Enhancements

Hyperparameter tuning

Build a web app using Streamlit/Flask

Deploy as API

Add Power BI dashboard

Create automated retraining pipeline

🏁 Conclusion

This project demonstrates a complete end-to-end Machine Learning workflow:

From raw data → meaningful insights

From preprocessing → model building

From evaluation → deployment-ready prediction system

The final XGBoost model can reliably predict customer churn and help telecom companies reduce losses.

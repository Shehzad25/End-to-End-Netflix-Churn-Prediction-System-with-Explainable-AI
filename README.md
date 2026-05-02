# 🚀 End-to-End Netflix Churn Prediction System with Explainable AI (XGBoost + SHAP + Ensemble Learning)

## 📌 Overview

This project builds a complete machine learning pipeline to predict customer churn for a Netflix-like subscription platform. It goes beyond basic modeling by incorporating ensemble learning, explainable AI (SHAP), and risk scoring to deliver actionable business insights.

---

## 🎯 Problem Statement

Customer churn is a major challenge for subscription-based businesses. Retaining customers is significantly cheaper than acquiring new ones.
This project aims to:

* Predict which customers are likely to churn
* Understand **why** they churn
* Provide a **risk score** for proactive decision-making

---

## 🧠 Key Features

* 🔹 End-to-end ML pipeline (data → preprocessing → modeling → evaluation)
* 🔹 Advanced models: **XGBoost + Stacking Ensemble**
* 🔹 Hyperparameter tuning for optimal performance
* 🔹 **SHAP Explainability** for model transparency
* 🔹 Customer **Risk Scoring System**
* 🔹 Interactive **Streamlit Web App**
* 🔹 Model and preprocessing artifacts saved for reuse

---

## 🛠️ Tech Stack

* Python
* Pandas, NumPy
* Scikit-learn
* XGBoost
* SHAP (Explainable AI)
* Plotly
* Streamlit

---

## 📊 Project Workflow

1. Data Collection & Exploration
2. Data Preprocessing (Encoding, Scaling, Feature Engineering)
3. Model Training (XGBoost, Ensemble Models)
4. Hyperparameter Tuning
5. Model Evaluation (Accuracy, ROC-AUC)
6. Explainability using SHAP
7. Risk Score Generation
8. Deployment using Streamlit

---

## 📈 Results

* Achieved strong predictive performance using ensemble techniques
* Improved model interpretability using SHAP values
* Generated actionable churn risk scores for business use

*(Add your actual metrics here if available — ROC-AUC, Accuracy, etc.)*

---

## 💡 Business Insights

* Customers with low engagement and shorter tenure show higher churn probability
* Pricing sensitivity and usage patterns strongly influence churn
* High-risk users can be targeted with:

  * Personalized recommendations
  * Discount offers
  * Retention campaigns

---

## 🖥️ Demo (Streamlit App)

👉 *(Add screenshot here)*

---

## ⚙️ Installation & Setup

```bash
git clone https://github.com/your-username/netflix-churn-prediction.git
cd netflix-churn-prediction
pip install -r requirements.txt
streamlit run app.py
```

---

## 📁 Project Structure

```
netflix-churn-prediction/
│
├── data/
├── notebooks/
├── src/
├── model/
├── app.py
├── requirements.txt
└── README.md
```

---

## 🔮 Future Improvements

* Deploy using Docker & AWS
* Add real-time prediction API using FastAPI
* Improve model performance using deep learning
* Integrate user behavior tracking

---

## 👤 Author

**Shehzad Khan**

* GitHub: https://github.com/Shehzad25

---

## ⭐ If you found this useful, give it a star!

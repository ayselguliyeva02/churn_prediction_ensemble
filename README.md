# 📊 **Churn Prediction with Ensemble Models**

---

## 🚀 **Overview**

This project predicts **telecom customer churn** using multiple machine learning algorithms:  
**Logistic Regression**, **KNN**, **Random Forest**, **XGBoost**, and **CatBoost**.

The workflow includes:
- Preprocessing  
- Hyperparameter tuning with **Optuna**  
- Feature analysis with **SHAP**  
- Ensemble methods: **Voting & Stacking**

---

## ⚙️ **Workflow**

📥 **Load and preprocess data**  
Drop ID, encode target, handle missing values

🔧 **Model-specific preprocessing**  
- WOE for Logistic Regression  
- Scaling & outlier handling for KNN  
- Encoding for tree models

📈 **Train baseline models**  
Evaluate with **Gini coefficient**

🎯 **Hyperparameter optimization**  
Using **Optuna**

🔍 **Feature importance & SHAP analysis**  
Drop unimportant features and retrain

🤝 **Build ensemble models**  
- Voting Classifier (hard & soft)  
- Stacking Classifier (`passthrough=True`)

---

## ✅ **Results**

📊 **Logistic Regression** improved after feature selection  
🌲 **Tree-based models** (RF, XGBoost, CatBoost) achieved stronger Gini scores  
🏆 **Ensemble methods** delivered additional performance gains

---

## 📦 **Requirements**

- Python **3.9+**
- `pandas`, `numpy`, `scikit-learn`  
- `catboost`, `xgboost`, `optuna`, `shap`  
- `matplotlib`, `seaborn`

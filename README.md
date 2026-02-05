# 🎮 Player Churn Prediction & Retention Analysis

This project focuses on predicting player/customer churn using Machine Learning techniques. The goal is to identify users likely to stop using the service/game and understand the key factors driving their decisions.

## 🚀 Project Overview
* **Objective:** Predict churn probability to support retention strategies.
* **Model:** Random Forest Classifier (Class Balanced).
* **Tech Stack:** Python, Pandas, Scikit-Learn, Joblib, Matplotlib.
* **Current Status:** The baseline model achieves ~86% Accuracy. Currently optimizing for **Recall** and **F1-Score** due to high class imbalance in the dataset.

## 📊 Key Insights
* **Contract Type:** Users with longer contracts (1-2 years) have significantly lower churn rates.
* **Pricing:** Higher monthly charges correlate with higher churn probability.
* **Tenure:** New users are most vulnerable to churn in the first few months.

## 📂 File Structure
* `churn_analysis.ipynb`: The main notebook containing EDA, Preprocessing, and Modeling steps.
* `customer_churn_data.csv`: Dataset used for training.
* `model.pkl` & `scaler.pkl`: Serialized model files ready for deployment.

---
*Made with ☕, 💛 and Python by Şeyma Sarımehmet.*
# 🚀🏦 Customer Churn Prediction & Retention Analysis



This project focuses on predicting customer churn using **Machine Learning** and **Deep Learning** techniques. The goal is to identify at-risk customers and provide actionable insights for retention strategies.



---



### 📂 Project Notebook

🚀 **For the full analysis, detailed code, and visualizations, please view the notebook:** 👉 **[Bank_Churn_rate_prediction.ipynb](Bank_Churn_rate_prediction.ipynb)**



---



### 📌 Project Highlights

* **Problem:** Predicting if a customer will leave (churn) based on credit score, activity, and financial data.

* **Approach:** Handled class imbalance with **SMOTE**, engineered features like `BalanceSalaryRatio`, and benchmarked multiple algorithms.

* **Best Model:** **XGBoost** achieved the highest F1-Score (0.616) and ROC-AUC (0.858), optimizing for recall to catch potential churners.



### 🤖 Models Evaluated

To find the most robust solution, I implemented and compared the following models:

* **XGBoost Classifier:** Optimized for the highest F1-Score.

* **Random Forest:** Used for feature importance analysis.

* **Support Vector Machine (SVM):** Tested with RBF kernel for non-linear boundaries.

* **Artificial Neural Network (ANN):** Built with TensorFlow/Keras for deep learning.

* **K-Nearest Neighbors (KNN) & Logistic Regression:** Used as performance baselines.



### 🛠 Tech Stack

* **Language:** Python

* **Libraries:** Pandas, NumPy, Scikit-Learn

* **Frameworks:** XGBoost, TensorFlow/Keras

* **Visualizations:** Matplotlib, Seaborn



### 📊 Dataset Source

The data used in this project is sourced from Kaggle:

* **Dataset:** [Bank Customer Churn Dataset](https://www.kaggle.com/datasets/chetanmittal033/bank-dataset-for-customer-churn-prediction)



---

*Developed as a case study for data-driven decision making in subscription-based industries.*

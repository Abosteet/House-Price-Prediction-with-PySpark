# House Price Prediction with PySpark ⚡

> A PySpark MLlib project that predicts house prices using distributed machine learning pipelines, comparing Linear Regression, Decision Tree, and Random Forest regressors with automated best model selection based on R2 score.

---

## 📌 Overview

This project demonstrates the use of Apache Spark's MLlib library to build scalable machine learning pipelines for house price prediction. Rather than using traditional scikit-learn, the project leverages PySpark's distributed computing capabilities to handle large-scale data processing and model training.

Three regression models are built and evaluated using R2, MSE, RMSE, and MAE metrics, with each model saved after training. The best model is automatically selected based on the highest R2 score.

---

## 🔍 Key Results

| Model | Metrics Evaluated | Notes |
|-------|------------------|-------|
| Linear Regression | R2, MSE, RMSE, MAE | Saved as `lr_pl_model` |
| Decision Tree Regressor | R2, MSE, RMSE, MAE | Saved as `dt_pl_model` |
| Random Forest Regressor | R2, MSE, RMSE, MAE | Saved as `rf_pl_model` |

> Best model is automatically selected based on highest R2 score.

---

## ⚙️ Project Pipeline

### 1. Data Loading
- Loaded house price dataset from Parquet format using SparkSession
- Identified target column (`price`) and split features into string and numeric columns

### 2. Data Splitting
- Split data into 80% training and 20% test sets using `randomSplit` with seed 42

### 3. Feature Engineering
- Applied **StringIndexer** to encode all string columns to numeric indices
- Applied **OneHotEncoder** to convert indexed string columns to binary vectors
- Applied **VectorAssembler** to combine all numeric and encoded features into a single feature vector
- Applied **StandardScaler** (for Random Forest pipeline only)

### 4. Model Training with PySpark Pipelines
- Built separate **Pipeline** for each model combining all feature engineering and model stages
- Trained Linear Regression, Decision Tree Regressor, and Random Forest Regressor
- Saved each trained pipeline model to disk

### 5. Model Evaluation
- Evaluated each model using **RegressionEvaluator** with R2, MSE, RMSE, and MAE metrics
- Automatically selected best model based on highest R2 score using a comparison dictionary

---

## 🛠️ Tools and Libraries

| Tool | Usage |
|------|-------|
| **PySpark (MLlib)** | Distributed ML pipelines and model training |
| **PySpark SQL** | Data loading and transformation |
| **StringIndexer / OneHotEncoder** | Categorical feature encoding |
| **VectorAssembler** | Feature vector construction |
| **StandardScaler** | Feature scaling |
| **RegressionEvaluator** | Model evaluation with R2, MSE, RMSE, MAE |
| **findspark** | Spark environment initialization |

---

## 📂 Dataset

This project uses the **House Price** dataset available on Kaggle.

🔗 [View Dataset on Kaggle](https://www.kaggle.com/datasets/shree1992/housedata)

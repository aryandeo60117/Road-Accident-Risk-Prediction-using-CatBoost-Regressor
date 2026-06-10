# 🚗 Road Accident Risk Prediction using CatBoost Regressor

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![CatBoost](https://img.shields.io/badge/CatBoost-Regressor-orange?style=for-the-badge)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-yellow?style=for-the-badge&logo=scikitlearn)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

## 📌 Overview

Road accidents are one of the leading causes of injuries and fatalities worldwide. Predicting accident risk based on road, weather, and environmental conditions can help improve road safety and support better traffic management.

This project develops a **Machine Learning Regression Model** using **CatBoost Regressor** to predict the **Accident Risk Score (0.0–1.0)** based on various road and environmental factors.

The model leverages CatBoost's ability to handle categorical features efficiently while achieving excellent predictive performance.

---

## 🎯 Problem Statement

The objective of this project is to predict the **probability of road accident risk** as a continuous value between **0 and 1** using road infrastructure, weather, lighting, and traffic-related features.

---

## 📊 Dataset

The dataset contains various road and environmental attributes.

### Features

- 🛣️ Road Type
- 🚧 Number of Lanes
- ↩️ Road Curvature
- 🚦 Speed Limit
- 💡 Lighting Conditions
- 🌦️ Weather Conditions
- 🚸 Road Signs Present
- 🛤️ Public Road
- 🕒 Time of Day
- 🎉 Holiday
- 🏫 School Season
- 📈 Number of Reported Accidents

### Target

**Accident Risk**

- Continuous value ranging from **0.0 to 1.0**

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- CatBoost
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 🤖 Machine Learning Workflow

- Data Loading
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Selection
- Train-Test Split
- CatBoost Regressor Training
- Model Evaluation
- Performance Analysis

---

## 📈 Model Performance

| Metric | Value |
|---------|--------|
| **MAE** | **0.0438** |
| **MSE** | **0.00317** |
| **RMSE** | **0.0563** |
| **R² Score** | **0.8855** |

### Interpretation

- ✅ Low prediction error
- ✅ Strong generalization
- ✅ Explains **88.6%** of the variation in accident risk

---

## 📂 Project Structure

```
Road-Accident-Risk-Prediction/
│
├── data/
│   └── accident_dataset.csv
│
├── notebooks/
│   └── Road_Accident_Risk_Prediction.ipynb
│
├── models/
│   └── catboost_model.pkl
│
├── images/
│
├── requirements.txt
├── README.md
└── LICENSE
```

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Road-Accident-Risk-Prediction.git
```

Move into the project folder

```bash
cd Road-Accident-Risk-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Road_Accident_Risk_Prediction.ipynb
```

Run all cells to train and evaluate the model.

---

## 📊 Evaluation Metrics

The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📌 Why CatBoost?

- Handles categorical variables without extensive preprocessing
- High accuracy on structured datasets
- Robust against overfitting
- Fast training
- Excellent performance with mixed numerical and categorical features

---

## 📈 Future Improvements

- Hyperparameter tuning
- Compare with XGBoost and LightGBM
- Deploy using Streamlit
- Real-time accident risk prediction
- Feature importance visualization using SHAP

---

## 💡 Skills Demonstrated

- Data Preprocessing
- Feature Engineering
- Exploratory Data Analysis
- Regression Modeling
- CatBoost Regressor
- Model Evaluation
- Machine Learning Pipeline

---

## ⭐ Results

The CatBoost Regressor successfully predicts road accident risk with an **R² Score of 0.8855**, indicating excellent predictive capability while maintaining low prediction error.

This project demonstrates the practical application of machine learning in **road safety analysis and accident risk assessment**.

---

## 👨‍💻 Author

**Aryan Deo**

If you found this project helpful, consider giving it a ⭐ on GitHub!


# 🏡 Predictive Insight Engine
### House Price Prediction Using Machine Learning Regression

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Regression-orange)
![Scikit Learn](https://img.shields.io/badge/Scikit--learn-ML-yellow?logo=scikitlearn)
![Status](https://img.shields.io/badge/Project-Completed-success)

[![GitHub Profile](https://img.shields.io/badge/GitHub-My%20Profile-181717?logo=github)](https://github.com/arsalanmohd13482-blip)

---

## 📌 Project Overview

How accurately can we predict house prices using machine learning?

The Predictive Insight Engine is a regression-based machine learning
project designed to estimate residential property prices using
property characteristics and location-related features.

The project explores different regression algorithms, evaluates
their predictive performance and investigates the relationship
between model complexity, bias, variance and overfitting.

**Business Domain:** Real Estate Analytics

**Problem Type:** Supervised Learning — Regression

**Target Variable:** House Price (INR Lakhs)

---

## 🎯 Project Objectives

- Understand supervised learning and regression algorithms.
- Explore relationships between property features and prices.
- Implement Simple and Multiple Linear Regression.
- Develop Polynomial Regression models.
- Evaluate models using regression performance metrics.
- Implement Gradient Descent from scratch.
- Compare different optimisation techniques.
- Analyse bias-variance trade-off.
- Identify the best-performing regression model.

---

## 📂 Project Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis
3. Correlation Analysis
4. Train-Test Split
5. Outlier Detection and Handling
6. Simple Linear Regression
7. Regression Assumption Analysis
8. Model Evaluation Metrics
9. Multiple Linear Regression
10. Polynomial Regression
11. Batch Gradient Descent
12. Stochastic Gradient Descent
13. Mini-Batch Gradient Descent
14. Bias-Variance Analysis
15. Final Model Comparison

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Environment | Jupyter Notebook |

### Algorithms Implemented

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression (Degrees 2, 3 and 4)

### Optimization Techniques

- Batch Gradient Descent
- Stochastic Gradient Descent (SGD)
- Mini-Batch Gradient Descent

### Evaluation Metrics

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Adjusted R² Score

---

## 📊 Dataset Information

The dataset contains **4,200 residential property records**.

| Description | Value |
|---|---:|
| Total Records | 4,200 |
| Training Records | 3,360 |
| Testing Records | 840 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Input Features | 10 |
| Target Variable | House Price |

### Features

- House Area
- Number of Bedrooms
- Number of Bathrooms
- Location Score
- Age of Property
- Distance from City Centre
- Lot Size
- Garage Availability
- Swimming Pool Availability
- Years Since Renovation

---

## 📈 Model Performance Comparison

The following results are taken from the notebook's
held-out testing dataset.

| Regression Model | Test R² | Test RMSE (Lakh) |
|---|---:|---:|
| Simple Linear Regression | 0.5627 | 81.83 |
| Multiple Linear Regression | 0.9177 | 35.51 |
| Polynomial Regression (Degree 2) | 0.9662 | 22.74 |
| Polynomial Regression (Degree 3) | 0.9650 | 23.16 |
| Polynomial Regression (Degree 4) | 0.9308 | 32.54 |

### 🏆 Best Performing Model

**Polynomial Regression — Degree 2 (All Features)**

| Metric | Test Result |
|---|---:|
| R² Score | 0.9662 |
| Adjusted R² | 0.9634 |
| RMSE | 22.74 Lakh |
| MAE | 16.59 Lakh |

The degree-2 polynomial model provides the best balance
between predictive accuracy and model complexity among
the evaluated models.

---

## ⚙️ Gradient Descent Comparison

Gradient Descent is implemented from scratch using three
different optimisation strategies.

| Method | Epochs to Converge | Test R² |
|---|---:|---:|
| Batch Gradient Descent | 73 | 0.9177 |
| Stochastic Gradient Descent | 8 | 0.9179 |
| Mini-Batch Gradient Descent | 8 | 0.9176 |

**Key Observation:**

All three methods approach the exact Multiple Linear
Regression solution.

On this relatively small dataset, Batch Gradient Descent
has the shortest measured execution time. SGD and
Mini-Batch GD converge in fewer epochs.

---

## 🔍 Bias-Variance Analysis

The project investigates how model complexity affects
prediction error.

| Model | Bias² | Variance |
|---|---:|---:|
| Simple Linear | 6695.00 | 1.26 |
| Multiple Linear | 1260.98 | 1.02 |
| Polynomial Degree 2 | 517.06 | 2.86 |
| Polynomial Degree 3 | 538.21 | 18.05 |
| Polynomial Degree 4 | 1002.59 | 525.26 |

### Key Findings

- Simple Linear Regression shows high bias.
- Multiple Linear Regression improves predictive performance.
- Polynomial Degree 2 achieves the lowest combined
  bias-squared and variance.
- Polynomial Degree 4 shows substantially higher variance
  and evidence of overfitting.

---

## 📷 Results and Visualizations


### 1. Correlation Analysis
![Correlation Analysis](https://github.com/arsalanmohd13482-blip/House-Price-Prediction-/blob/f4340862ac802d2f67530f7c8d8bf6f35a2e74ca/Correlation_heatmap.png)

### 2. Simple Linear Regression
![Simple Linear Regression](https://github.com/arsalanmohd13482-blip/House-Price-Prediction-/blob/f4340862ac802d2f67530f7c8d8bf6f35a2e74ca/Simple_regression_line.png)

### 3. Multiple vs Polynomial Regression
![Regression Comparison](https://github.com/arsalanmohd13482-blip/House-Price-Prediction-/blob/f4340862ac802d2f67530f7c8d8bf6f35a2e74ca/Linear_vs_polynomial_area_only.png)

### 4. Gradient Descent Convergence
[Gradient Descent]((https://github.com/arsalanmohd13482-blip/House-Price-Prediction-/blob/f4340862ac802d2f67530f7c8d8bf6f35a2e74ca/Gradient_descent.png))

### 5. Bias-Variance Trade-Off
[Bias Variance](https://github.com/arsalanmohd13482-blip/House-Price-Prediction-/blob/f4340862ac802d2f67530f7c8d8bf6f35a2e74ca/Bias_variance.png)

### 6. Final Model Comparison
[Final Model Comparison]((https://github.com/arsalanmohd13482-blip/House-Price-Prediction-/blob/f4340862ac802d2f67530f7c8d8bf6f35a2e74ca/Final_comparison.png))

> Replace these paths with your actual saved notebook plots.

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/arsalanmohd13482-blip/Predictive-Insight-Engine.git
cd Predictive-Insight-Engine
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn scipy openpyxl
```

### Required Dataset

Place the dataset in the same directory as the notebook:

`RealEstate_HousePrice_Dataset_4200.xlsx`

---

## ▶️ Usage

1. Open `Predictive_Insight_Engine.ipynb` in Jupyter Notebook.
2. Make sure the dataset is available in the project directory.
3. Install all required dependencies.
4. Select **Kernel → Restart and Run All**.
5. Explore the generated visualizations, evaluation metrics
   and model comparisons.

The notebook also saves charts in a `plots/` directory
and exports the final model comparison as
`model_evaluation_results.csv`.

---

## 📁 Repository Structure

```text
Predictive-Insight-Engine/
│
├── Predictive_Insight_Engine.ipynb
├── RealEstate_HousePrice_Dataset_4200.xlsx
├── model_evaluation_results.csv
├── README.md
│
├── plots/
│   ├── correlation_analysis.png
│   ├── simple_linear_regression.png
│   ├── regression_comparison.png
│   ├── gradient_descent.png
│   ├── bias_variance.png
│   └── final_model_comparison.png
│
└── documentation/
    └── Predictive_Insight_Engine_Project_Expansion.pdf
```

---

## 💡 Learning Outcomes

This project provided practical experience with:

- Exploratory Data Analysis.
- Regression modelling.
- Feature relationships and multicollinearity.
- Outlier detection and analysis.
- Regression evaluation metrics.
- Gradient Descent implementation from scratch.
- Model convergence analysis.
- Bias-variance trade-off.
- Overfitting and underfitting.
- Model selection and performance interpretation.

---

## 👨‍💻 GitHub Profile

Explore more data analytics and machine learning projects:

[GitHub Profile](https://github.com/arsalanmohd13482-blip)

---

**Project Focus:** Data Science | Regression |
Predictive Analytics | Machine Learning | Real Estate

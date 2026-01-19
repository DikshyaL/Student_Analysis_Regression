# Student Score Prediction & Explainable ML (Regression)

## Overview

This project predicts students' **total academic scores** using study habits and engagement features.  
It combines **regression modeling** and **explainable AI techniques** to understand which factors influence performance the most.

---

## Dataset

- **Source:** [Kaggle – Student Performance Dataset](https://www.kaggle.com/kayhanh/student-performance-1-million)  
- **Columns:**
  - `weekly_self_study_hours` – Weekly self-study hours  
  - `attendance_percentage` – Attendance (%)  
  - `class_participation` – Class participation score  
  - `total_score` – Target variable  
  - `grade` – Not used in this project

---

## Project Workflow

### 1. Exploratory Data Analysis (EDA)
- Inspected dataset for nulls, duplicates, and distributions
- Explored correlations between study habits and total score

### 2. Regression Modeling
- **Linear Regression** – baseline
- **Random Forest Regressor** – advanced, non-linear model

### 3. Model Evaluation
- Metrics used:
  - **MAE** – Mean Absolute Error
  - **RMSE** – Root Mean Squared Error
  - **R² Score** – Variance explained by the model

### 4. Explainability
- **Feature Importance** – shows which features influenced the prediction most
- **SHAP values** – visual explanation of each feature’s impact per student

---

## Key Insights
- **Weekly self-study hours** are the most critical factor in determining total score
- **Attendance percentage** has medium impact
- **Class participation** has the least effect
- This aligns with real-world student performance patterns

---

## Tools & Technologies
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- scikit-learn  
- SHAP for explainable AI  
- Google Colab

---

## How to Run
1. Clone the repo
2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn shap

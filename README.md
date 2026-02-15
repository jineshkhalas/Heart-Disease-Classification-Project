#  Heart Disease Classification System 🫀💻

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Machine_Learning-Scikit--Learn-orange?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Data_Handling-Pandas-150458?logo=pandas)

## Overview
This project is a **Machine Learning Classification** task aimed at predicting the presence of heart disease in patients based on 13 clinical features. Using a supervised learning approach, the model classifies patients into "Healthy" or "At Risk" categories with high precision.

---

## Exploratory Data Analysis (EDA)
Before building the model, I performed deep analysis to understand the clinical drivers of heart disease:
* **Correlation Heatmap:** Visualized relationships between features to identify key predictors like chest pain (`cp`) and maximum heart rate (`thalach`).
* **Categorical Analysis:** Analyzed heart disease frequency based on **Sex** and **Age**.
* **Clinical Trends:** Discovered that patients with higher heart rates during exercise often showed a higher likelihood of disease presence.

---

## Technical Workflow

### 1. Data Preprocessing
* **Integrity Check:** Confirmed zero missing values in the dataset.
* **Feature Scaling:** Applied `StandardScaler` to normalize features like `chol` (cholesterol) and `trestbps` (blood pressure), ensuring that features with large numerical ranges don't dominate the model.
* **Train-Test Split:** Utilized an **80/20 split** to ensure the model generalizes well to unseen data.

### 2. Model Architecture
* **Algorithm:** Logistic Regression (Binary Classification).
* **Optimization:** Used the `liblinear` solver, which is highly efficient for smaller medical datasets.

### 3. Performance Metrics
The model was evaluated using industry-standard metrics:
* **Accuracy Score:** Measures the overall correctness of the model.
* **Confusion Matrix:** Tracks True Positives vs. False Positives.
* **Classification Report:** Detailed analysis of **Precision, Recall, and F1-Score**.

---

## Project Structure
```text
├── Heart_Disease_Classification_AI_Project.ipynb  
├── heart-disease-data.csv 
└── README.md
```
---

## Key Results
* **Top Predictors:** Chest pain type (`cp`), Max Heart Rate (`thalach)`, and ST depression (`oldpeak`) were found to be the most significant indicators.
* **Model Utility:** This project demonstrates how AI can assist medical professionals in early screening and diagnosis.

---

**Developed By:** Jinesh Khalas
# 📊 HR Employee Attrition Prediction

This project uses Machine Learning algorithms to analyze employee data and predict whether an employee is likely to leave the company (Attrition). It aims to help HR departments understand key factors influencing employee turnover and take proactive measures.

---

## 🚀 Key Features & Project Workflow

1. **Data Preprocessing & Encoding:**
   - Loaded IBM HR Analytics Attrition dataset using `pandas`.
   - Handled categorical variables using One-Hot Encoding (`pd.get_dummies`).

2. **Exploratory Data Analysis (EDA):**
   - Visualized top factors driving employee attrition (e.g., Monthly Income, OverTime, Work-Life Balance).

3. **Machine Learning Models:**
   - **Decision Tree Classifier:** Baseline model achieving **77.55%** accuracy.
   - **Random Forest Classifier:** Improved performance reaching **87.76%** accuracy.

4. **Model Evaluation:**
   - Visualized model performance using Confusion Matrix & Classification Reports.

---

## 🛠️ Tech Stack & Libraries Used

* **Language:** Python
* **Environment:** Jupyter Notebook / VS Code
* **Data Handling:** `pandas`, `numpy`
* **Machine Learning:** `scikit-learn`
* **Data Visualization:** `matplotlib`, `seaborn`

---

## 📈 Key Insights

* **Top Drivers for Attrition:**
  1. **Monthly Income** (Lower pay correlates higher attrition)
  2. **OverTime** (Employees working extra hours are more likely to leave)
  3. **Hourly Rate & Distance From Home**

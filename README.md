# Student Performance Prediction

This project aims to predict whether a student has **failed a class before** from features such as parental education, support systems, and lifestyle choices. It uses the [UCI Student Performance Dataset](https://archive.ics.uci.edu/ml/datasets/Student+Performance), and employs machine learning with preprocessing techniques like SMOTE to handle class imbalance.

---

## Dataset

- Source: UCI Machine Learning Repository  
- Model: `student-por.csv` (649 students)
- `student-mat.csv` is used only to compare final grades between subjects

---

## Project Goals

1. **Binary Classification** of students as either:  
   - `0` → did **not** fail  
   - `1` → **failed** (based on the original `failures` column)
2. **Model Training** with:
   - Random Forest (and optionally XGBoost)
   - SMOTE for class imbalance
   - GridSearchCV for hyperparameter tuning
3. **EDA** to understand how features like `studytime`, `absences`, and `goout` relate to grades

---

## Features Used

| Feature     | Description                        |
|-------------|------------------------------------|
| `age   `    | Student age                        | 
| `famsup`    | Family educational support         |
| `schoolsup` | Extra educational support at school|
| `studytime` | Weekly study time                  |
| `activities`| Participation in extracurriculars  |
| `absences`  | Number of school absences          |
| `internet`  | Internet access at home            |
| `Fedu`      | Father's education level           |
| `Medu`      | Mother's education level           |
| `goout`     | Going out with friends             |

We exlude the student grades as students who score high are guaranteed to pass.


A new binary target column `failed` was created from the `failures` column.

---

## Preprocessing

- **Missing Values**: None present  
- **Categorical Encoding**: Used `LabelEncoder` and `get_dummies` as needed  
- **Feature Scaling**: Not required for tree-based models  
- **Class Imbalance**: Addressed using **SMOTE**

---

## Exploratory Data Analysis (EDA)

Plots used:
- Average grade (`G3`) vs. `studytime`
- Countplot of `studytime` by `failed`
- Boxplot of final grades in Maths vs. Portuguese

Findings:
- Higher `studytime` tends to correlate with better grades
- With SMOTE, recall for past failures rises from 0.15 to 0.30, while precision falls from 0.50 to 0.33

---



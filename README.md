# Breast Cancer Survival Prediction

## Overview
Breast cancer is one of the most prevalent cancers affecting women worldwide, and early detection alongside an understanding of clinical and demographic factors is critical for improving patient outcomes. With advances in artificial intelligence (AI) and machine learning (ML), predictive models are increasingly being used to support medical diagnostics and treatment planning.

This project explores the application of machine learning techniques to predict breast cancer survival outcomes using clinical and demographic data. The analysis is based on the Breast Cancer dataset from the 2017 update of the SEER Program of the National Cancer Institute (NCI). The study demonstrates how predictive modelling can contribute to clinical decision support, personalised treatment pathways, early intervention strategies, and patient risk stratification.

---

## Research Questions
This project focuses on the following key questions:

1. **Survival Prediction**  
   Can a patient’s survival status (Alive or Dead) be predicted using clinical and demographic features?

2. **Tumour Stage and Survival**  
   How do tumour characteristics, specifically T Stage and N Stage, influence overall survival outcomes?

3. **Racial Disparities**  
   Are there significant differences in survival outcomes across different racial groups?

---

## Dataset
- Source: SEER Breast Cancer Dataset (2017 update), accessed via Kaggle  
- Data includes clinical, demographic, and tumour-related variables used to model survival outcomes.

---

## Methodology
The analysis followed a standard machine learning pipeline:
- Data cleaning and preprocessing
- Exploratory Data Analysis (EDA)
- Feature selection
- Model training and evaluation

The following classification models were implemented and compared:
- Logistic Regression
- Decision Tree
- Random Forest

Model performance was evaluated using accuracy, F1 score, and ROC-AUC metrics.

---

## Key Findings
- **Random Forest** consistently outperformed other models across all evaluation metrics, making it the most suitable model for survival prediction in this study.
- Tumour stage (T Stage and N Stage) showed a strong influence on survival outcomes.
- Survival disparities were observed across racial groups, highlighting important ethical and social considerations when deploying predictive models in healthcare.

---

## Ethical Considerations
This project highlights the importance of fairness, transparency, and bias awareness when applying machine learning in healthcare contexts. The presence of racial disparities underscores the need for responsible model design and evaluation to avoid reinforcing existing inequalities.

---

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn

---

## Project Context
This project was completed as part of an MSc programme in AI and Data Science and demonstrates the application of machine learning techniques to a real-world healthcare problem.

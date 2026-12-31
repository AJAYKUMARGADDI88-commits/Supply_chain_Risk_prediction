
# Supply Chain Risk Prediction

## Project Overview
This project focuses on classifying supply chain records into different risk categories using machine learning techniques. The objective is to analyse operational and supplier-related information and identify potential supply chain risks.

## Business Problem
Supply chain disruptions can affect inventory, delivery timelines, supplier reliability and business operations. This project uses historical supply chain data to classify records into three risk categories:

- High Risk
- Moderate Risk
- Low Risk

## Dataset Description
- Dataset contains 113,097 records and 18 columns.
- Target variable: `risk_classification`
- Includes operational, logistics and supplier-related information.
- Includes numerical and categorical features.

## Tools and Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Machine Learning
- Jupyter Notebook

## Project Workflow

1. Business problem understanding
2. Data loading and initial inspection
3. Data cleaning and quality checks
4. Exploratory Data Analysis (EDA)
5. Feature selection and preprocessing
6. Train-test splitting
7. Machine learning model development
8. Model evaluation and comparison
9. Final model selection

## Machine Learning Models
The project explores and compares:

- Logistic Regression
- Decision Tree
- Random Forest
- Artificial Neural Network (ANN)
- XGBoost

## Important Analytical Finding
During initial modelling, an unusually strong relationship was observed between `disruption_likelihood_score` and the target variable. Since its independent origin and availability at prediction time could not be verified, it was excluded from the primary modelling experiment to avoid a potential target leakage issue.

## Evaluation
Models are compared using:
- Accuracy
- Macro F1-score
- Class-level performance

Macro F1-score is particularly important because the dataset has an imbalanced target distribution.

## Conclusion
This project demonstrates an end-to-end machine learning workflow for supply chain risk classification, including data understanding, exploratory analysis, preprocessing, model development and evaluation.

The project also highlights the importance of checking potential data leakage and choosing appropriate evaluation methods before drawing conclusions about model performance.

## Project Files
- `supply_chain_risk_classification_cleaned_final.ipynb` – Main project notebook.
- `dynamic_supply_chain_logistics_dataset_with_country.xls` – Dataset.

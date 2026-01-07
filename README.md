# MTN Nigeria Customer Churn Prediction

## Overview
This project analyzes **customer churn** using decision tree classification on a simulated MTN Nigeria telecom dataset. The focus is on understanding **key churn drivers**, comparing model behaviors (underfitting vs overfitting) and making **business-relevant recommendations**, rather than maximizing predictive accuracy.

## Objectives
- Identify key drivers of customer churn
- Compare shallow, deep and regularized decision tree classifiers & logistic regression model
- Evaluate models using precision, recall, F1-score and confusion matrices
- Interpret results in a realistic telecom business context

## Dataset
Synthetic MTN Nigeria customer data (Q1 2025) containing:
- Demographics (age, gender, state)
- Usage behavior (data usage, purchases)
- Pricing & revenue
- Satisfaction and tenure
- Customer churn status (Yes/No)

*Note: “Reasons for Churn” were excluded from modeling to avoid data leakage and used only for post-model validation.*

## Models Compared
- **Shallow Tree** (max_depth = 3): baseline, intentional underfitting  
- **Deep Tree** (no constraints): demonstrates overfitting  
- **Regularized Tree** (depth + min samples): balanced generalization  
- **Logistic Regression**: linear benchmark for comparison  

## Key Findings
- Churn is driven by **behavioral and lifecycle factors**, not single variables.
- **Age, data usage, satisfaction rate and customer tenure** consistently influence churn risk.
- Deep trees capture more churners but generate many false positives.
- Regularized trees offer the best tradeoff between interpretability, stability and performance.
- Customer-reported churn reasons (pricing, network quality, service) align partially with model findings, validating model logic while highlighting data limitations.

## Business Implications
- Prioritize early-lifecycle customers with low satisfaction for retention.
- Address pricing and value perception for high-spend, declining-engagement users.
- Combine predictive models with qualitative churn reasons for effective churn mitigation.

## Tools & Methods
- Python, pandas, scikit-learn
- Decision Tree Classifier
- Logistic Regression
- Evaluation: accuracy, precision, recall, F1-score, ROC-AUC, confusion matrices

## Conclusion
This project demonstrates how interpretable machine learning models can support churn analysis by balancing predictive performance with business understanding. Decision trees are particularly effective for capturing non-linear, interaction-driven churn patterns common in telecom data.

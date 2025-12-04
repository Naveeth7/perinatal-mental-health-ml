# Fairness-Aware Machine Learning for Predicting Perinatal Mental Health Outcomes using MSDS and ONS Data

This repository contains the code and notebook for the research project:
**"Fairness-Aware Machine Learning for Predicting Perinatal Mental Health Outcomes Using MSDS and ONS Data"**

## Contents
- `perinatal_mental_health_ml.ipynb` – Main analysis notebook  
- `requirements.txt` – Dependencies  
- `.gitignore` – Ensures large datasets are not included  
- `data/` – Folder structure for the user (no raw data committed)

## Summary
This study integrates MSDS monthly maternity datasets with ONS birth, death, and maternal death cohort data to build predictive models for perinatal outcomes.

We evaluate:
- Linear Regression  
- Random Forest  
- XGBoost  
- Fairness-aware techniques using Reweighing and Threshold Optimization

Fairness metrics used:
- Demographic Parity Difference  
- Equal Opportunity Difference  
- Disparate Impact  

## Key Findings
- XGBoost and Random Forest achieved R² ≈ 0.79  
- Reweighing improved fairness with no loss of accuracy  
- Threshold tuning increased accuracy from 57% → 82% while improving fairness metrics  

## Reproducibility
Install dependencies:

```bash
pip install -r requirements.txt
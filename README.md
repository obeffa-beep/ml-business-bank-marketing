# Bank Marketing – Term Deposit Subscription Prediction

## Project Overview

Machine Learning for Business project developed as part of
the MSc in AI & Entrepreneurship at Albert School and
POLIMI Graduate School of Management.

## Business Objective

Predict whether a customer will subscribe to a term deposit
and minimize the estimated misclassification costs associated
with the bank's marketing campaign.

## Methodology

- Business framing and data preparation
- Leakage-free preprocessing pipeline
- Stratified 5-fold cross-validation
- Classification metrics and model evaluation
- Cost-sensitive threshold optimization
- Class imbalance strategies: Class Weight and SMOTE
- Model explainability using SHAP
- Statistical comparison and business value assessment
- Model Card

## Business Cost Assumptions

- False Positive: EUR 5
- False Negative: EUR 50
- Target cost reduction: at least 20%

## Selected Model

Based on validation set results:

| Metric | Value |
|---|---:|
| Model | Random Forest |
| Imbalance strategy | Class Weight |
| Optimal threshold | 0.21 |
| Accuracy | 72.62% |
| Precision | 26.18% |
| Recall | 73.55% |
| F1 Score | 0.3861 |
| F2 Score | 0.5400 |
| Estimated business cost | EUR 18,735 |

Final test set evaluation is pending.

## Installation

Create a virtual environment and install the dependencies:

    python -m venv .venv
    source .venv/bin/activate
    pip install -r requirements.txt

## Repository Structure

- evaluation_report.ipynb: Business framing and pipeline
- model_evaluation.ipynb: Model evaluation and selection
- business_analysis.ipynb: Threshold and cost optimization
- data/: Dataset
- requirements.txt: Project dependencies
- README.md: Project documentation

### Model Explainability

The selected Random Forest model is interpreted using:

- Impurity-based feature importance
- Permutation importance
- Feature importance ranking comparison
- Global SHAP analysis on 500 validation customers
- Local SHAP explanations for the three highest-scoring customers
- SHAP additivity verification

Generated figures:

- [Impurity-Based Feature Importance](figures/feature_importances.png)
- [Permutation Importance](figures/permutation_importance.png)
- [SHAP Beeswarm Plot](figures/shap_beeswarm.png)
- [SHAP Waterfall – Customer 1](figures/shap_waterfall_top_1.png)
- [SHAP Waterfall – Customer 2](figures/shap_waterfall_top_2.png)
- [SHAP Waterfall – Customer 3](figures/shap_waterfall_top_3.png)

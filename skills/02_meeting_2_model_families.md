# Skill 02 - Second Meeting: Model Families and Cutoffs

## Objective

Present 2-3 modeling alternatives from different families, compare their performance, and propose intervention cutoffs.

## Recommended Families

1. Regularized logistic regression (interpretable baseline).
2. Random forest or gradient boosting tree (nonlinear baseline).
3. CatBoost/LightGBM/XGBoost (strong tabular benchmark).

## Workflow

1. Split strategy:
   - stratified train/validation or stratified CV.
   - keep a locked final validation split for comparison.
2. Common preprocessing policy per model:
   - IDs excluded from predictors.
   - categorical encoding strategy documented.
   - missingness strategy consistent within comparison round.
3. Evaluate:
   - ROC-AUC, PR-AUC, sensitivity, specificity, PPV, NPV.
   - calibration plot + Brier score if possible.
4. Choose 2-4 cutoff candidates based on operational use.

## Cutoff Analysis

For each threshold include:
- expected true positives/false positives.
- sensitivity/specificity tradeoff.
- practical operational meaning for ICU.

## Done Criteria

- One comparison table across models.
- One ROC/PR chart.
- One threshold table with clinical interpretation.

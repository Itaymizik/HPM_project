# Skill 05 - Fifth Meeting: Uncertainty via Bootstrap

## Objective

Report uncertainty intervals for key performance metrics in language a clinical stakeholder can understand.

## Metrics to Bootstrap

- ROC-AUC (required).
- PR-AUC (recommended with class imbalance).
- sensitivity/specificity at selected cutoffs.
- calibration slope/intercept (optional).

## Workflow

1. Fix a final model configuration.
2. Draw bootstrap samples from validation data (e.g., 1000 resamples).
3. Recompute metrics per resample.
4. Report median + 95% interval.

## Reporting Language

- "Our AUC is X, with a likely range of Y to Z under similar samples."
- "At threshold T, sensitivity is likely between A and B."

## Done Criteria

- Distribution plot for at least one metric.
- CI table for all main metrics.
- Plain-language interpretation slide.

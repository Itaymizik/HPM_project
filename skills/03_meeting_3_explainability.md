# Skill 03 - Third Meeting: Explainability

## Objective

Provide global and local explainability, and compare your model signal with APACHE-related variables.

## Global Explainability Options

- Permutation feature importance.
- SHAP summary (if tree model).
- Partial Dependence / ICE for top features.

## Local Explainability Options

- SHAP force/waterfall for individual patients.
- LIME or local surrogate explanations.
- Counterfactual examples for selected cases.

## APACHE Comparison

- Compare ranking of key predictors vs:
  - `apache_4a_hospital_death_prob`
  - `apache_4a_icu_death_prob`
- Check whether your model adds value beyond APACHE proxies.

## Workflow

1. Select 3 representative patients:
   - high risk true positive.
   - false positive.
   - false negative.
2. Explain local prediction drivers for each.
3. Summarize where explanations are robust vs unstable.

## Done Criteria

- At least 2 global explanation plots.
- At least 2 local explanation case studies.
- Clear statement on overlap and differences with APACHE signal.

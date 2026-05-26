# Skill 04 - Fourth Meeting: Missing Data Strategy

## Objective

Compare performance and behavior across missing-data handling alternatives, including multiple imputation.

## Required Alternatives

1. Complete-case analysis.
2. Native missing handling (model accepts NaN).
3. Single imputation + missing indicators (or "missing" category).
4. Multiple imputation (at least one method).

## Workflow

1. Build one consistent evaluation protocol.
2. Run all alternatives with same split and metric set.
3. Compare:
   - ROC-AUC / PR-AUC.
   - calibration.
   - subgroup stability.
   - training complexity and runtime.
4. Surface concrete imputed examples for clinical sanity check.

## Practical Rules

- Never fit imputers on full data before split.
- Keep imputation logic inside CV folds/pipeline.
- Document which columns get which imputer.

## Done Criteria

- One table comparing all missing-data alternatives.
- At least 3 medically interpretable imputation examples.
- Final recommended missing-data policy with rationale.

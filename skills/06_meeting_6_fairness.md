# Skill 06 - Sixth Meeting: Fairness Audit

## Objective

Assess potential unfairness across protected groups and suggest mitigation options.

## Protected Variables (from course request)

- `age`
- `gender`
- `ethnicity`
- `hospital_id` (possible SES proxy)

## Workflow

1. Define subgroup bins:
   - age bands (example: <45, 45-64, 65-79, 80+).
   - explicit category values for gender/ethnicity.
2. Compute subgroup metrics:
   - ROC-AUC, PR-AUC.
   - sensitivity/specificity/PPV at operational cutoff.
   - calibration by subgroup.
3. Add intersectional analysis where sample size allows.
4. Flag statistically or operationally meaningful disparities.

## Mitigation Options

- Threshold adjustment by operational context.
- Reweighting or resampling.
- Group-aware calibration checks.
- Data quality improvements for underrepresented groups.

## Done Criteria

- One subgroup performance table.
- One disparity summary with prioritized risks.
- One mitigation proposal with implementation feasibility.

# Skills Folder - ICU Mortality Project

This folder is a practical workflow for your Kaggle/course project based on:
- `Instructions&Matirials/Course project.pptx`
- `Instructions&Matirials/Model Families v2.pdf`
- `Instructions&Matirials/Performance Measures v3.pdf`
- `Instructions&Matirials/2 - Interpretable ML full.pdf`
- `Dataset/`

Use these files as a step-by-step operating manual for the six course meetings plus final submission.

## Folder Map

- `project_context.md`: fixed project facts (target, rows, columns, missingness, key constraints).
- `01_meeting_1_data_story.md`: first meeting with ICU head, data reliability and business framing.
- `02_meeting_2_model_families.md`: compare 2-3 model families and intervention cutoffs.
- `03_meeting_3_explainability.md`: global and local explainability, plus APACHE comparison.
- `04_meeting_4_missing_data.md`: missing data strategy comparison including multiple imputation.
- `05_meeting_5_uncertainty_bootstrap.md`: bootstrap confidence intervals for performance.
- `06_meeting_6_fairness.md`: subgroup and intersectional fairness checks.
- `07_kaggle_submission.md`: final training and submission workflow.
- `templates/`: reusable templates for slides, experiments, subgroup reporting.

## Recommended Order

1. Read `project_context.md` once and keep it as source-of-truth.
2. Execute meetings `01` to `06` in order.
3. Track runs in `templates/experiment_log.csv`.
4. Build final leaderboard submission using `07_kaggle_submission.md`.

## Definition of Done

- Each meeting has concrete outputs (tables/plots/slide bullets).
- You can justify model choices to a clinical stakeholder.
- You submit a valid `encounter_id,hospital_death` prediction file.

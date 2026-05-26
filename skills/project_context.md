# Project Context (Ground Truth)

## Data Assets

- Training: `Dataset/training_v2.csv`
- Test/Unlabeled: `Dataset/unlabeled.csv`
- Dictionary: `Dataset/WiDS Datathon 2020 Dictionary.csv`
- Submission example: `Dataset/samplesubmission.csv`
- Submission template: `Dataset/solution_template.csv`

## Problem Setup

- Task: binary classification (in-hospital mortality).
- Target column: `hospital_death`.
- Submission: probability for each `encounter_id`.
- Primary metric: ROC-AUC.

## Dataset Facts (from local data check)

- Training shape: `91,713 x 186`.
- Positive class rate: `~0.0863` (strong class imbalance).
- Test shape: `39,308 x 186`.
- In `unlabeled.csv`, `hospital_death` exists but all values are null.
- High missingness: `74` features have >50% missing values.

## Important Column Types

- Identifiers (do not use as standard predictors):
  - `encounter_id`, `patient_id`, `hospital_id`, `icu_id`
- Main categorical columns (object dtype):
  - `ethnicity`, `gender`, `hospital_admit_source`, `icu_admit_source`, `icu_stay_type`, `icu_type`, `apache_3j_bodysystem`, `apache_2_bodysystem`

## Course-Driven Requirements

From `Course project.pptx`, your outputs must cover:
1. Data understanding and communication.
2. Multiple model families and cutoffs.
3. Explainability (global + local).
4. Missing-data strategy comparison.
5. Uncertainty via bootstrap.
6. Fairness analysis across protected groups.

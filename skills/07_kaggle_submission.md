# Skill 07 - Kaggle Submission Workflow

## Objective

Produce a valid competition submission from your selected final model.

## Steps

1. Finalize training feature set and preprocessing pipeline.
2. Train on full `training_v2.csv` with `hospital_death` as label.
3. Predict probabilities on `unlabeled.csv`.
4. Build submission with exactly:
   - columns: `encounter_id,hospital_death`
   - one row per test encounter.
5. Validate:
   - no missing predictions.
   - all probabilities in [0,1].
   - row count matches unlabeled data.

## File Checks

- Compare output format against `Dataset/samplesubmission.csv`.
- Use `Dataset/solution_template.csv` to verify row ordering if needed.

## Done Criteria

- Submission CSV passes local format checks.
- Reproducible script/notebook cell that regenerates the same file.

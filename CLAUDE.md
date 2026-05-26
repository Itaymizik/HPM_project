# ICU Mortality Prediction — Project Context for Claude

## What This Is

MSc course project (Predictive Modeling in Healthcare, instructors: Noam Barda & Noa Dagan).
Uses the **WiDS Datathon 2020** dataset to build an ICU in-hospital mortality classifier.
Deliverables are 6 stakeholder presentations + a Kaggle submission.

---

## Dataset

| File | Description |
|------|-------------|
| `Dataset/training_v2.csv` | 91,713 rows × 186 columns, labeled |
| `Dataset/unlabeled.csv` | 39,308 rows × 186 columns, test set |
| `Dataset/WiDS Datathon 2020 Dictionary.csv` | Feature dictionary |
| `Dataset/samplesubmission.csv` | Submission format |
| `Dataset/solution_template.csv` | Row ordering for submission |

**Target:** `hospital_death` (binary: 0 = survived, 1 = died)  
**Metric:** ROC-AUC (submission output must be probabilities, not 0/1)  
**Class imbalance:** ~8.6% positive rate  
**Missingness:** 74 features have >50% missing values  

### Key Column Types
- **Identifiers (exclude from predictors):** `encounter_id`, `patient_id`, `hospital_id`, `icu_id`
- **Categorical (object dtype):** `ethnicity`, `gender`, `hospital_admit_source`, `icu_admit_source`, `icu_stay_type`, `icu_type`, `apache_3j_bodysystem`, `apache_2_bodysystem`
- **Feature naming conventions:** `d1_` = first 24 hours, `h1_` = first hour; `_min`/`_max` suffixes = worst/best value in that window
- **APACHE benchmarks:** `apache_4a_hospital_death_prob`, `apache_4a_icu_death_prob` — compare your model against these

---

## Course Deliverables (6 Meetings)

### Meeting 1 — Data Story & Reliability
Present to a non-technical ICU head. Frame the model as risk prediction, not causal inference.
- Slide: business framing ("supports decisions; does not replace clinical judgment")
- Slide: data coverage and feature groups (demographics, comorbidities, vitals, labs, APACHE)
- Slide: missingness and class imbalance risks
- **Done when:** ICU head can explain model purpose in one sentence

### Meeting 2 — Model Families & Cutoffs
Compare 2–3 model families from different paradigms.
- Recommended families: (1) regularized logistic regression, (2) random forest, (3) gradient boosting (XGBoost/LightGBM/CatBoost)
- Evaluation: ROC-AUC, PR-AUC, sensitivity, specificity, PPV, NPV; calibration plot + Brier score
- Choose 2–4 threshold candidates with clinical interpretation (expected TPs/FPs, sensitivity/specificity tradeoff)
- **Outputs:** one model comparison table, one ROC/PR chart, one threshold table

### Meeting 3 — Explainability
Global and local explanations, benchmarked against APACHE scores.
- **Global:** SHAP summary plot, permutation feature importance, PDP for top features
- **Local:** SHAP force/waterfall plots for 3 representative patients (true positive, false positive, false negative)
- Compare top predictors to APACHE variables — does the model add value beyond APACHE?
- **Outputs:** ≥2 global plots, ≥2 local case studies, statement on APACHE overlap

### Meeting 4 — Missing Data Strategy
Compare 4 strategies head-to-head with the same split and metric set:
1. Complete-case analysis
2. Native missing handling (tree models accept NaN directly)
3. Single imputation + missing indicators
4. Multiple imputation (e.g., MICE)
- Never fit imputers on full data before split — keep imputation inside CV folds
- Show ≥3 medically interpretable imputation examples for clinical sanity check
- **Outputs:** strategy comparison table, final recommended policy with rationale

### Meeting 5 — Uncertainty via Bootstrap
Bootstrap 1000 resamples from the validation set on the final fixed model.
- Report for: ROC-AUC (required), PR-AUC, sensitivity/specificity at chosen cutoffs
- Format: median + 95% CI
- Stakeholder language: "Our AUC is X, with a likely range of Y to Z under similar samples."
- **Outputs:** distribution plot for ≥1 metric, CI table for all main metrics, plain-language slide

### Meeting 6 — Fairness Audit
Subgroup performance across protected variables: `age` (bands: <45, 45–64, 65–79, 80+), `gender`, `ethnicity`, `hospital_id` (SES proxy).
- Compute per-subgroup: ROC-AUC, PR-AUC, sensitivity/specificity/PPV at operational cutoff, calibration
- Add intersectional analysis where sample size allows
- Flag statistically or operationally meaningful disparities
- Propose mitigation (threshold adjustment, reweighting, group-aware calibration)
- **Outputs:** subgroup performance table, disparity summary, mitigation proposal

---

## Kaggle Submission

Train final model on full `training_v2.csv`, predict probabilities on `unlabeled.csv`.
Output: CSV with exactly `encounter_id,hospital_death` columns, one row per test encounter.
Validate: no missing predictions, all probabilities in [0,1], row count matches unlabeled data.

---

## Course Concepts to Apply

### Performance Metrics (from Performance Measures lecture)
- **Primary:** ROC-AUC (semi-proper, scale-invariant, integrates over all thresholds)
- **Always show:** smooth calibration plot (LOESS/spline vs. diagonal)
- **At chosen threshold:** sensitivity, specificity, PPV, NPV together (never in isolation)
- **Avoid:** accuracy on imbalanced data; categorical NRI is gameable
- **For decision-making:** Decision Curve Analysis (net benefit at threshold)
- Calibration slope = 1 is ideal; Brier score + log-loss for model selection

### Model Families (from Model Families lecture)
- **Logistic regression:** interpretable baseline; coefficients = log-odds; regularize with LASSO/Elastic Net
- **Tree ensembles:** random forests (bagging + feature subsampling), gradient boosting (sequential residual fitting)
- **Gradient boosted trees:** best out-of-box performance on tabular data; use XGBoost or LightGBM
- **Survival models (not needed here):** Cox regression, random survival forests — this problem is flat (binary outcome, fixed follow-up)
- Model selection criterion: properly scored metric (log-loss or Brier), never accuracy

### Explainability (from Interpretable ML lecture)
- **Global, model-agnostic:** permutation feature importance, PDP (marginal effect), ICE (per-instance PDP)
- **Global, tree-specific:** SHAP summary plot (feature importance × direction × magnitude), SHAP dependence plot
- **Local:** SHAP force/waterfall plots, LIME (local surrogate), counterfactual explanations
- **Interpretability–performance tradeoff:** logistic regression is most interpretable; gradient boosting needs post-hoc XAI
- SHAP values sum to: prediction − average prediction (efficiency property)
- Use TreeSHAP (fast, exact for tree models) via the `shap` Python package

---

## Existing Work

| File | Status |
|------|--------|
| `EDA/EDA_final.ipynb` | EDA notebook |
| `EDA_final+preprocessing+model_training.ipynb` | Combined pipeline notebook |
| `EDA/build_eda_notebook.py` | Script to build EDA notebook |

### Skill Guides (step-by-step instructions per meeting)
- `skills/project_context.md` — dataset facts (source of truth)
- `skills/01_meeting_1_data_story.md` through `skills/07_kaggle_submission.md`
- `skills/templates/` — experiment log CSV, subgroup report template, slide checklist

---

## Development Environment

- Python on Windows (PowerShell)
- Key libraries: pandas, numpy, matplotlib, seaborn, scikit-learn, jupyter, nbformat
- Permitted Bash patterns are in `.claude/settings.local.json`

---

## Working Principles

- **Do not use accuracy** as a metric — outcome is imbalanced (~8.6% positive)
- **Never fit preprocessing on the full dataset** before train/val split (imputers, scalers)
- **Exclude identifiers** (`encounter_id`, `patient_id`, `hospital_id`, `icu_id`) from features
- **Always show calibration** alongside discrimination
- **Compare to APACHE** — `apache_4a_hospital_death_prob` is the clinical benchmark
- Explanations for clinicians should be contrastive and focus on abnormal/unexpected features

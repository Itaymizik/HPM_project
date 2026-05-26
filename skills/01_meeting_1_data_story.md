# Skill 01 - First Meeting: Data Story and Reliability

## Objective

Explain to the ICU head what you can build, what it can and cannot do, and why the dataset is reliable enough to start.

## Must Deliver

- 1 slide: business framing (risk prediction, not causal effect).
- 1 slide: data coverage and feature groups.
- 1 slide: missingness and imbalance risks.

## Workflow

1. Create a one-page data profile:
   - row count, column count, target prevalence.
   - missingness heatmap or top missing columns table.
2. Group features into clinical categories:
   - demographics, comorbidities, vitals, labs, APACHE features.
3. Clarify model scope:
   - predicts mortality risk probability.
   - does not prescribe treatment by itself.

## Stakeholder Language

- "This model prioritizes who may need rapid attention."
- "It supports decisions; it does not replace clinical judgment."

## Done Criteria

- ICU head can explain model purpose in one sentence.
- Risks from missing data and imbalance are clearly communicated.

# Diabetes Risk Analytics: Classification, Threshold Trade-off and Power BI Dashboard

Academic project (MBA Business Analytics, IIFT Delhi), built individually. A logistic-regression diabetes
classifier on a 2,000-patient healthcare dataset, a threshold analysis for screening use, and a
Power BI dashboard. This repository holds the analysis notebook and the dashboard file.

**Read this first: the dataset is synthetic and its diabetes label is almost a fixed rule.**
Every diabetic patient has BMI ≥ 30 and glucose ≥ 140, and the rule "BMI ≥ 30 and glucose ≥ 140"
alone classifies **99.35%** of patients correctly (recall 100%, precision 95.3%). That beats the
logistic regression (93.7% accuracy). The other features (age, blood pressure, cholesterol,
smoking, alcohol, activity, family history) have near-zero correlation with the label
(|r| < 0.04). The high AUC below therefore shows that the model can recover a rule built into the
data, not that it predicts diabetes in real patients. The project is a good exercise in method and
a poor guide to clinical reality.

## What was done

- Logistic regression with standardised inputs, evaluated by **stratified 5-fold cross-validation**
  (out-of-fold predictions, so no patient is scored by a model that trained on them).
- Metrics at the 0.5 cut-off: AUC 0.972, accuracy 93.7%, precision 79.3%, recall 70.2%,
  F1 0.745, MCC 0.711. Confusion matrix: 1,690 true negatives, 48 false positives,
  78 false negatives, 184 true positives.
- **Threshold trade-off for screening.** Lowering the cut-off from 0.5 to 0.15 raises recall from
  70.2% to 93.9% and cuts missed cases from 78 to 16, at the price of precision falling from 79.3%
  to 58.9% and 172 false alarms instead of 48. Which point is right depends on the relative cost of
  a missed case and a false alarm, which the data cannot tell us.
- Subgroup rates: diabetes prevalence is 46.8% when BMI ≥ 30 and 0.0% below it; 28.9% when
  glucose ≥ 140 and 0.0% below it; 95.3% when both hold (n = 275, 7.3× the 13.1% base rate), and
  that group contains all 262 diabetic patients.
- Standardised odds ratios: BMI 34.1 and glucose 16.3 per one standard deviation. These are
  inflated by the near-deterministic label and should not be read as real-world effect sizes.

## Files

| File | What it is |
|---|---|
| `diabetes_risk_analysis.ipynb` | Analysis notebook (model, cross-validation, thresholds, subgroups, odds ratios) |
| `Diabetes_Risk_Dashboard.pbix` | Power BI dashboard: patient count, diabetes rate, age band, gender, smoking, activity, family history, glucose bins, and model metrics |

The dataset (2,000 synthetic patient records) was supplied for the course and is not redistributed
here. To rerun the notebook, place it at `data/diabetes_patients_2000.csv`.

## Limitations

1. Synthetic data with a near-deterministic label, as above. No external validity.
2. Cross-validation was used for evaluation; there is no separate held-out test set, and the
   threshold analysis is read off the same out-of-fold predictions.
3. A two-line rule outperforms the model, so the model adds no value on this data.
4. Odds ratios are not causal and are inflated by the label construction.

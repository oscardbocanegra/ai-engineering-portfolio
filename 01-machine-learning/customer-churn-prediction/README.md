# Customer Churn Prediction
 
> **Status: Planned** · Stage 2 · Intermediate · Estimated 2 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Estimate churn risk for a fictional telecom customer population and provide a prioritized retention review list with interpretable features.

**Why it matters:** Show business classification, probability calibration and meaningful explanations rather than only accuracy.

## 2. Scope and dataset

[IBM Telco Customer Churn sample](https://github.com/IBM-Labs/telco-customer-churn-on-icp4d), if terms permit. Treat it as a cross-sectional sample; do not claim true month-ahead forecasting without longitudinal data. Stratified train/validation/test; remove ID; avoid target-derived fields. Synthetic alternative explicitly marked.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, pandas, scikit-learn, CatBoost or LightGBM (optional), SHAP, matplotlib, pytest; optional Streamlit.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Customer snapshot → feature validation/encoding → calibrated classifier → ranked review list → explanatory report
```

**Baseline / model strategy:** Dummy and logistic regression with one-hot encoding; compare boosted trees, using the same splits.

## 5. Evaluation and acceptance criteria

PR-AUC, ROC-AUC, Brier score, calibration curves, precision@k, confusion matrix at selected threshold; report subgroup uncertainty and no causal interpretation of feature importance.

**Completion gate:** Reproducible held-out baseline comparison; documented calibration and threshold; explanations do not imply that a retention action causes a change.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Inspect schema, prepare leakage-safe stratified splits and baseline; compare candidate models. |
| Week 2 | Calibrate risk, evaluate ranked review budgets and slice-level errors; package batch inference and report. |

## 7. Final deliverables

EDA, model pipeline, validation report, ranking CSV generated locally, model card and reproducible tests.

Suggested implementation layout (adapt to scope):

```text
customer-churn-prediction/
├── README.md
├── data/README.md
├── notebooks/
├── src/
├── tests/
├── configs/
├── reports/
├── requirements.txt
└── Dockerfile          # optional for projects without a service
```

## 8. Dependencies and stretch goals

**Dependency:** None.

**Stretch (only after MVP):** Interactive what-if dashboard using fictitious input, not causal predictions.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

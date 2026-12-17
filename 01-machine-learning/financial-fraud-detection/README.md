# Financial Fraud Detection
 
> **Status: Planned** · Stage 2 · Intermediate-advanced · Estimated 3 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Train a transaction-risk scorer that prioritizes a limited queue of suspicious payments for review.

**Why it matters:** Show how imbalanced classification, cost-sensitive evaluation and threshold decisions affect an operational workflow.

## 2. Scope and dataset

[ULB Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud/) (anonymized features, heavily imbalanced labels); confirm current access/terms and do not redistribute. Alternative: generate labeled simulated transactions with explicit assumptions. Use temporal split if original Time column is present and chronology is usable; report short collection window/limitations. Otherwise use stratified split and label it accurately.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, pandas, scikit-learn, imbalanced-learn (optional), XGBoost or LightGBM, SHAP, MLflow, pytest.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Transaction table → validation and preprocessing → training pipeline → calibrated score → validation-selected threshold → review queue
```

**Baseline / model strategy:** Dummy/majority, weighted logistic regression; compare tree boosting. Apply scaling or resampling inside training folds only. Never resample holdout.

## 5. Evaluation and acceptance criteria

PR-AUC (average precision), recall at a fixed false-positive rate or review budget, precision@k, calibration/Brier score and confusion matrix. Accuracy is not the primary measure. Use validation to choose threshold; report test once.

**Completion gate:** Baseline and boosted results compared without holdout leakage, operational threshold explicitly justified, false-positive and false-negative limitations documented; no automated transaction-blocking claims.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Acquire permitted dataset, inspect prevalence and temporal split, implement leakage-safe baseline. |
| Week 2 | Fit weighted/boosted models, tune against PR-AUC, choose threshold under review constraints. |
| Week 3 | Evaluate held-out performance, SHAP aggregate feature explanations, model card and reproducible tests. |

## 7. Final deliverables

Data instructions, EDA, train/evaluate commands, model card, threshold trade-off plot, risk-score batch artifact and tests.

Suggested implementation layout (adapt to scope):

```text
financial-fraud-detection/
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

**Stretch (only after MVP):** Simulate distribution shift and export a model for the MLOps project.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

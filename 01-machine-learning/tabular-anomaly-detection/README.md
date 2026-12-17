# Tabular Anomaly Detection
 
> **Status: Planned** · Stage 4 · Intermediate · Estimated 2 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Identify anomalous telemetry readings in synthetic operational data without training on anomaly labels.

**Why it matters:** Demonstrate unsupervised methods, threshold selection and controlled false-alarm analysis.

## 2. Scope and dataset

Create deterministic multivariate sensor/transaction telemetry with normal correlated features and injected point/contextual anomalies, including seasonal drift. Split chronologically or by simulated device groups; train on normal-only data in controlled benchmark, document unrealistic injection assumptions. Labels used for validation/test metrics, not unsupervised fitting.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, pandas, scikit-learn, NumPy, matplotlib, pytest.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Telemetry → validation/scaling → anomaly model → score → threshold → anomalous record review
```

**Baseline / model strategy:** Robust univariate z-score/MAD, then Isolation Forest and Local Outlier Factor novelty mode (fit on normal train, score unseen records).

## 5. Evaluation and acceptance criteria

PR-AUC, recall at specified false-alert rate, false alarms per 1,000 records, detection by anomaly type and shift; validation threshold fixed before test.

**Completion gate:** Train/validation/test separated; no anomaly labels used to fit unsupervised models; report performance by injected anomaly family and normal shift.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Create synthetic scenarios, splits, reference baseline and tests. |
| Week 2 | Compare unsupervised methods, select threshold, analyze false alerts and publish benchmark. |

## 7. Final deliverables

Generator, score functions, experiment notebook/report, plots, fixtures and unit tests.

Suggested implementation layout (adapt to scope):

```text
tabular-anomaly-detection/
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

**Dependency:** None; reuse generator and fixed split for Deep Autoencoder.

**Stretch (only after MVP):** Add appropriately licensed real telemetry dataset and benchmark separately.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

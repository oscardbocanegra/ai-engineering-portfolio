# Model Serving & Drift Monitoring
 
> **Status: Planned** · Stage 3 · Advanced · Estimated 3 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Turn the fraud scorer (or a small independent tabular surrogate) into a versioned inference service with CI and simulated model/data monitoring.

**Why it matters:** Demonstrate lifecycle management and how a deployed model can be tested, observed, rolled back and reviewed.

## 2. Scope and dataset

Use the prior fraud project's permitted preprocessing/trained artifact locally; for CI use deterministic synthetic fixtures and a synthetic drift scenario. Labels arrive only in a simulated delayed stream; do not infer performance without labels.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, FastAPI, Pydantic, MLflow, Docker, pytest, GitHub Actions, Prometheus metrics (optional), Evidently or explicit statistical drift checks.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Training run → model registry/versioned artifact → container API → request/latency metrics → drift report → alert/review → manual promotion/rollback
```

**Baseline / model strategy:** Fixed model and reference feature distribution; compare stable stream vs intentionally shifted synthetic stream. Validate API against offline predictions.

## 5. Evaluation and acceptance criteria

Contract/correctness tests, p50/p95 latency on specified hardware and load, error rate, data-quality checks, drift score or PSI with documented binning; delayed performance metrics when labels are available; false alarms.

**Completion gate:** One-command local service setup documented, tests for request validation/model parity, reproducible drift alert scenario plus non-drift control, rollback instructions verified.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Freeze a reproducible model version, schema and inference API; add parity tests. |
| Week 2 | Containerize, add CI tests and versioned artifacts; exercise invalid input and rollback. |
| Week 3 | Implement synthetic drift simulator and dashboard/report, document alert thresholds, latency and limitations. |

## 7. Final deliverables

Dockerfile, model registry instructions, FastAPI service, CI workflow, drift report, test suite and runbook.

Suggested implementation layout (adapt to scope):

```text
model-serving-drift-monitoring/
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

**Dependency:** Financial Fraud Detection or independent synthetic fallback.

**Stretch (only after MVP):** Canary deployment simulation, open telemetry and load test; no paid cloud infrastructure required.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

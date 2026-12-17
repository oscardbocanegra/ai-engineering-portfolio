# ATM Cash Demand Forecasting
 
> **Status: Planned** · Stage 1 · Advanced · Estimated 4 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Forecast daily ATM cash withdrawals for the next 10 days and compare replenishment policies that trade off stockouts and cash holding.

**Why it matters:** Demonstrate temporal forecasting and decision support without accessing bank infrastructure, actual transaction logs or production policies.

## 2. Scope and dataset

Start with an original synthetic multi-ATM daily dataset: withdrawal totals, ATM ID, calendar effects and simulated paydays; distinguish latent demand from observed withdrawals in stockouts. Optional: user's prior ATM Transactions dataset only if its exact source, license, schema and redistribution rights are verified; otherwise publish the synthetic generator and assumptions. Keep real corporate data out.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, pandas, NumPy, scikit-learn, LightGBM, statsmodels, MLflow, matplotlib, pytest, FastAPI optional.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Daily cash series → calendar/lag features → rolling-origin training → 1–10-day forecast → replenishment simulation → metrics/dashboard
```

**Baseline / model strategy:** Seasonal naive (same weekday) and historical moving average; compare direct horizon-specific regressors and optionally a recursive model. Lags use history available at each forecast origin.

## 5. Evaluation and acceptance criteria

MAE and bias by ATM/horizon; WAPE only where denominator is positive; rolling-origin evaluation; simulated stockout rate, cash holding cost and replenishment cost under identical assumptions. Report uncertainty and payday slices; no real-bank guarantees.

**Completion gate:** Reproduce baseline and candidate scores with strictly historical features; 10-day forecasts for every eligible ATM; accounting checks in simulator, sensitivity to costs, documented assumptions.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Set data schema, simulate calendar and withdrawal patterns, inspect demand/observed-withdrawal distinction. |
| Week 2 | Implement rolling-origin split, naive and feature-engineered baseline; prevent future leakage. |
| Week 3 | Train multi-horizon models and compare errors across dates, ATMs and horizons. |
| Week 4 | Run constrained replenishment simulation, tests and dashboard/report; package training and forecast commands. |

## 7. Final deliverables

Dataset generator/config, forecasting library, rolling validation notebook, forecast evaluation report, inventory simulator and visualization.

Suggested implementation layout (adapt to scope):

```text
atm-cash-demand-forecasting/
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

**Dependency:** None; later informs the reinforcement learning inventory project.

**Stretch (only after MVP):** Probabilistic quantile forecasts and optional denomination-level allocation with synthetic notes.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

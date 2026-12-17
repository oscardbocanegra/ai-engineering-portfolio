# Retail Demand Forecasting
 
> **Status: Planned** · Stage 2 · Intermediate-advanced · Estimated 3 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Forecast next-week product demand for a selected set of retail products and compare pooled global vs individual forecasts.

**Why it matters:** Demonstrate intermittent demand, panel-series validation, business aggregation and scalable features.

## 2. Scope and dataset

[UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail), CC BY 4.0 (attribute source). Aggregate quantity by StockCode/day; define cancellation/return policy, missing date vs zero sales, and active product criteria. Select products using training period only; exclude customer identifiers. Observed sales are not unconstrained demand.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, pandas, NumPy, statsmodels, scikit-learn, LightGBM, matplotlib, pytest.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Transactions → cleaning and daily SKU panel → rolling-origin features → local/global forecasts → product and aggregate metrics
```

**Baseline / model strategy:** Naive, weekly seasonal naive, moving average; add Croston-style or simple intermittent baseline as applicable, compare LightGBM panel regression.

## 5. Evaluation and acceptance criteria

MAE by SKU/horizon, WAPE when actual aggregate is nonzero, forecast bias, performance by sales volume/intermittency; same rolling split; no future stock/price information.

**Completion gate:** No future leakage, return policy documented, consistent SKU/horizon comparison; reconcile aggregate sales with cleaned transaction records.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Define cleaning rules for returns, construct panel and holdout; implement seasonal baseline. |
| Week 2 | Build lagged panel features, compare local/global models with rolling validation. |
| Week 3 | Report SKU segments and aggregate errors, reproducible prediction job and data checks. |

## 7. Final deliverables

Data aggregation pipeline, notebook, baseline/model code, rolling validation reports and forecast charts.

Suggested implementation layout (adapt to scope):

```text
retail-demand-forecasting/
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

**Dependency:** None; reuse documented cleaning rules for PySpark project.

**Stretch (only after MVP):** Prediction intervals and integration with PySpark feature pipeline.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

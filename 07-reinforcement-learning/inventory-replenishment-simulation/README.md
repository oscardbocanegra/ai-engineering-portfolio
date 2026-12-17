# Inventory Replenishment Simulation
 
> **Status: Planned** · Stage 5 · Advanced · Estimated 4 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Develop a Gymnasium environment in which an agent chooses replenishment quantities over time while balancing stockouts, holding costs and ordering costs.

**Why it matters:** Demonstrate sequential decision-making and whether RL adds value relative to interpretable inventory heuristics.

## 2. Scope and dataset

Independent synthetic demand episodes with seasonality, random shocks, lead times and capacity constraints. Train/validation/test episode seeds fixed and disjoint; all methods face identical demand paths. No real-life replenishment decisions executed.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, NumPy, Gymnasium, Stable-Baselines3, pandas, matplotlib, pytest; CPU-first toy environment.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Synthetic demand → environment state → feasible order action → lead-time/inventory transition → cost/reward → policy learning/evaluation
```

**Baseline / model strategy:** No-order sanity baseline, reorder point/order-up-to policy; compare PPO for discrete order-size choices (or another justified bounded policy). Enforce feasibility and accounting in environment.

## 5. Evaluation and acceptance criteria

Mean cumulative cost/reward with variability across held-out seeds, stockout rate, fill rate, average inventory, order frequency; cost and demand-shock sensitivity; no claims of optimality.

**Completion gate:** Environment respects inventory bounds and lead times; identical held-out episodes for all methods; compare RL vs heuristic across seeds, even if RL underperforms.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Define state/action/reward/lead time and deterministic transition tests. |
| Week 2 | Implement heuristic baseline and episode evaluator; verify inventory conservation. |
| Week 3 | Train RL policy with controlled seeds; compare on validation and tune reward only there. |
| Week 4 | Evaluate disjoint episodes, sensitivity and compute cost, package environment/demo and report. |

## 7. Final deliverables

Gymnasium environment, tests, baselines, training config, policy plots and comparison report.

Suggested implementation layout (adapt to scope):

```text
inventory-replenishment-simulation/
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

**Dependency:** ATM Cash Demand Forecasting concepts recommended; independent demand generator required.

**Stretch (only after MVP):** Interact with probabilistic forecast from ATM project in synthetic simulation; compare policy robustness.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

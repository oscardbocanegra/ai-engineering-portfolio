# Open Research Baseline Reproduction: Fashion-MNIST
 
> **Status: Planned** · Stage 5 · Advanced · Estimated 3 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Reproduce a clearly defined baseline from the Fashion-MNIST benchmark, then run a controlled ablation comparing preprocessing and model families under fixed data splits.

**Why it matters:** Show research rigor, transparent replication, reproducibility and honest reporting of differences from reference results.

## 2. Scope and dataset

[Fashion-MNIST dataset/benchmark](https://github.com/zalandoresearch/fashion-mnist) and [Xiao, Rasul & Vollgraf (2017)](https://arxiv.org/abs/1708.07747). Confirm official source terms and cite dataset/paper. Use official train/test; reserve validation from train with fixed seed. Select one reference method with documented preprocessing/hyperparameters; if insufficient detail, label comparison approximate.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, scikit-learn, PyTorch (optional small CNN extension), torchvision, NumPy, pandas, matplotlib, MLflow, pytest.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Official dataset → fixed validation protocol → reference baseline → ablations → repeated runs → reproducibility report
```

**Baseline / model strategy:** Pick a documented classical benchmark configuration (e.g. logistic regression or random forest if settings can be recovered); compare same settings first. Then vary one factor at a time; CNN only as a clearly separate extension.

## 5. Evaluation and acceptance criteria

Test accuracy and macro-F1, class error matrix, variance across seeds, training time, gap vs documented reference when comparable. Distinguish exact reproduction, approximate replication and extensions.

**Completion gate:** Source and configuration traceable, validation separated, data and metric comparability stated, negative findings reported, no fabricated reference values.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Read paper/benchmark; record reference settings, dataset checksums and comparison criteria. |
| Week 2 | Implement documented reference configuration and repeat seeds; run controlled ablations. |
| Week 3 | Evaluate holdout, explain deviations, write concise research report with citations and reproducible configs. |

## 7. Final deliverables

Research question, paper notes, reference config, experiment scripts, ablation table, plots and reproducibility report.

Suggested implementation layout (adapt to scope):

```text
fashion-mnist-baseline-reproduction/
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

**Dependency:** Prior ML/deep-learning projects recommended, not mandatory.

**Stretch (only after MVP):** Add small CNN with fixed compute budget and a separate research question.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

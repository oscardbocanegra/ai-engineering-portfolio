# Project roadmap

This is a proposed sequence, not a claim of completed projects. Each entry will link to its implementation only after work begins.

| Stage | Project | Domain | Intended deliverable | Evaluation | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Intelligent Document AI | Computer vision | OCR and structured extraction pipeline | Field-level precision, recall, F1; extraction failure analysis | Planned |
| 1 | ATM Cash Demand Forecasting | Time series | Multi-horizon benchmark with replenishment decision simulation | MAE by horizon, baseline comparison, inventory trade-offs | Planned |
| 1 | Document RAG Assistant | Generative AI | Grounded document QA prototype with citations | Retrieval recall, answer faithfulness, refusal behavior | Planned |
| 2 | Financial Fraud Detection | Machine learning | Imbalanced classification pipeline | PR-AUC, recall at chosen false-positive rate | Planned |
| 2 | Customer Churn Prediction | Machine learning | Explainable classifier and batch inference | PR-AUC, calibration, threshold analysis | Planned |
| 2 | Hate Speech Classification | NLP | Independent public-dataset benchmark | Macro-F1, slice-level errors, confusion matrix | Planned |
| 2 | Retail Demand Forecasting | Time series | Multiple product-level time series benchmark | MAE, WAPE where defined, rolling-origin evaluation | Planned |
| 3 | PySpark Feature Pipeline | Data engineering | Reproducible transformation and quality pipeline | Data validation, reconciliation, execution time | Planned |
| 3 | Model Serving & Drift Monitoring | MLOps | Containerized API, automated tests, monitoring demo | Test results, latency benchmark, drift detection checks | Planned |
| 3 | Tool-Using AI Agent | Generative AI | Bounded agent with controlled tools and trace evaluation | Task success, tool-call accuracy, safety failures | Planned |
| 4 | Visual Quality Inspection | Computer vision | Image inspection baseline | Class-specific precision, recall, error analysis | Planned |
| 4 | Tabular Anomaly Detection | Machine learning | Unsupervised benchmark and threshold selection | PR-AUC if labels exist, false-positive analysis | Planned |
| 4 | Deep Autoencoder Anomaly Detection | Deep learning | Reconstruction-based baseline benchmark | Comparison with classical methods, threshold sensitivity | Planned |
| 5 | Inventory Replenishment Simulation | Reinforcement learning | Environment and policy comparison | Simulated reward, stockouts, costs versus heuristic | Planned |
| 5 | Open Research Baseline Reproduction | AI research | Reproduction report with ablations | Reported vs reproduced metric, variance and limitations | Planned |

## Development workflow

1. Define use case, acceptance criteria, and available public or synthetic data.
2. Establish a baseline and an appropriate validation split.
3. Develop and evaluate candidate models without leaking holdout data.
4. Package the project, document setup and test the reproducibility of results.
5. Add deployment or monitoring when justified.
6. Update status only after evidence is committed.

**Status legend:** Planned → In progress → Complete. A completed status means the project's documented acceptance criteria have been verified; it does not imply production readiness.

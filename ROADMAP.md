# AI engineering project roadmap

15 independent project plans across 10 domains, organized into five stages. Each project link opens the design brief. No project is marked complete until its acceptance criteria are verified.

**Planning assumption:** 6–8 hours per week alongside full-time work and graduate study; approximately 48 active weeks (288–384 hours). Week numbers are relative, not calendar commitments. Estimates cover a realistic MVP; pause or reduce scope during academic/work peaks. External access, hardware, and data licensing may affect estimates.

| Order | Stage | Project plan | Level | Relative weeks | Duration (weeks) | Status |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | [Intelligent Document AI](04-computer-vision/intelligent-document-ai/) | Advanced | 1–4 | 4 | Planned |
| 2 | 1 | [ATM Cash Demand Forecasting](06-time-series-forecasting/atm-cash-demand-forecasting/) | Advanced | 5–8 | 4 | Planned |
| 3 | 1 | [Document RAG Assistant](05-generative-ai/document-rag-assistant/) | Advanced | 9–12 | 4 | Planned |
| 4 | 2 | [Financial Fraud Detection](01-machine-learning/financial-fraud-detection/) | Intermediate-advanced | 13–15 | 3 | Planned |
| 5 | 2 | [Customer Churn Prediction](01-machine-learning/customer-churn-prediction/) | Intermediate | 16–17 | 2 | Planned |
| 6 | 2 | [Hate Speech Classification](03-natural-language-processing/hate-speech-classification/) | Intermediate-advanced | 18–20 | 3 | Planned |
| 7 | 2 | [Retail Demand Forecasting](06-time-series-forecasting/retail-demand-forecasting/) | Intermediate-advanced | 21–23 | 3 | Planned |
| 8 | 3 | [PySpark Feature Pipeline](09-data-engineering/pyspark-feature-pipeline/) | Intermediate-advanced | 24–26 | 3 | Planned |
| 9 | 3 | [Model Serving & Drift Monitoring](08-mlops/model-serving-drift-monitoring/) | Advanced | 27–29 | 3 | Planned |
| 10 | 3 | [Tool-Using AI Agent](05-generative-ai/tool-using-ai-agent/) | Advanced | 30–33 | 4 | Planned |
| 11 | 4 | [Visual Quality Inspection](04-computer-vision/visual-quality-inspection/) | Intermediate-advanced | 34–36 | 3 | Planned |
| 12 | 4 | [Tabular Anomaly Detection](01-machine-learning/tabular-anomaly-detection/) | Intermediate | 37–38 | 2 | Planned |
| 13 | 4 | [Deep Autoencoder Anomaly Detection](02-deep-learning/deep-autoencoder-anomaly-detection/) | Intermediate-advanced | 39–41 | 3 | Planned |
| 14 | 5 | [Inventory Replenishment Simulation](07-reinforcement-learning/inventory-replenishment-simulation/) | Advanced | 42–45 | 4 | Planned |
| 15 | 5 | [Open Research Baseline Reproduction: Fashion-MNIST](10-ai-research/fashion-mnist-baseline-reproduction/) | Advanced | 46–48 | 3 | Planned |

## Stage goals

| Stage | Purpose | Active weeks | Evidence |
| --- | --- | ---: | --- |
| 1 | Career-aligned flagship MVPs | 12 | Document extraction, forecasting and grounded RAG demos |
| 2 | Robust predictive modeling | 11 | Fraud, churn, NLP and retail modeling reports |
| 3 | Engineering and deployment | 10 | Spark features, model service/monitoring, controlled agent |
| 4 | Specialized model comparisons | 8 | Visual inspection and classical/deep anomaly benchmarks |
| 5 | Sequential decisions and research | 7 | Inventory simulation and baseline replication report |

## Connections between projects

```mermaid
flowchart TD
  A[ATM cash forecasting] -. domain concepts .-> B[Inventory simulation]
  C[Financial fraud detection] --> D[Serving and monitoring]
  E[Retail forecasting] --> F[PySpark feature pipeline]
  G[Document RAG] -. optional retrieval tool .-> H[Tool-using AI agent]
  I[Tabular anomaly detection] --> J[Deep autoencoder benchmark]
  K[ML and deep learning foundations] -. recommended .-> L[Fashion-MNIST reproduction]
```

A dependency can use a clearly labeled synthetic fallback to keep the MVP independently runnable. No private or corporate artifacts are shared.

## Working method

See the [project planning guide](docs/PROJECT_PLANNING.md), [project template](templates/project/README.md) and [engineering standards](docs/ENGINEERING_STANDARDS.md). Work on one main implementation at a time. Preserve frozen evaluation splits and store only authorized source references. Record actual results, even negative results, before moving a project to Complete.

**Status:** Planned → In progress → Complete. All 15 projects are currently Planned. These estimates are proposals, not deadlines or success guarantees.

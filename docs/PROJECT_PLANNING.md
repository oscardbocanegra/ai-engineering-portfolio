# Project planning and delivery guide

## Purpose

Develop a technical portfolio that demonstrates job-relevant AI engineering, not a collection of disconnected training notebooks. Every project has a business/research question, a baseline, an explicit evaluation protocol and a reproducible deliverable.

## Workload and order

- Start with three flagship MVPs: Intelligent Document AI, ATM Cash Demand Forecasting and Document RAG Assistant.
- Suggested workload: 6–8 hours/week (estimate only). The 48-week sequence is relative; take breaks during work/graduate deadlines.
- One primary project in progress at a time. If a task exceeds its timebox, reduce scope to the minimum evaluation-ready deliverable; defer stretch features.
- Each week ends with evidence: validated data/schema, baseline, comparison, tests, or release-ready documentation.

## Standard architecture and technology choices

| Layer | Default choice | When to adapt |
| --- | --- | --- |
| Language/environment | Python, project-local dependencies and locked versions | Select a compatible Python release after checking required libraries |
| Exploration | Jupyter, pandas, matplotlib | Use PySpark for scalability experiments |
| Classical modeling | scikit-learn; gradient boosting where justified | Start with a simple baseline; validate more complex alternatives |
| Deep learning / NLP | PyTorch, Transformers | CPU-small baseline first; GPU only if needed |
| GenAI | Local or provider-agnostic LLM adapter, typed data contracts | Paid APIs/cloud only with a defined budget and approved data handling |
| Validation | pytest, frozen split IDs, seeded configurations | Add rolling time splits, group splits or official benchmarks as appropriate |
| Experiment tracking | Local files or MLflow | Add tracking infrastructure only when useful |
| Serving | FastAPI/Pydantic, Docker | Only where the use case benefits from an inference service |
| Automation | GitHub Actions | Basic smoke and fixture tests; no secrets or paid deploys by default |

Technology names indicate proposed tools, not evidence of completed implementations.

## Definition of an MVP

1. A documented problem, permitted data and a frozen evaluation protocol.
2. At least one meaningful baseline and a reproducible candidate comparison.
3. Modular source, setup/run instructions, minimal tests of critical behavior.
4. Measured results, error analysis and limitations.
5. A visible deliverable: report, demo, model inference API or research note as appropriate to the problem.

See [engineering standards](ENGINEERING_STANDARDS.md) for the full completion checklist.

## Data and cost rules

- Public availability is not the same as permission. Confirm dataset/model/library terms before use, record provenance and cite the authors; avoid redistributing raw datasets.
- Use original synthetic samples when legal, privacy, access or licensing conditions are unclear. Distinguish synthetic from real benchmark results.
- Do not add employer source code, customer data, production schemas, proprietary forms, credentials or restricted academic submissions.
- Start CPU/local-first, with small experiments. Optional hardware/cloud usage requires a separate implementation decision.
- Train/validation/test or rolling-origin splits must fit the problem; never tune on a final holdout.

## Status and Git workflow

- Planned: design brief is present; no implemented metrics.
- In progress: branch or implementation commits exist. Track milestones in the project README.
- Complete: all critical acceptance criteria are verified; README contains actual reproducible commands and results.
- Commit small, meaningful changes. Suggested format: `feat(document-ai): add synthetic document generator` or `test(fraud): verify preprocessing leakage guards`.
- Do not mark a project complete solely for having code or a notebook. Link reports and test evidence and document limitations.

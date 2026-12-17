# Project template

Copy this structure into the appropriate domain directory for a new project. Adapt it to the project; unnecessary folders can be omitted.

```text
project-name/
├── README.md
├── data/
│   └── README.md
├── notebooks/
├── src/
├── tests/
├── configs/
├── reports/
├── requirements.txt
└── Dockerfile          # optional, when relevant
```

## README outline

### Problem and objectives
Describe the problem, intended users, constraints, success criteria, and scope.

### Data
Document dataset provenance, usage terms, schema, acquisition and preprocessing.

### Methodology
Explain the baseline, features or architecture, validation protocol, and why the chosen metrics are appropriate.

### Results and error analysis
Provide measured results, comparison against the baseline, limitations, and failure cases. Until experiments are complete, use **not evaluated**.

### Reproducibility
Specify Python/environment versions, install commands, data preparation, training, evaluation, and tests. Include inference commands when applicable.

### Architecture and deployment
Document components, dependencies, monitoring considerations, and trade-offs if relevant.

### Next steps
List realistic improvements and open questions.

See [engineering standards](../../docs/ENGINEERING_STANDARDS.md) before marking a project complete.

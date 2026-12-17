# Hate Speech Classification
 
> **Status: Planned** · Stage 2 · Intermediate-advanced · Estimated 3 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Compare classical text features with a compact pretrained transformer for English-language hate speech classification; analyze ambiguity and errors.

**Why it matters:** Demonstrate NLP, transfer learning and responsible moderation evaluation as an independent project, separate from UNIR submissions.

## 2. Scope and dataset

[TweetEval hate subset](https://github.com/cardiffnlp/tweeteval) with supplied train/validation/test splits; verify source and platform terms before acquisition or redistribution. Retain only needed text locally; no public examples of abusive messages or handles. Check duplicates across splits and document any de-duplication; preserve official split for benchmark comparability when possible.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, scikit-learn, Hugging Face Transformers/Datasets, PyTorch, pandas, evaluate, pytest; CPU baseline, optional GPU fine-tuning.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Text and labels → normalization/tokenization → TF-IDF baseline and transformer → predicted label/confidence → evaluation/report
```

**Baseline / model strategy:** TF-IDF with logistic regression or linear SVM; compare compact RoBERTa/DistilBERT-family checkpoint with verified compatible license.

## 5. Evaluation and acceptance criteria

Macro-F1, class precision/recall, confusion matrix, errors on anonymized/aggregated slices (negation, ambiguity, length). Compare fixed split and same label mapping. Report domain/linguistic bias and need for human moderation review.

**Completion gate:** Official or explicitly documented splits, measured macro-F1 and class errors, no unsupported claim of fair/fully automated moderation.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Review source/label policy; set splits, tokenizer and baseline. |
| Week 2 | Fine-tune a compact transformer with validation-selected hyperparameters and seeded runs. |
| Week 3 | Evaluate holdout, aggregate failure analysis, model card and reproducible inference/test fixtures. |

## 7. Final deliverables

EDA with aggregate stats, baseline and transformer pipeline, benchmark table, model card, synthetic-safe example inputs and tests.

Suggested implementation layout (adapt to scope):

```text
hate-speech-classification/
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

**Dependency:** None.

**Stretch (only after MVP):** Add a separately licensed Spanish dataset; evaluate cross-language transfer only after independently defining labels.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

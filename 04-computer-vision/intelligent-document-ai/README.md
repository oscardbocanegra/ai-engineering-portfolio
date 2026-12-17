# Intelligent Document AI
 
> **Status: Planned** · Stage 1 · Advanced · Estimated 4 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Build a document intake service that classifies an uploaded invoice, application form or receipt and returns validated structured fields plus confidence/review flags.

**Why it matters:** Reduce manual document triage and transcription while measuring which document conditions require human review.

## 2. Scope and dataset

Create original synthetic templates with Faker, ReportLab and Pillow; render multiple layouts, languages (start with Spanish), scan noise and rotation. Store labels separately as JSON with document class, field spans/values and template IDs. No identity documents, employer forms or customer data. Split by template family, not by generated page; hold out unseen layouts. Optional external dataset only after provenance and usage rights are checked.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, Pillow, OpenCV, Tesseract OCR, pandas, scikit-learn, Pydantic, FastAPI, pytest, Docker; stretch: LayoutLM-family model or locally runnable document transformer using a compatible license and hardware.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
PDF/image → preprocessing → OCR → document classifier → field extraction → schema validation → confidence/review flag → JSON API
```

**Baseline / model strategy:** OCR plus TF-IDF/logistic regression for document class and regex/template rules for fields; compare with layout-aware/learned extraction only after establishing baseline.

## 5. Evaluation and acceptance criteria

Macro-F1 for class labels; exact match and normalized field-level precision/recall/F1; invalid JSON rate; review coverage vs error; p50/p95 latency. Report per class, field, and noise/layout slice. Confidence thresholds selected on validation only.

**Completion gate:** Held-out template evaluation, no personal data, valid structured response for supported fixtures, controlled response for unsupported/corrupt input, documented baseline comparison and measured latency.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Define 3 original document types, fields, generator and group split; add schema fixtures. |
| Week 2 | Implement preprocessing, OCR and baseline class/field extraction; log failure cases. |
| Week 3 | Improve extraction, evaluate unseen templates and calibrate review thresholds; document limitations. |
| Week 4 | Expose POST /extract, add validation tests and Docker demo; publish reproducible pipeline and example synthetic results. |

## 7. Final deliverables

Synthetic generator and manifest, modular OCR/extraction pipeline, annotated EDA, evaluation report, JSON schema, FastAPI demo, Dockerfile and test suite.

Suggested implementation layout (adapt to scope):

```text
intelligent-document-ai/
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

**Stretch (only after MVP):** Compare a locally runnable layout-aware transformer; add optional cloud OCR adapter only if cost and data sharing are approved.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

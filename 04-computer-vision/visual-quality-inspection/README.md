# Visual Quality Inspection
 
> **Status: Planned** · Stage 4 · Intermediate-advanced · Estimated 3 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Detect defects on industrial-style product images and identify suspicious regions for human inspection.

**Why it matters:** Show computer vision preprocessing, anomaly localization, evaluation in realistic shifts and visual explanation.

## 2. Scope and dataset

Start with self-rendered product shapes/textures and synthetic defects with masks; separate render families between train/test. Optional [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) only if licensed use is appropriate (CC BY-NC-SA 4.0; non-commercial restriction), no redistribution. Report synthetic and real benchmark separately; synthetic performance does not imply industrial readiness.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, OpenCV, Pillow, PyTorch, torchvision, scikit-learn, matplotlib, pytest; optional pretrained compatible embedding backbone.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Image → resize/normalize → feature or reconstruction model → anomaly score/map → validation-selected threshold → overlay/report
```

**Baseline / model strategy:** Handcrafted texture/edge features and distance threshold; compare pretrained patch embeddings with nearest-neighbor scores or small autoencoder.

## 5. Evaluation and acceptance criteria

Image-level AUROC, PR-AUC, defect recall at fixed false-positive rate; pixel-level metrics if masks available, false rejects and per-defect slices. Keep held-out product families separate.

**Completion gate:** Held-out visual comparisons, threshold justified, false positives/negatives shown using permitted images, no extrapolation to production quality control.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Generate dataset/masks and design split; implement classical baseline. |
| Week 2 | Train/fit learned detector; choose threshold on validation; produce heatmaps. |
| Week 3 | Evaluate held-out and shift scenarios; create visual demo, latency report and tests. |

## 7. Final deliverables

Image generator/manifest, training script, score maps/overlays, metric report, local inspection CLI/demo and tests.

Suggested implementation layout (adapt to scope):

```text
visual-quality-inspection/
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

**Stretch (only after MVP):** Use a licensed real benchmark and segmentation model when appropriate.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

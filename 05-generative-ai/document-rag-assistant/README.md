# Document RAG Assistant
 
> **Status: Planned** · Stage 1 · Advanced · Estimated 4 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Build a question-answering assistant over a curated document collection that provides source passages, page references, and abstains when evidence is insufficient.

**Why it matters:** Demonstrate retrieval and grounded generation, not generic chatbot prompting.

## 2. Scope and dataset

Author 20–30 synthetic product/policy manuals or use explicitly licensed public documentation with attribution. Create a versioned evaluation set of answerable, unanswerable, conflicting and prompt-injection questions; annotate relevant chunks and evidence. Hold out evaluation questions before tuning. Treat retrieved text as untrusted data.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, PyMuPDF (check license for chosen distribution), Sentence Transformers, FAISS, BM25 (rank-bm25), FastAPI, Pydantic, pytest; local LLM through Ollama or a configurable hosted adapter (optional budget/consent).

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
Document ingestion → parsing and chunking → embedding/BM25 index → retrieval/rerank → context assembly → LLM → cited answer or abstention
```

**Baseline / model strategy:** BM25 and extractive/no-generation retrieval baseline; compare dense and hybrid retrieval with same corpus. Add generation after retrieval quality is understood.

## 5. Evaluation and acceptance criteria

Recall@k, MRR, evidence citation correctness, grounded-answer accuracy by human-labeled sample, abstention precision/recall, p95 latency; track cost/tokens only for hosted models. Include retrieval prompt-injection and conflicting evidence tests.

**Completion gate:** Citations resolve to ingested passages, unsupported questions produce abstention rather than fabricated citations, compare retrieval baselines and document failures; reproducible offline retrieval.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Build corpus, document metadata, chunk IDs and frozen evaluation questions. |
| Week 2 | Implement BM25 and dense retrieval; benchmark recall and ranking, check only allowed sources. |
| Week 3 | Implement bounded answer generation and citation verification/abstention; evaluate groundedness. |
| Week 4 | Expose API and simple chat/demo, record failure cases, test no-evidence and injected-text scenarios. |

## 7. Final deliverables

Corpus manifest/rights, index builder, retrieval benchmark, answer API, evaluation dataset and report, demo screenshots or local app.

Suggested implementation layout (adapt to scope):

```text
document-rag-assistant/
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

**Dependency:** None; shares retrieval components with tool-using agent only after both are independently tested.

**Stretch (only after MVP):** Reranking, multilingual query support, hybrid fusion and streamed UI.

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

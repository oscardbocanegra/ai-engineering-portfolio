# Tool-Using AI Agent
 
> **Status: Planned** · Stage 3 · Advanced · Estimated 4 weeks (6–8 hours/week). This is a design brief, not an implemented or evaluated project.

[Portfolio roadmap](../../ROADMAP.md) · [Engineering standards](../../docs/ENGINEERING_STANDARDS.md) · [Planning guide](../../docs/PROJECT_PLANNING.md)

## 1. Problem and project idea

Design a bounded analyst assistant that answers synthetic business queries by invoking a small registry of safe, read-only calculation and retrieval tools.

**Why it matters:** Demonstrate agent state, tool validation, traceability, evaluation and guardrails rather than unrestricted automation.

## 2. Scope and dataset

Original synthetic business records and documents; create task cases with expected tool calls/results, including ambiguous, invalid and injected inputs. No access to emails, accounts, transaction execution or employer systems. Separate development and held-out scenario sets.

Before training: verify source/license, record citation and version/checksum where feasible, define schema and acquisition instructions, and keep raw data and model artifacts out of Git. If data rights or access cannot be confirmed, use the documented synthetic alternative; do not claim synthetic results represent real-world performance.

## 3. Technology stack

Python, LangGraph or small explicit state machine, Pydantic, FastAPI, pytest, local LLM adapter (Ollama option) or configurable hosted adapter only with approval; JSON trace logs.

Pin compatible dependency versions after implementation; expensive infrastructure and paid API calls are not prerequisites for the MVP.

## 4. Proposed architecture

```text
User request → intent/router → typed tool request and policy check → read-only tool → result validator → answer or clarification → structured trace
```

**Baseline / model strategy:** Deterministic intent rules plus tools for constrained cases; compare LLM router with same registry and evaluation cases. Use hard iteration and timeout bounds.

## 5. Evaluation and acceptance criteria

Task success vs expected outputs, tool-selection accuracy, argument validity, numerical correctness, abstention/clarification accuracy, unsafe attempt rejection, latency and steps per task.

**Completion gate:** No external writes available; blocked invalid/unauthorized tool calls, explicit time/iteration caps, measured held-out task results and verified calculations.

All metrics are planned, not achieved. Record baseline, holdout configuration, measurement hardware where relevant, and limitations; report results as measured, even if the advanced method underperforms.

## 6. Milestones

| Timebox | Deliverable |
| --- | --- |
| Week 1 | Specify 3–4 read-only tools, typed schemas, permission boundaries and held-out tasks. |
| Week 2 | Build deterministic router and tests; implement agent state machine and error handling. |
| Week 3 | Add model-based routing, eval harness, failure cases including prompt injection and invalid tool args. |
| Week 4 | Package local API/demo, trace viewer and quantitative report; document limits and tools. |

## 7. Final deliverables

Tool contracts, orchestrator, synthetic data, evaluation harness, trace logs (sanitized), demo and tests.

Suggested implementation layout (adapt to scope):

```text
tool-using-ai-agent/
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

**Dependency:** Document RAG Assistant recommended; optional for MVP.

**Stretch (only after MVP):** Add retrieval tool from RAG project, local model comparison, human approval mock for hypothetical writes (no real transactions).

## Progress checklist

- [ ] Confirm problem, data rights and evaluation protocol.
- [ ] Create reproducible baseline and test fixtures.
- [ ] Implement and evaluate candidate solution.
- [ ] Record actual results, failures and limitations.
- [ ] Validate run commands and publish final deliverables.

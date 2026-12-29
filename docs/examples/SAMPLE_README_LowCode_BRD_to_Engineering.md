> **📘 Illustrative example (Low-Code program, built in Python).** This sample shows the expected level of detail for a completed README. The names, links and numbers are made up. Write your own README about your own project, and don't copy this content.

---

# BRD2Eng: Multi-Agent BRD-to-Engineering System

> Turns a business requirements document (BRD) into an engineering plan, schedule, architecture, PoC scope and tech-stack options, each grounded in org knowledge, reviewed by a Critic and given a quality badge.

| Item | Details |
|---|---|
| **Program** | Low-Code |
| **Capstone project** | Capstone 1: Multi-Agent BRD-to-Engineering System |
| **Learner** | Alex Kim · Cohort 4 |
| **Build approach** | Python (LangGraph) + Streamlit |
| **Live application** | https://huggingface.co/spaces/alexkim/brd2eng *(example)* |
| **Demo video** | https://youtu.be/example *(example)* |
| **Architecture docs** | `docs/ARCHITECTURE.md` |
| **Slide deck / PRFAQ** | `docs/low-code-program/PRFAQ.md` |

---

## 1. Project Overview

An engineering manager uploads a BRD. An Orchestrator parses it and sends sections to two groups of agents: Planning (Engineering Plan Generator, Schedule Estimator) and Design (Solution Architect, PoC Planner, Tech Stack Recommender). Each agent retrieves context from a knowledge base of past BRDs, templates, patterns and standards, and returns validated JSON with citations. A Critic scores every artifact on groundedness, completeness, consistency and actionability, sends it back for up to two revisions, and assigns a Green, Amber or Red badge before the EM approves and exports.

### Capabilities

| Capability | Type | Status |
|---|---|---|
| BRD parsing and section classification | Core | ✅ Working |
| Plan, schedule, architecture, PoC and tech-stack generation (6 agents + Critic) | Core | ✅ Working |
| Critic revision loop with quality badges | Core | ✅ Working |
| Markdown and Jira-CSV export | Core | ✅ Working |
| MCP server for knowledge retrieval | Stretch | ✅ Working |

---

## 2. Problem Statement

**User:** An engineering manager who turns 2–4 BRDs a month into technical plans.

**Problem:** Translating a BRD takes days, scoping varies by team, and plans drift from the business intent.

**Biggest risk:** Inventing requirements that aren't in the BRD, or a schedule that contradicts the architecture's complexity.

**Our approach:** Hub-and-spoke agents grounded in org knowledge, with a Critic that checks every artifact and cross-checks them against each other.

**Scope:** Text and Markdown BRDs. No live Jira writes; export produces an import-ready CSV.

---

## 3. Architecture at a Glance

```mermaid
flowchart LR
    U[Engineering manager uploads BRD] --> V[Input validation]
    V --> O{Orchestrator}
    O --> P1[Plan Generator]
    O --> P2[Schedule Estimator]
    O --> D1[Solution Architect]
    O --> D2[PoC Planner]
    O --> D3[Tech Stack Recommender]
    P1 & P2 & D1 & D2 & D3 <-->|retrieve| KB[(Chroma knowledge base)]
    P1 & P2 & D1 & D2 & D3 --> C{Critic}
    C -->|below threshold, max 2| O
    C -->|badge| H[Manager approval] --> X[Export: Markdown / Jira CSV]
```

**Orchestration pattern:** Hub-and-spoke, because one BRD needs several independent specialists whose outputs must be gathered and cross-checked in one place.

---

## 4. Technology Stack

| Category | Technology | Purpose in this project | Why this choice |
|---|---|---|---|
| Workflow / orchestration | LangGraph | Orchestrator graph, state, retries and revision loop | Explicit state and conditional edges for the Critic loop |
| LLM (main) | gpt-4o-mini | Parsing, PoC Planner, Schedule Estimator | Low cost for structured extraction |
| LLM (complex tasks / judge) | gpt-4o | Plan Generator, Solution Architect, Critic | Stronger reasoning where quality matters most |
| Embeddings | text-embedding-3-small | Embeds KB chunks | Good quality at low cost for ~400 chunks |
| Vector database | Chroma | Stores chunks with metadata filters | Local, free, supports metadata filtering |
| Validation | Pydantic + JSON Schema | Validates every agent output at handoff | Clear errors that feed retry prompts |
| Observability | Langfuse | Per-agent tokens, cost, latency and Critic scores | Shows the full revision history per run |
| UI | Streamlit | Upload, artifacts, badges, approval | Fast to build; easy to host |
| Deployment | Hugging Face Spaces | Hosts the live app | Free tier with secrets support |

---

## 5. Repository Structure

```
.
├── src/
│   ├── agents/          # 7 agent modules
│   ├── orchestration/   # LangGraph graph and state
│   ├── rag/             # ingest.py, retriever.py
│   ├── guardrails/      # input checks, scope-creep check, log hashing
│   ├── evaluation/      # rule checks, LLM judge, badges
│   └── ui/app.py
├── schemas/             # 7 output contracts
├── prompts/             # 7 system prompts
├── knowledge_base/      # past_brds/, templates/, patterns/, timelines/, standards/, decisions/
├── evaluation/          # 5 BRDs + expected outputs, results_before.csv, results_after.csv
└── docs/
```

---

## 6. Setup Instructions

### 6B. Python build

```bash
git clone https://github.com/alexkim/brd2eng.git
cd brd2eng
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env              # add OPENAI_API_KEY and Langfuse keys
python -m src.rag.ingest          # builds the Chroma index from knowledge_base/
streamlit run src/ui/app.py
```

| Variable | Required | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | Yes | All agents |
| `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` | Yes | Tracing |
| `MAX_REVISIONS` | No | Critic loop cap (default 2) |

---

## 7. Usage Examples

**Example 1: Medium-complexity BRD**

> **Input:** `evaluation/brds/02_loyalty_program.md`
>
> **Output:** 4-phase plan, 14-week schedule, event-driven architecture and 3 stack options. All Green after 1 revision.

**Example 2: BRD with missing NFRs**

> **Input:** `evaluation/brds/04_missing_nfrs.md`
>
> **Output:** The Solution Architect flags "No latency or availability targets stated" instead of inventing them. Badge: Amber.

**Example 3: Malformed upload**

> **Input:** an image file renamed to `.md`
>
> **Output:** Rejected at input validation with a clear message. No agents run.

---

## 8. Deployment

- **Live URL:** https://huggingface.co/spaces/alexkim/brd2eng *(example)*
- **Platform:** Hugging Face Spaces (Streamlit)
- **How to test it:** upload any BRD from `evaluation/brds/`.

---

## 9. Evaluation Summary

| Metric | Result |
|---|---|
| Evaluation methods | Rule-based (schema, section coverage) + LLM-as-judge |
| Quality badges (5 BRDs) | 3 Green · 2 Amber · 0 Red |
| Groundedness, revision 0 → 2 | 61% → 82% of claims cited |
| Cross-agent contradictions, revision 0 → 2 | 4 → 0 |

---

## 10. Cost & Operations Summary

| Item | Value |
|---|---|
| Cost per BRD (incl. revisions) | $0.21 |
| Average end-to-end time | 3 min 40 s |
| Success criteria | 100% section coverage · actionability ≥ 4 / 5 · under 5 minutes |

---

## 11. Guardrails & Safety

- **Input validation:** file type, size and required BRD sections are checked before any agent runs.
- **Schema compliance:** each output is validated; one retry with the error, then Red badge.
- **Hallucination and scope creep:** the Critic flags claims without a citation and requirements not found in the BRD.
- **Confidentiality:** logs store hashes of BRD content, never the raw text.

---

## 12. Limitations & Next Steps

- Effort estimates rely on 8 synthetic timeline rows, so confidence is low for unfamiliar domains.
- Next: hybrid BM25 + vector retrieval, and a live Jira integration.

---

## 13. Submission Documents

| Document | Link |
|---|---|
| Architecture, contracts, RAG, guardrails, decisions | `docs/ARCHITECTURE.md` |
| Evaluation report | `docs/EVALUATION.md` |
| Operationalization plan | `docs/COST_AND_OPERATIONS.md` |
| PRFAQ | `docs/low-code-program/PRFAQ.md` |
| Demo video | https://youtu.be/example *(example)* |

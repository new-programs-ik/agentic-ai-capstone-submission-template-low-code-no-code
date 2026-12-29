<!--
  CAPSTONE README TEMPLATE (Deliverables 03 and 05)
  Applied Agentic AI, ASU x Thunderbird School of Global Management
  No-Code program and Low-Code program

  How to use this file:
  1. Replace README.md with this file:  mv README_TEMPLATE.md README.md
  2. Replace every [placeholder] in square brackets with your own content.
  3. Sections marked "No-Code program" or "Low-Code program" apply to that program only.
     Delete the ones that don't apply to you.
  4. Delete these guidance comments before you submit.
  5. Keep every section heading. Evaluators use them to find each
     deliverable. If a section doesn't apply, write "Not applicable"
     and one line explaining why.
  6. Filled-in examples are in docs/examples/.
-->

# [Project Name]

> [One sentence: what your system does and who it is for.]

| Item | Details |
|---|---|
| **Program** | [No-Code / Low-Code] |
| **Capstone project** | [e.g., SalesGenie / Multi-Agent BRD-to-Engineering System / BYOP: name] |
| **Learner** | [Your full name] · [Cohort] |
| **Build approach** | [n8n / Langflow / Python (LangGraph, LangChain, CrewAI…)] |
| **Live application** | [https://your-deployed-app-url] |
| **Demo video** | [https://link-to-demo-video] |
| **Architecture docs** | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| **Slide deck / PRFAQ** | [presentation/your-file.pdf] |

---

## 1. Project Overview

<!-- 3–5 sentences. What did you build, what can it do, and what makes it
     agentic (multiple agents, tools, routing, retrieval, evaluation)? -->

[Overview]

### Capabilities

<!-- No-Code program: list your 3 core capabilities and at least 1 extended capability.
     Low-Code program: list the main flows your agents deliver. -->

| Capability | Type | Status |
|---|---|---|
| [e.g., Lead Qualification] | Core | ✅ Working |
| [e.g., Product Recommendations] | Core | ✅ Working |
| [e.g., Weekly Sales Insights] | Core | ✅ Working |
| [e.g., Automated Follow-Up Drafting] | Extended | ✅ Working |

---

## 2. Problem Statement

<!-- Who has the problem, what it costs them today, and what goes wrong
     if the AI gets it wrong. Use your own words. -->

**User:** [Role and daily workflow, e.g., "A sales rep who reads 50+ inquiry emails a day"]

**Problem:** [The top tasks that waste time or cause errors today]

**Biggest risk:** [What harm a wrong output could cause, e.g., "recommending a product not in the catalog"]

**Our approach:** [How your multi-agent system solves it, in 2–3 sentences]

**Scope:** [What is in scope, and what you deliberately left out]

---

## 3. Architecture at a Glance

<!-- Keep a simple diagram here. The full diagram, agent roles, orchestration,
     workflows and output contracts go in docs/ARCHITECTURE.md (Deliverable 04).
     GitHub renders Mermaid diagrams automatically. You can also embed an image:
     ![Architecture](docs/images/architecture.png) -->

```mermaid
flowchart LR
    T[Trigger: chat / form / file / schedule] --> O[Orchestrator]
    O --> A1[Agent 1]
    O --> A2[Agent 2]
    O --> A3[Agent 3]
    A1 --> D1[(Data / knowledge base)]
    A2 --> D2[External API]
    A1 & A2 & A3 --> C[Critic / evaluator]
    C --> OUT[Output to user]
```

**Orchestration pattern:** [Sequential pipeline / Router / Hierarchical / Hub-and-spoke / Message graph], because [one-sentence reason based on your inputs].

Full details: **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)**

---

## 4. Technology Stack

<!-- Deliverable 05. List EVERY framework, LLM, API and database you use.
     "Purpose" = what it does in YOUR system. "Why" = why you chose it over
     alternatives. The rubrics reward rationale ("I chose X because…"),
     not just a list of tools. Delete rows you don't use. -->

| Category | Technology | Purpose in this project | Why this choice |
|---|---|---|---|
| Workflow / orchestration | [e.g., n8n / Langflow / LangGraph] | [e.g., Runs the agent pipeline and routes requests] | [e.g., Used it in class; native Gmail nodes] |
| LLM (main) | [e.g., gpt-4o-mini] | [e.g., Extraction and drafting agents] | [e.g., Cheap and fast enough for high volume] |
| LLM (complex tasks / judge) | [e.g., gpt-4o / Claude] | [e.g., Critic agent and PRD generation] | [e.g., Better reasoning where quality matters] |
| Embeddings | [e.g., text-embedding-3-small / all-MiniLM-L6-v2] | [e.g., Embeds knowledge-base chunks] | [e.g., Cost vs quality trade-off] |
| Vector database | [e.g., Chroma / FAISS / Pinecone / Qdrant] | [e.g., Stores and searches KB chunks] | [ ] |
| Data storage | [e.g., Google Sheets / CSV / SQLite / Postgres] | [e.g., CRM log, run history] | [ ] |
| APIs & integrations | [e.g., Google Calendar, Gmail, Trello, Jira] | [e.g., Reads events, creates meetings] | [ ] |
| Observability | [e.g., Langfuse / LangWatch / LangSmith] | [e.g., Traces each agent: tokens, cost, latency] | [ ] |
| Evaluation | [e.g., LLM-as-judge + rule checks / Ragas] | [e.g., Scores groundedness and completeness] | [ ] |
| UI / dashboard | [e.g., n8n Chat / Langflow Playground / Streamlit] | [e.g., Where users interact with the system] | [ ] |
| Deployment | [e.g., n8n Cloud / Hugging Face Spaces / Streamlit Cloud] | [e.g., Hosts the live app for evaluators] | [ ] |

---

## 5. Repository Structure

<!-- Update this tree to match your repo. Remove folders you don't use. -->

```
.
├── workflows/          # [e.g., salesgenie_main.json – n8n export]
├── src/                # [Python build only]
├── prompts/            # [One .md file per agent]
├── schemas/            # [JSON output contracts]
├── knowledge_base/     # [RAG source documents]
├── data/               # [Sample inputs]
├── evaluation/         # [Test inputs and results]
├── presentation/       # [Slide deck / PRFAQ]
├── docs/               # [Architecture, deployment, evaluation, cost & operations]
├── .env.example
└── README.md
```

---

## 6. Setup Instructions

<!-- A reviewer should be able to rebuild your system by following ONLY this
     section. Keep the option you used (6A or 6B) and delete the other. -->

### 6A. Workflow build (n8n / Langflow)

**Prerequisites**
- [n8n Cloud account / self-hosted n8n version x.y] or [Langflow version x.y]
- API keys or OAuth credentials for: [list services]

**Steps**
1. Clone this repository.
2. In [n8n: *Workflows → Import from File* / Langflow: *Import*], import each file in `workflows/`:
   - `[workflow-name].json`: [what it does]
3. Create these credentials in [n8n/Langflow] and attach them to the nodes listed:

   | Credential | Used by node(s) | Notes |
   |---|---|---|
   | [OpenAI API] | [Qualifier Agent, Drafter Agent] | [ ] |
   | [Google OAuth2] | [Gmail, Google Calendar] | [Scopes needed] |

4. Load the sample data: [e.g., upload `data/product_catalog.csv` to Google Sheets and set its ID in the "Read Catalog" node].
5. (If you use RAG) Build the knowledge base: [steps].
6. Connect observability: [e.g., set `LANGFUSE_*` variables in Langflow / enable n8n's Langfuse integration].
7. Activate the workflow and open [chat URL / form URL / Playground].

### 6B. Python build

**Prerequisites:** Python [3.11 / 3.12], API keys for [list services].

```bash
git clone https://github.com/[your-username]/[your-repo].git
cd [your-repo]
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # then add your own keys
python -m src.rag.ingest         # build the knowledge base (if used)
[command to start the app, e.g., streamlit run src/ui/app.py]
```

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | [Yes] | [LLM calls] |
| `[OTHER_KEY]` | [Yes/No] | [ ] |

> ⚠️ Never commit `.env`, API keys, OAuth client secrets or tokens. Only `.env.example` goes in the repo.

---

## 7. Usage Examples

<!-- Show 3–5 real interactions covering different capabilities, including one
     vague or edge-case input. Save screenshots in docs/images/ and embed them:
     ![Chat screen](docs/images/in-action-1.png) -->

**Example 1: [Capability]**

> **Input:** [What the user sent]
>
> **Output:** [Summary of the response and which agent produced it]

**Example 2: [Capability]**

> **Input:** [ ]
>
> **Output:** [ ]

**Example 3: Vague or edge-case input**

> **Input:** [e.g., "Need furniture. Thanks."]
>
> **Output:** [How the system asked for clarification instead of inventing details]

---

## 8. Deployment

<!-- Deliverable 02. Where the app runs and how evaluators open it. -->

- **Live URL:** [https://your-deployed-app-url]
- **Platform:** [e.g., n8n Cloud chat trigger / Langflow shareable Playground / Hugging Face Spaces]
- **How to test it:** [Sample inputs, files or credentials evaluators need]
- **Details:** [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)

---

## 9. Evaluation Summary

<!-- Headline numbers only. Full details go in docs/EVALUATION.md. -->

| Metric | Result |
|---|---|
| [No-Code: Baseline test inputs passed] | [e.g., 11 / 12] |
| [Low-Code: Evaluation methods used] | [e.g., Rule-based + LLM-as-judge] |
| [Hallucinations found → fixed] | [e.g., 3 → 0 after prompt guardrails] |
| [Low-Code: Quality badges] | [e.g., 4 Green · 1 Amber · 0 Red] |
| [Before → after improvement] | [e.g., Groundedness 62% → 84%] |

Full results: [docs/EVALUATION.md](docs/EVALUATION.md)

---

## 10. Cost & Operations Summary

| Item | Value |
|---|---|
| Cost per run | [e.g., $0.0006] |
| Cost per user per day | [e.g., $0.02] |
| Average latency per run | [e.g., 6.4 s] |
| Production metrics tracked | [e.g., classification accuracy, hallucination rate, time saved] |

Full details: [docs/COST_AND_OPERATIONS.md](docs/COST_AND_OPERATIONS.md)

---

## 11. Guardrails & Safety

<!-- How the system avoids or catches bad outputs. -->

- **Hallucination control:** [e.g., every agent prompt says "If X is not stated, return UNKNOWN"]
- **Grounding:** [e.g., recommendations come only from catalog rows; claims cite KB chunks]
- **Input validation:** [e.g., reject empty or malformed files]
- **Sensitive data:** [e.g., PII anonymized before analysis; only hashes logged]
- **Human-in-the-loop:** [e.g., user approves before an email is sent]

---

## 12. Limitations & Next Steps

- **Known limitations:** [Be honest. Evaluators value it.]
- **Next steps:** [What you would improve in the next 2 weeks]

---

## 13. Submission Documents

<!-- Link everything evaluators need. Delete the rows for the other program. -->

| Document | Link |
|---|---|
| Architecture & agent documentation | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| Evaluation results / report | [docs/EVALUATION.md](docs/EVALUATION.md) |
| Cost analysis & operations plan | [docs/COST_AND_OPERATIONS.md](docs/COST_AND_OPERATIONS.md) |
| **No-Code program:** Assignment answers (Q1–Q4) | [docs/no-code-program/ASSIGNMENT_ANSWERS.md](docs/no-code-program/ASSIGNMENT_ANSWERS.md) |
| **No-Code program:** Slide deck | [presentation/your-deck.pdf] |
| **Low-Code program:** PRFAQ (optional) | [docs/low-code-program/PRFAQ.md](docs/low-code-program/PRFAQ.md) |
| Demo video | [link] |

---

## 14. Acknowledgements

- Capstone problem statement provided by the Applied Agentic AI program (ASU × Thunderbird School of Global Management).
- [Datasets, libraries or references you used.]

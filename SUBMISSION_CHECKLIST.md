# Capstone Submission Checklist

**Applied Agentic AI · Arizona State University (ASU) × Thunderbird School of Global Management**
**No-Code program and Low-Code program**

Your capstone is complete only when **all 5 deliverables** below are in place. Tick every box before you submit.

---

## Eligibility

| ✅ Eligible | ❌ Not eligible |
|---|---|
| All 5 required deliverables are submitted, **and** the capstone is successfully completed by the cohort deadline or within the **14-day grace period**. | Any of the 5 deliverables is missing, **or** the capstone is not successfully completed, **or** it is submitted more than **14 calendar days** after the cohort deadline. |

---

## The 5 Required Deliverables

### 01 · GitHub repository: complete source code

- [ ] The repo is public, or private with the evaluator added as a collaborator.
- [ ] **Workflow build (n8n / Langflow):** every n8n / Langflow workflow is exported as JSON in `workflows/`, including sub-workflows.
- [ ] **Python build:** all source code is in `src/` and `requirements.txt` lists every dependency.
- [ ] One system prompt per agent is saved in `prompts/`.
- [ ] Sample data, test inputs and knowledge-base files needed to run the project are included.
- [ ] `.env.example` lists every environment variable, with placeholder values only.
- [ ] **No `.env`, API keys, OAuth client secrets or tokens are committed.** Search exported workflow JSON for keys pasted into HTTP or code nodes, and check your git history.
- [ ] No real personal or company data is committed. Use the provided or mock data.

### 02 · Working application deployment

- [ ] The app is deployed and evaluators can open it at a public URL (e.g., n8n public chat or form, hosted Langflow Playground, Streamlit or Gradio app).
- [ ] The workflow is active and doesn't depend on your laptop being on.
- [ ] The live URL is at the top of the README.
- [ ] All core flows work on the deployed version.
- [ ] Test inputs (and any test credentials) evaluators need are listed in the README.
- [ ] The app stays online until grading is complete.

### 03 · README: overview, problem statement and setup instructions

- [ ] Project overview, including capabilities (No-Code: 3 core + at least 1 extended).
- [ ] Problem statement: user, pain points and biggest risk.
- [ ] Setup instructions that let someone rebuild the system (import workflows or install code, credentials, data, run).
- [ ] Usage examples or screenshots, including one vague or edge-case input.
- [ ] Links to the live app, demo video and all submission documents.

### 04 · Agent architecture diagram & documentation

- [ ] A diagram showing the trigger, every agent, the orchestrator, tools/APIs, data stores and the output.
- [ ] Agent roles: each agent's single job, input, output, tools and model.
- [ ] Orchestration: the pattern used and **why** it fits your inputs.
- [ ] Workflows: at least 2–3 end-to-end flows, including one vague-input or failure flow.
- [ ] **Low-Code program:** output contracts (JSON schemas) and RAG design are documented.

### 05 · Technology stack table

- [ ] A table listing every platform, framework, LLM, API, database and observability tool.
- [ ] Each row states the **purpose** of that technology in *your* project and **why** you chose it.

---

## No-Code Program: Also Required by Your Problem Statement

### All No-Code projects

- [ ] 3 core capabilities working end to end, plus at least 1 extended capability.
- [ ] Observability tool (LangWatch or Langfuse) connected, with trace screenshots in `docs/images/`.
- [ ] **Every** baseline test input run and documented in `docs/EVALUATION.md` (Part A). BYOP: use your own test set.
- [ ] At least one evaluate → fix → re-evaluate loop documented.
- [ ] Cost analysis (cost per user per day) and 3+ production metrics in `docs/COST_AND_OPERATIONS.md`.
- [ ] Screenshots: workflow canvas, system in action and observability traces.
- [ ] Q1–Q4 answered in `docs/no-code-program/ASSIGNMENT_ANSWERS.md`, including the 1–2 page build writeup.

### By project

| Project | Pattern fit | Core capabilities | Baseline inputs | Also submit |
|---|---|---|---|---|
| **CalendarMate** | Router | Daily Briefing · Smart Scheduling · Email Summarization | 12 | Architecture diagram |
| **SalesGenie** | Sequential pipeline | Lead Qualification · Product Recommendations · Weekly Sales Insights | 11 | Architecture diagram · slide deck · 5-min demo video |
| **PRD Genie** | Sequential pipeline | Requirement Extraction · PRD Generation · Epic/User Story Breakdown | 12 | Architecture diagram · slide deck · 5-min demo video |
| **Mira** | Router | Project Plan Generation · Risk Assessment · Weekly Status Report | 12 | Architecture diagram |
| **BYOP** | Your choice, justified from your inputs | 3 core + at least 1 extended, defined in your approved proposal | Your own set of 10–12, including vague and edge cases | Architecture diagram · slide deck · demo video, as agreed with your instructor |

> The pattern column shows the suggested fit. You can choose another pattern if you justify it.
> **BYOP:** your approved project proposal takes the place of a problem statement. Get your problem, user, capabilities and success metrics agreed with your instructor before you build.
> The Capstone Project Playbook's checklist also lists a slide deck (problem, approach and outcomes) for every project, so plan to include one.

---

## Low-Code Program: Also Required by Your Problem Statement

### All Low-Code projects

- [ ] Every agent has one job and a structured output contract, validated at each handoff (`schemas/`).
- [ ] Orchestration pattern chosen, justified and diagrammed, with error and fallback handling.
- [ ] RAG pipeline working with a knowledge base you built (`knowledge_base/`), with chunking, metadata, embedding and retrieval choices explained.
- [ ] At least 2 evaluation methods (e.g., rule-based + LLM-as-judge) with results in `docs/EVALUATION.md` (Part B).
- [ ] Measurable improvement shown with a before/after comparison.
- [ ] Guardrails implemented and demonstrated.
- [ ] Success criteria, failure modes, pre-release gates and logging documented in `docs/COST_AND_OPERATIONS.md`.

### By project

| Project | Core requirements to double-check | Demo video |
|---|---|---|
| **1 · BRD-to-Engineering System** | 7 agents (Orchestrator, Plan Generator, Schedule Estimator, Solution Architect, PoC Planner, Tech Stack Recommender, Critic) · KB with 5+ source types · Critic revision loop (max 2 cycles) · Green/Amber/Red badges · improvement on 2+ metrics · guardrails for input, schema, hallucination, scope creep and confidentiality · export tool + one external integration | 7–10 min |
| **2 · Hiring Intelligence System** | 5 insight agents + Evaluation and Routing agents · shared output contract (recommendation, evidence, confidence_score, cost_of_insight, alternative) · RAG grounding at least 2 agents · golden dataset of 15–20 scenarios · routing decisions logged · before/after for 2+ optimization levers · dashboard with funnel metrics, insights, cost and latency | 5–10 min |
| **3 · Team Sentiment & Growth Feedback** | Survey → HITL approval → analysis → actions → tracking → iteration · at least 2 full cycles with measurable improvement · PII anonymization and anonymity safeguards · survey distribution + task tracker integrations · eval dataset of 15–20 scenarios · EM dashboard | 8–12 min |
| **BYOP** | Clear problem, user and success metrics · multi-agent design with one job per agent · grounded, structured outputs · evaluation with before/after evidence · usable interface | As agreed with your instructor |

### Low-Code Project 1 documentation package

| Required document | Where it lives |
|---|---|
| Architecture overview | `docs/ARCHITECTURE.md` §1–4 |
| Agent contract reference | `docs/ARCHITECTURE.md` §5 + `schemas/` |
| RAG design | `docs/ARCHITECTURE.md` §6 |
| Evaluation report | `docs/EVALUATION.md` Part B |
| Guardrails & safety | `docs/ARCHITECTURE.md` §7 |
| Operationalization plan | `docs/COST_AND_OPERATIONS.md` §3–4 |
| Decision justification | `docs/ARCHITECTURE.md` §8 |
| README with setup instructions | `README.md` |

---

## Final Check Before You Submit

- [ ] All 5 deliverables are ticked above.
- [ ] `README_TEMPLATE.md` has replaced `README.md` (`mv README_TEMPLATE.md README.md`).
- [ ] All `[placeholders]` are filled in and the template's guidance comments are removed.
- [ ] The `docs/examples/` folder and the docs for the other program are deleted.
- [ ] Demo video and slide deck / PRFAQ are linked (if your project requires them).
- [ ] Submitted before the cohort deadline or within the 14-day grace period.

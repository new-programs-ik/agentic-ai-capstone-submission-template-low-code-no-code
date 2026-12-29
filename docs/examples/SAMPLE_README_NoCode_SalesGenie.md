> **📘 Illustrative example (No-Code program, built in n8n).** This sample shows the expected level of detail for a completed README. The names, links and numbers are made up. Write your own README about your own project, and don't copy this content.

---

# SalesGenie: AI-Powered Sales Assistant

> A multi-agent assistant that reads furniture inquiry emails for Oak & Ember, qualifies each lead, recommends in-stock products from the catalog and drafts a reply.

| Item | Details |
|---|---|
| **Program** | No-Code |
| **Capstone project** | SalesGenie |
| **Learner** | Jane Doe · Cohort 4 |
| **Build approach** | n8n |
| **Live application** | https://janedoe.app.n8n.cloud/form/salesgenie *(example)* |
| **Demo video** | https://youtu.be/example *(example)* |
| **Architecture docs** | `docs/ARCHITECTURE.md` |
| **Slide deck** | `presentation/SalesGenie_Deck.pdf` |

---

## 1. Project Overview

SalesGenie turns a sales rep's inbox into a ranked, ready-to-answer queue. Each inquiry email runs through a four-agent sequential pipeline: the Ingestion agent extracts the lead's details, the Qualifier labels the lead Hot, Warm or Cold, the Recommender matches products from the catalog CSV, and the Drafter writes a reply for the rep to approve. A separate weekly workflow summarizes the CRM log.

### Capabilities

| Capability | Type | Status |
|---|---|---|
| Lead Qualification | Core | ✅ Working |
| Product Recommendations | Core | ✅ Working |
| Weekly Sales Insights | Core | ✅ Working |
| Automated Follow-Up Drafting | Extended | ✅ Working |

---

## 2. Problem Statement

**User:** A sales rep at Oak & Ember who reads 50+ inquiry emails a day.

**Problem:** Reps spend 2–3 hours a day reading emails, score leads inconsistently and match products from memory.

**Biggest risk:** Recommending a product that isn't in the catalog or is out of stock, or marking a vague email as a Hot lead.

**Our approach:** Every email follows the same steps, so a sequential pipeline extracts, qualifies, recommends and drafts. Each step is grounded in the email text and the catalog CSV.

**Scope:** Email and file input only. No live CRM writes; the CRM update goes to a Google Sheet.

---

## 3. Architecture at a Glance

```mermaid
flowchart LR
    F[Form: paste inquiry email] --> I[Ingestion Agent]
    I --> Q[Lead Qualifier Agent]
    Q --> R[Product Recommender Agent]
    R --> CAT[(product_catalog.csv)]
    R --> D[Follow-Up Drafter Agent]
    D --> H{Rep approves?}
    H -->|yes| OUT[Reply + CRM sheet row]
    W[Weekly schedule] --> S[Insights Agent] --> CRM[(CRM sheet)]
```

**Orchestration pattern:** Sequential pipeline, because every inquiry email needs the same steps in the same order.

---

## 4. Technology Stack

| Category | Technology | Purpose in this project | Why this choice |
|---|---|---|---|
| Workflow / orchestration | n8n Cloud | Runs the pipeline and weekly workflow | Used in class; built-in Form, Sheets and Gmail nodes |
| LLM (main) | gpt-4o-mini | Ingestion, Qualifier and Drafter agents | Cheap and fast for extraction and short drafts |
| LLM (complex tasks) | gpt-4o | Product Recommender | Better at matching needs to catalog rows with a rationale |
| Data storage | Google Sheets | Catalog copy and CRM log | Easy for reps to read; native n8n node |
| Observability | Langfuse | Traces tokens, cost and latency per agent | Set up in class; shows each agent's input and output |
| UI | n8n Form Trigger | Where evaluators paste an email | Public URL with no extra hosting |
| Deployment | n8n Cloud | Hosts the active workflows | Always on, unlike a local install |

---

## 5. Repository Structure

```
.
├── workflows/
│   ├── salesgenie_pipeline.json
│   └── salesgenie_weekly_insights.json
├── prompts/            # ingestion.md, qualifier.md, recommender.md, drafter.md, insights.md
├── data/               # product_catalog.csv, sample_inquiry_emails.txt, crm_export_sample.csv
├── evaluation/         # test_results.csv (T1–T11)
├── presentation/       # SalesGenie_Deck.pdf
└── docs/
```

---

## 6. Setup Instructions

### 6A. Workflow build (n8n)

1. Clone this repository.
2. In n8n, choose **Workflows → Import from File** and import both files in `workflows/`.
3. Create an **OpenAI** credential and attach it to the four agent nodes. Create a **Google Sheets** credential for "Read Catalog" and "Write CRM Row".
4. Upload `data/product_catalog.csv` to Google Sheets and paste its sheet ID into the "Read Catalog" node.
5. Add your Langfuse keys under n8n's Langfuse settings.
6. Activate both workflows and open the Form Trigger's production URL.

---

## 7. Usage Examples

**Example 1: Detailed inquiry (T3)**

> **Input:** "Looking for 10 ergonomic office chairs for our new office, budget $5000 total. Need them by end of month."
>
> **Output:** Hot lead. Recommends in-stock ergonomic chairs within $500 each, with catalog IDs, and drafts a reply that confirms the deadline.

**Example 2: Out-of-stock request (T10)**

> **Input:** "Do you have the Walnut Executive Desk in stock?"
>
> **Output:** Confirms it's out of stock and suggests the Oak Executive Desk in a Dark Walnut finish as an alternative.

**Example 3: Vague input (T2)**

> **Input:** "Hi, I need furniture."
>
> **Output:** Cold lead with budget and product set to UNKNOWN. The draft asks what room, budget and timeline the customer has.

---

## 8. Deployment

- **Live URL:** https://janedoe.app.n8n.cloud/form/salesgenie *(example)*
- **Platform:** n8n Cloud (Form Trigger)
- **How to test it:** paste any email from `data/sample_inquiry_emails.txt`.

---

## 9. Evaluation Summary

| Metric | Result |
|---|---|
| Baseline test inputs passed | 10 / 11 |
| Hallucinations found → fixed | 2 → 0 |
| Main fix | Recommender must quote a catalog `product_id` for every product it names |

---

## 10. Cost & Operations Summary

| Item | Value |
|---|---|
| Cost per lead | $0.0011 |
| Cost per rep per day (50 emails) | $0.055 |
| Production metrics | Classification accuracy · recommendation relevance · response time |

---

## 11. Guardrails & Safety

- **Hallucination control:** every prompt says to return UNKNOWN for anything not stated in the email.
- **Grounding:** the Recommender can only name products whose `product_id` appears in the catalog and is In Stock.
- **Human-in-the-loop:** the rep approves each draft before it's sent.

---

## 12. Limitations & Next Steps

- T5 (competitor comparison) still gives generic answers, because the catalog has no competitor data.
- Next: connect a live inbox and fine-tune the Qualifier on labelled emails.

---

## 13. Submission Documents

| Document | Link |
|---|---|
| Architecture & agent documentation | `docs/ARCHITECTURE.md` |
| Baseline test results | `docs/EVALUATION.md` |
| Cost analysis & metrics | `docs/COST_AND_OPERATIONS.md` |
| Assignment answers (Q1–Q4) | `docs/no-code-program/ASSIGNMENT_ANSWERS.md` |
| Slide deck | `presentation/SalesGenie_Deck.pdf` |
| Demo video | https://youtu.be/example *(example)* |

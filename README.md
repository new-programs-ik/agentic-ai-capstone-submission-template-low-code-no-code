# Applied Agentic AI (No-Code & Low-Code) Capstone Project Submission Template

**Applied Agentic AI · Arizona State University (ASU) × Thunderbird School of Global Management**

This repository is the starting point for your capstone submission in the **No-Code program** or the **Low-Code program**. It works whether you build in **n8n**, **Langflow** or **Python**, and it covers all **5 required deliverables**. Fill it in with your own project, then submit your repository link.

> In the **Pro-Code** program? Use the [Pro-Code submission template](https://github.com/new-programs-ik/Agentic-AI-Capstone-Project-Submission-Template) instead.

---

## The 5 Required Deliverables

| # | Deliverable | What evaluators look for | Where it goes in this template |
|---|---|---|---|
| 01 | **GitHub repository** | Complete source code for the capstone project | This whole repository. Workflow exports go in [`workflows/`](workflows/), code in [`src/`](src/) |
| 02 | **Working application deployment** | A working application that evaluators can access | Live URL at the top of your README, details in [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) |
| 03 | **README** | Project overview, problem statement and setup instructions | [`README_TEMPLATE.md`](README_TEMPLATE.md), which becomes your `README.md` |
| 04 | **Agent architecture diagram & documentation** | Diagram and explanation of agent roles, orchestration and workflows | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) |
| 05 | **Technology stack table** | Frameworks, LLMs, APIs, databases and the purpose of each | Section 4 of [`README_TEMPLATE.md`](README_TEMPLATE.md) |

### Eligibility

| ✅ Eligible | ❌ Not eligible |
|---|---|
| All 5 deliverables submitted **and** the capstone successfully completed by the cohort deadline or within the **14-day grace period**. | Any deliverable missing, the capstone not successfully completed, **or** submitted more than **14 calendar days** after the cohort deadline. |

---

## Find Your Program and Project

| Program | Capstone projects |
|---|---|
| **No-Code** | CalendarMate · SalesGenie · PRD Genie · Mira · Bring Your Own Project (BYOP) |
| **Low-Code** | 1. Multi-Agent BRD-to-Engineering System · 2. AI-Powered Hiring Intelligence System · 3. Multi-Agent Team Sentiment & Growth Feedback System · Bring Your Own Project (BYOP) |

### Which files you need

Every learner fills in the files marked **Required**. Your project's problem statement and rubric decide the rest.

| File or folder | No-Code program | Low-Code program |
|---|---|---|
| `README_TEMPLATE.md` → `README.md` | Required | Required |
| `docs/ARCHITECTURE.md` | Required | Required |
| `docs/DEPLOYMENT.md` | Required | Required |
| `docs/EVALUATION.md` | Required: baseline test dataset results | Required: evaluation report |
| `docs/COST_AND_OPERATIONS.md` | Required: cost per user per day, 3+ production metrics | Required: operationalization plan (plus cost tracking for Project 2) |
| `docs/no-code-program/ASSIGNMENT_ANSWERS.md` | Required: Q1–Q4 written answers | Not used |
| `docs/low-code-program/PRFAQ.md` | Not used | Optional |
| `workflows/` | Required if you build in n8n or Langflow | Required if you build in n8n or Langflow |
| `src/` | Required if you build in Python | Required if you build in Python |
| `prompts/` | Required: one system prompt per agent | Required: one system prompt per agent |
| `schemas/` | Optional | Required: output contracts |
| `knowledge_base/` | Optional (if you use RAG) | Required: RAG sources |
| `data/` | Required: sample data from your problem statement | Required: mock or sample data |
| `evaluation/` | Required: test inputs and results | Required: eval dataset and results |
| `presentation/` | Slide deck, if your problem statement asks for one | PRFAQ or slides, if you present |

---

## Getting Started

1. **Create your repository.** Click **Use this template → Create a new repository** at the top of this page. Alternatively, click **Code → Download ZIP**, create a new repository in your own GitHub account, and add the unzipped files to it.
2. **Add your build.**
   - **n8n or Langflow:** export each workflow as JSON and save it in `workflows/`.
   - **Python:** put your code in `src/`.
3. **Save your prompts and data.** One prompt file per agent in `prompts/`, sample data in `data/`, RAG documents in `knowledge_base/` and JSON schemas in `schemas/`.
4. **Write your README.** Replace this file with the template, then fill in every `[placeholder]`:
   ```bash
   mv README_TEMPLATE.md README.md
   ```
5. **Document your system.** Fill in `docs/ARCHITECTURE.md`, `docs/EVALUATION.md` and `docs/COST_AND_OPERATIONS.md`. No-Code learners also complete `docs/no-code-program/ASSIGNMENT_ANSWERS.md`.
6. **Deploy.** Follow `docs/DEPLOYMENT.md` and add the live URL to the top of your README.
7. **Keep secrets out.** Copy `.env.example` to `.env` for local use and never commit it. Check exported workflow JSON for pasted API keys before you commit.
8. **Check everything.** Go through [`SUBMISSION_CHECKLIST.md`](SUBMISSION_CHECKLIST.md), delete the template's guidance comments and the `docs/examples/` folder, then submit your repository link.

> 💡 **See what a finished README looks like:**
> [No-Code example (SalesGenie, n8n)](docs/examples/SAMPLE_README_NoCode_SalesGenie.md) · [Low-Code example (BRD-to-Engineering, Python)](docs/examples/SAMPLE_README_LowCode_BRD_to_Engineering.md)

---

## What's in This Template

```
.
├── README.md                       # This guide. Replace it with README_TEMPLATE.md
├── README_TEMPLATE.md              # Deliverables 03 + 05: your project README
├── SUBMISSION_CHECKLIST.md         # Tick every item before submitting
├── workflows/                      # n8n / Langflow workflow exports (.json)
├── src/                            # Python code (Python build only)
├── prompts/                        # One system prompt per agent
├── schemas/                        # JSON output contracts between agents
├── knowledge_base/                 # Documents your RAG pipeline retrieves from
├── data/                           # Sample input data (no real personal data)
├── evaluation/                     # Test / eval dataset and results
├── presentation/                   # Slide deck or PRFAQ (PDF)
├── docs/
│   ├── ARCHITECTURE.md             # Deliverable 04
│   ├── DEPLOYMENT.md               # Deliverable 02
│   ├── EVALUATION.md               # Test results / evaluation report
│   ├── COST_AND_OPERATIONS.md      # Cost analysis, metrics, monitoring
│   ├── no-code-program/ASSIGNMENT_ANSWERS.md
│   ├── low-code-program/PRFAQ.md
│   ├── images/                     # Diagrams, screenshots, trace captures
│   └── examples/                   # Filled-in sample READMEs (delete before submitting)
├── .env.example                    # Every environment variable, placeholder values only
├── .gitignore                      # Keeps .env, keys and local data out of git
└── requirements.txt                # Python build only
```

Each folder has a short `README.md` that explains what belongs there.

---

## Need Help?

Bring your questions to instructor-led office hours. The program team will share the schedule.

# src/

**Python build: required.** Workflow build (n8n / Langflow): delete this folder, or keep it only for helper scripts (e.g., a Streamlit page in front of your workflow).

Suggested layout. Rename folders to match your design:

| Folder | What goes here |
|---|---|
| `agents/` | One module per agent |
| `orchestration/` | Graph or pipeline that connects the agents, routing logic, shared state |
| `rag/` | Ingestion, chunking, embedding and retrieval |
| `guardrails/` | Input validation, schema checks, PII anonymization, hallucination checks |
| `evaluation/` | Rule-based checks, LLM-as-judge, scoring scripts |
| `ui/` | Chat interface or dashboard (Streamlit / Gradio) |

Keep secrets out of code. Read them from environment variables (see `.env.example`).

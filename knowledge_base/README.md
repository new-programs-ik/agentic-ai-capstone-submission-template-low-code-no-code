# knowledge_base/

**EM track: required. PM/TPM track: only if you use RAG.**

Put the documents your retrieval pipeline searches here. Synthetic content is fine, but it should be varied enough that retrieval can tell good matches from bad ones.

| Project | Suggested sources (see your problem statement) |
|---|---|
| EM 1 · BRD-to-Engineering | Past BRDs, plan templates, architecture pattern library, past project timelines, org engineering standards, tech-stack decision log |
| EM 2 · Hiring Intelligence | Historical insights, sourcing benchmarks, rejection history, offer outcomes, SLA targets |
| EM 3 · Team Sentiment | HR and L&D playbooks, past surveys, historical action–outcome records |
| PM/TPM (optional) | e.g., product catalog (SalesGenie), PRD template and past PRDs (PRD Genie), project files (Mira) |

Group files by source type, for example `knowledge_base/past_brds/`, `knowledge_base/standards/`. Describe chunking, metadata and retrieval settings in `docs/ARCHITECTURE.md` §6.

Don't commit generated vector indexes. Rebuild them from these files using your setup steps.

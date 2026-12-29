# workflows/

**Workflow build (n8n or Langflow): required.** Python build: delete this folder.

Export every workflow your system uses and save it here as JSON, including sub-workflows.

| Platform | How to export |
|---|---|
| **n8n** | Open the workflow → **⋯** menu → **Download**. |
| **Langflow** | Open the flow → flow name menu → **Export**. |

Name files clearly, for example:

```
workflows/
├── salesgenie_main_pipeline.json
├── salesgenie_weekly_insights.json
└── salesgenie_followup_drafter.json
```

## Before you commit

- [ ] Search each file for API keys, tokens or passwords pasted into HTTP Request, Code or prompt nodes. Replace them with credentials or environment variables, then export again.
- [ ] Add a screenshot of each workflow canvas to `docs/images/` and list each file in your README's setup section.

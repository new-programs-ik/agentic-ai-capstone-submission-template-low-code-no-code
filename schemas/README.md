# schemas/

**Low-Code program: required. No-Code program: optional.**

Store one JSON Schema per agent output (an "output contract"). The next agent, or a validation step, checks each output against its schema before using it.

- Name files after the agent: `plan_generator.schema.json`, `critic.schema.json`.
- Summarize every schema in `docs/ARCHITECTURE.md` §5 (fields, who consumes it, how it's validated).
- [`example_agent_output.schema.json`](example_agent_output.schema.json) shows a shared pattern you can adapt. Low-Code Project 2 requires the fields `recommendation`, `evidence`, `confidence_score`, `cost_of_insight` and `alternative`.

**n8n / Langflow tip:** n8n's Structured Output Parser and Langflow's structured output components accept a JSON schema. Paste the same schema there and keep this file as the source of truth.

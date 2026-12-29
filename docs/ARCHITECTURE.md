<!--
  AGENT ARCHITECTURE DIAGRAM & DOCUMENTATION (Deliverable 04)

  Required for both tracks: a diagram AND an explanation of
    - agent roles
    - orchestration (how agents are coordinated)
    - workflows (how a request moves through the system)

  The diagram can be Mermaid (renders on GitHub), Excalidraw, draw.io, Miro,
  PowerPoint, or a clear photo of a hand drawing. Save images in docs/images/.

  Sections 5 (output contracts) and 6 (RAG) are required for the Low-Code program.
  No-Code learners fill them in only if they used structured outputs or RAG.

  Replace every [placeholder] and delete these comments before submitting.
-->

# Architecture: [Project Name]

## 1. System Overview

[2–4 sentences: the orchestration pattern you chose, how many agents there are, what triggers the system, and the main data sources and outputs.]

### 1.1 Architecture Diagram

<!-- Show: the trigger at the top, every agent as a box with its name and role,
     arrows for data flow, external APIs and data stores as separate boxes,
     the critic/evaluator (if any), and the output at the bottom.
     Label arrows with what flows between components. -->

```mermaid
flowchart TB
    T[Trigger: chat message / form / file upload / schedule] --> V[Input validation]
    V -->|valid input| O{Orchestrator / Router}
    V -->|invalid| ERR[Clarification request]

    O -->|type A| A1[Agent 1: name and role]
    O -->|type B| A2[Agent 2: name and role]
    O -->|type C| A3[Agent 3: name and role]

    A1 -->|query| KB[(Knowledge base / CSV data)]
    A2 -->|API call| API[External API]
    A3 -->|read / write| DB[(Storage)]

    A1 & A2 & A3 -->|structured output| CR{Critic / evaluator}
    CR -->|below threshold| O
    CR -->|passes| H[Human approval, optional]
    H --> OUT[Output: response / email / document / dashboard]

    OBS[(Observability: traces, tokens, cost)] -.-> O
```

<!-- Using an exported image instead? Embed it like this:
     ![Architecture diagram](images/architecture.png) -->

---

## 2. Agent Roles

<!-- One row per agent, including the orchestrator and any critic/evaluator.
     Principle: one agent = one job = one output. -->

| # | Agent | Responsibility (one job) | Input (from) | Output (format) | Tools / APIs | Model |
|---|---|---|---|---|---|---|
| 1 | [Orchestrator] | [Classifies the request and routes it] | [User message] | [Route + state] | [–] | [gpt-4o-mini] |
| 2 | [Agent name] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 3 | [Agent name] | [ ] | [ ] | [ ] | [ ] | [ ] |
| 4 | [Critic / Evaluator] | [Scores outputs against a rubric] | [Agent outputs] | [Scores + feedback] | [–] | [ ] |

For each agent, add a short subsection:

### 2.1 [Agent name]

- **Job:** [One sentence]
- **Prompt file:** [`prompts/agent-name.md`](../prompts/)
- **Key prompt rules:** [e.g., "Use only catalog rows", "Cite a KB chunk for every claim"]
- **When input is vague or missing:** [e.g., returns `UNKNOWN` and asks a clarifying question. This is your main hallucination guardrail.]
- **When it fails:** [e.g., retries twice, then returns an error message to the user]

### 2.2 [Agent name]

- **Job:** [ ]
- **Prompt file:** [ ]
- **Key prompt rules:** [ ]
- **When input is vague or missing:** [ ]
- **When it fails:** [ ]

---

## 3. Orchestration

### 3.1 Pattern

<!-- Tick the pattern you used and justify it from your actual inputs.
     "I chose a router because…" earns more than "I chose a router." -->

- [ ] **Sequential pipeline:** every input goes through the same steps in order.
- [ ] **Router / dispatcher:** inputs vary, and each type goes to a different specialist.
- [ ] **Hierarchical:** one request is split into subtasks handled by several agents.
- [ ] **Hub-and-spoke:** a central orchestrator dispatches to specialists and aggregates results.
- [ ] **Message graph:** agents pass messages along a graph with conditional edges.

**Why this pattern fits:** [Base it on your input types and workflow.]

**What would change at scale:** [e.g., "At 50+ BRDs a week we would queue requests and run design agents in parallel."]

### 3.2 Routing and Control Logic

| Condition | What happens |
|---|---|
| [e.g., intent = "schedule"] | [Scheduler agent] |
| [e.g., required field missing] | [Ask the user for it] |
| [e.g., critic score below threshold] | [Send feedback to the agent; max 2 revisions] |
| [e.g., API error] | [Retry, then fall back to cached data] |

### 3.3 State and Memory

- **What is passed between agents:** [e.g., request, extracted fields, retrieved chunks, revision count]
- **Where state is kept:** [e.g., n8n item data / Langflow memory / LangGraph state object]
- **Memory across sessions:** [e.g., none / past cycles stored in a sheet]

---

## 4. Workflows

<!-- Document at least 2–3 end-to-end flows, including one vague-input or
     failure flow. Number the steps and name the agent at each step. -->

### 4.1 [Main flow, e.g., "Qualify an inquiry email"]

```mermaid
sequenceDiagram
    actor User
    participant O as Orchestrator
    participant A as Specialist Agent
    participant D as Data / API
    participant C as Critic
    User->>O: Request
    O->>A: Route with context
    A->>D: Retrieve / call tool
    D-->>A: Data
    A->>C: Structured output
    C-->>O: Score + feedback
    O-->>User: Final response
```

1. [Step]
2. [Step]
3. [Step]

### 4.2 [Second flow]

[Diagram or numbered steps]

### 4.3 [Vague input or failure flow, e.g., "Email with no product or budget"]

[Show how the system asks for clarification or falls back instead of inventing details.]

---

## 5. Output Contracts

<!-- Low-Code program: required. No-Code program: optional.
     Define what each agent returns so the next agent can validate it.
     Put the full JSON Schemas in schemas/ and summarize them here. -->

| Agent | Schema file | Key fields | Consumed by | Validated how |
|---|---|---|---|---|
| [Agent] | [`schemas/agent.schema.json`](../schemas/) | [e.g., recommendation, evidence, confidence_score] | [Critic] | [e.g., JSON Schema check; retry once on failure] |

**When validation fails:** [e.g., retry with the error message, then mark the output Red and escalate to the user]

---

## 6. Knowledge Base & Retrieval (RAG)

<!-- Low-Code program: required. No-Code program: fill in only if you used RAG. -->

| Source | Type | Count | Chunking | Metadata |
|---|---|---|---|---|
| [e.g., Past BRDs] | [PDF / MD] | [3] | [e.g., by section, ~500 tokens, 50 overlap] | [e.g., doc_type, domain, date] |
| [ ] | [ ] | [ ] | [ ] | [ ] |

- **Embedding model:** [ ], because [cost vs quality reasoning]
- **Vector database:** [ ], because [ ]
- **Retrieval settings:** top_k = [ ], similarity threshold = [ ], filters = [ ]
- **Citations:** [How outputs reference the chunks they used]
- **No relevant results:** [e.g., continue with a disclaimer and an Amber badge]

---

## 7. Guardrails & Safety

| Risk | Safeguard | Where it runs |
|---|---|---|
| Hallucination / invented facts | [e.g., "UNKNOWN" rule in prompts, critic groundedness check] | [Agent prompts, Critic] |
| Out-of-scope or vague input | [e.g., ask a clarifying question] | [Orchestrator] |
| Malformed input or output | [e.g., file-type check, JSON Schema validation] | [Input node, each handoff] |
| Sensitive data / PII | [e.g., anonymize before analysis, log hashes not content] | [ ] |
| Harmful or biased content | [e.g., content checks on generated surveys] | [ ] |
| Wrong action taken | [e.g., human approval before sending or creating anything] | [ ] |

---

## 8. Key Design Decisions & Trade-offs

| Decision | Options considered | Choice and reason |
|---|---|---|
| [Build platform] | [n8n, Langflow, Python] | [ ] |
| [Orchestration pattern] | [ ] | [ ] |
| [Model per agent] | [ ] | [ ] |
| [ ] | [ ] | [ ] |

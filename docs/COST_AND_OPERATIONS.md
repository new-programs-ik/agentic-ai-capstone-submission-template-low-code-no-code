<!--
  COST ANALYSIS & OPERATIONS
  No-Code program: sections 1 and 2 are required (cost per user per day, 3+ production metrics).
  Low-Code program: sections 2, 3 and 4 are required. Section 1 is required for Low-Code Project 2
  (cost and latency per agent, model routing, 2+ optimization levers).
  Delete these comments before submitting.
-->

# Cost & Operations: [Project Name]

## 1. Cost Analysis

### 1.1 Cost per Run

<!-- Take token counts from your observability traces, then multiply by your model's price. -->

| Agent | Model | Input tokens | Output tokens | Cost per call | Avg latency |
|---|---|---|---|---|---|
| [Agent 1] | [gpt-4o-mini] | [ ] | [ ] | [$ ] | [s] |
| [Agent 2] | [ ] | [ ] | [ ] | [$ ] | [s] |
| **Total per run** | | [ ] | [ ] | **[$ ]** | **[s]** |

### 1.2 Cost per User per Day

| Cost item | Estimate |
|---|---|
| LLM tokens per run | [e.g., ~2,000 input + ~1,500 output] |
| Cost per run | [e.g., $0.0005] |
| Runs per user per day | [e.g., 15] |
| **Cost per user per day** | **[e.g., $0.0075]** |
| API calls (Calendar, Email, CRM…) | [e.g., free within quota] |
| Observability tool | [e.g., free tier] |
| Hosting | [ ] |
| **Estimated monthly cost per user** | **[e.g., ~$0.20]** |

### 1.3 Model Routing (Low-Code Project 2 required, optional for others)

| Task type | Model | Why |
|---|---|---|
| [Simple: classification, extraction] | [small model] | [ ] |
| [Complex: reasoning, judging] | [larger model] | [ ] |

### 1.4 Optimizations (Low-Code Project 2: at least 2, with before/after)

| Lever | Before | After | Change |
|---|---|---|---|
| [e.g., Route simple agents to a smaller model] | [$0.012 / run] | [$0.004 / run] | [−67% cost] |
| [e.g., Cache repeated RAG queries] | [5.1 s] | [3.2 s] | [−37% latency] |

---

## 2. Production Metrics (at least 3)

<!-- Cover accuracy, trustworthiness and usefulness. -->

| Metric | Type | How it's measured | Target |
|---|---|---|---|
| [e.g., Classification accuracy] | Accuracy | [% of leads correctly labelled Hot/Warm/Cold vs labelled set] | [≥ 90%] |
| [e.g., Hallucination rate] | Trust | [% of outputs with details not in the source] | [< 2%] |
| [e.g., Time saved per user per day] | Usefulness | [Minutes vs the manual process] | [≥ 60 min] |

---

## 3. Success Criteria, Failure Modes & Pre-release Gates

### 3.1 Success Criteria (at least 3, measurable)

1. [e.g., 100% of BRD sections covered in every plan]
2. [e.g., Actionability ≥ 4 / 5 on the eval dataset]
3. [e.g., End-to-end run under 5 minutes]

### 3.2 Failure Modes and Mitigations (at least 3)

| Failure mode | Detection | Mitigation |
|---|---|---|
| [e.g., Malformed JSON from an agent] | [Schema validation] | [Retry once, then escalate] |
| [e.g., No relevant RAG results] | [Similarity below threshold] | [Continue with disclaimer + Amber badge] |
| [e.g., Critic loop doesn't converge] | [Revision count] | [Hard cap at 2 cycles, flag to the user] |

### 3.3 Pre-release Gates

What must pass before this is used with a real team:

- [ ] [e.g., All eval scenarios Green or Amber, none Red]
- [ ] [e.g., Zero PII leaks in guardrail tests]
- [ ] [e.g., Human review of 10 live outputs]

---

## 4. Monitoring & Logging

| What is logged | Where | Why |
|---|---|---|
| [Input (hashed if sensitive)] | [e.g., n8n execution log / JSON log file / Langfuse] | [ ] |
| [Retrieved chunks] | [ ] | [ ] |
| [Agent output and critic score] | [ ] | [ ] |
| [Tokens, cost, latency per agent] | [ ] | [ ] |
| [Guardrail triggers, errors, retries] | [ ] | [ ] |

Screenshots of traces or logs: [`docs/images/`](images/)

---

## 5. Rollout Plan (optional)

[How you would roll this out, e.g., pilot with 5 users → 50 users, with the metrics above as go/no-go checks.]

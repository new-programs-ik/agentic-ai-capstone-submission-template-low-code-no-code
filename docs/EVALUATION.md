<!--
  EVALUATION
  No-Code program: complete Part A (baseline test dataset results). Part B is optional.
  Low-Code program: complete Part B (evaluation report). Part A is optional.
  Delete the part you don't use, and delete these comments before submitting.
-->

# Evaluation: [Project Name]

## Summary

| Metric | Result |
|---|---|
| Test inputs / scenarios run | [e.g., 12] |
| Passed | [e.g., 11] |
| Hallucinations found (before → after fixes) | [e.g., 3 → 0] |
| Observability tool | [e.g., Langfuse] |
| Main improvement made | [e.g., Added an "UNKNOWN" rule to the Qualifier prompt] |

---

## Part A: Baseline Test Dataset Results (No-Code program)

<!-- Run EVERY input from your problem statement's baseline test dataset
     (CalendarMate 12, SalesGenie 11, PRD Genie 12, Mira 12).
     BYOP: write your own set of 10–12 inputs, including vague and edge cases,
     each with the keywords the output must contain.
     Check each output against the "Expected Output Must Contain" column.
     The raw results also go in evaluation/test_results.csv. -->

### A.1 Results Overview

| Test ID | Input (short) | Capability | Expected keywords present? | Hallucination? | Result |
|---|---|---|---|---|---|
| T1 | [ ] | [ ] | [Yes: … / Missing: …] | [No / Yes: what] | [Pass / Fail] |
| T2 | [ ] | [ ] | [ ] | [ ] | [ ] |
| T3 | [ ] | [ ] | [ ] | [ ] | [ ] |
| … | | | | | |

### A.2 Detailed Results

<!-- One block per test input. Paste the full output or link a screenshot. -->

#### T1

| Field | Value |
|---|---|
| Input | [Full test input] |
| Output | [Full pipeline output, or link to screenshot / trace] |
| Expected keywords present? | [Yes: list. Missing: list] |
| Hallucination detected? | [No / Yes: describe what was invented] |
| Trace | [Link or screenshot in docs/images/] |
| Result | [Pass / Fail] |

#### T2

[Repeat for every test input]

### A.3 Edge Cases

[How the system handled vague, empty, out-of-stock, conflicting or contradictory inputs.]

---

## Part B: Evaluation Report (Low-Code program)

### B.1 Evaluation Dataset

| Scenario type | Count | Examples | Expected behaviour |
|---|---|---|---|
| Simple | [ ] | [ ] | [ ] |
| Medium / complex | [ ] | [ ] | [ ] |
| Edge cases (missing data, contradictions, ambiguity) | [ ] | [ ] | [ ] |
| Guardrail tests (PII, out of scope, malformed input) | [ ] | [ ] | [ ] |
| **Total** | [e.g., 20] | | |

Dataset files: [`evaluation/`](../evaluation/)

### B.2 Evaluation Methods (at least 2)

| Method | What it checks | How it works | Threshold |
|---|---|---|---|
| [Rule-based] | [e.g., schema compliance, section coverage] | [e.g., JSON Schema validation, keyword checks] | [e.g., 100% valid JSON] |
| [LLM-as-judge] | [e.g., groundedness, actionability] | [Judge model + rubric prompt in `evaluation/`] | [e.g., ≥ 4 / 5] |
| [Execution-based / Human / Reference-based] | [ ] | [ ] | [ ] |

### B.3 Rubric Dimensions and Quality Badges

<!-- Low-Code Project 1 requires Green / Amber / Red badges. Other projects can use them too. -->

| Dimension | Definition | Threshold |
|---|---|---|
| Groundedness | [e.g., claims supported by retrieved sources] | [e.g., ≥ 75% of claims cited] |
| Completeness | [ ] | [ ] |
| Consistency | [ ] | [ ] |
| Actionability | [ ] | [ ] |

**Badges:** 🟢 Green = [rule] · 🟡 Amber = [rule] · 🔴 Red = [rule]

### B.4 Results

| Scenario | [Dimension 1] | [Dimension 2] | [Dimension 3] | [Dimension 4] | Overall | Badge |
|---|---|---|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] | [ ] | [ ] | [🟢/🟡/🔴] |

### B.5 Improvement Evidence

<!-- Project 1: revision-to-revision via the Critic loop.
     Project 2: before/after for at least 2 optimization levers (see COST_AND_OPERATIONS.md).
     Project 3: cycle 1 vs cycle 2.
     Low-Code BYOP: before/after iteration. -->

| Metric | Before ([revision 0 / cycle 1]) | After ([revision 2 / cycle 2]) | What changed |
|---|---|---|---|
| [e.g., Groundedness] | [62%] | [84%] | [e.g., Added metadata filters to retrieval] |
| [ ] | [ ] | [ ] | [ ] |

**Worked example:** [Show one output before and after feedback, and explain why it improved.]

---

## Evaluate → Fix → Re-evaluate Log (both tracks)

<!-- Document at least one loop: find a failure in a trace, fix it, re-run, confirm. -->

| # | Failure found (where) | Fix applied | Re-test result |
|---|---|---|---|
| 1 | [e.g., T6: Qualifier invented a budget for a vague email] | [Added "If budget isn't stated, return UNKNOWN"] | [T6 now passes; output 40% shorter] |
| 2 | [ ] | [ ] | [ ] |

---

## Observations

- **What worked well:** [ ]
- **Where the system hallucinated or failed:** [ ]
- **What we would test next:** [ ]

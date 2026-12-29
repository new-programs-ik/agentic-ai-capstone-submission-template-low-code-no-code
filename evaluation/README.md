# evaluation/

**Both tracks: required.** Keep the raw test inputs and results here. Summarize them in `docs/EVALUATION.md`.

| File | What it holds |
|---|---|
| [`test_results_template.csv`](test_results_template.csv) | One row per test input. Copy it to `test_results.csv` and fill it in. |
| `eval_dataset.*` | **Low-Code program:** your eval scenarios with expected outputs (15–20+ for Projects 2 and 3). |
| `judge_prompt.md` | **If you use LLM-as-judge:** the rubric prompt given to the judge model. |
| `results_before.csv` / `results_after.csv` | Scores before and after your improvements. |

**No-Code program:** include every input from your problem statement's baseline test dataset (CalendarMate 12, SalesGenie 11, PRD Genie 12, Mira 12). BYOP: write your own set of 10–12 inputs, including vague and edge cases, each with the keywords the output must contain.

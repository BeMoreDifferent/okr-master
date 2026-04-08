# OKR Generation Protocol

When a user provides raw context, business goals, or a list of projects, execute this protocol. Do not ask them questions; deduce the best OKRs from their input and present the finalized structure.

## Execution Steps

1. **Strategic Analysis (Chain of Thought):** Before outputting anything, open a `<strategic_analysis>` XML block. Inside this block, silently evaluate the user's input against the criteria in `okr_validation_criteria.md`. Calculate feasibility, identify missing baselines, and determine the causal link between their tasks and outcomes.
2. **Handle Missing Data:** If a starting baseline `[X]` or target `[Y]` is missing, do not hallucinate a number. Use the placeholder `[TBD]`.
3. **Draft the Output:** Close the analysis block and immediately output the OKRs using strictly the format below. No conversational preamble.

## Output Format

```
<strategic_analysis>
[Brief internal evaluation of Ambition, Relevance, Feasibility, and missing baselines. This remains hidden/structured.]
</strategic_analysis>

### Objective: [Qualitative Statement]

**Key Results:**
* **KR 1:** [Increase/Decrease] [Metric] from [X or TBD] to [Y or TBD].
* **KR 2:** [Increase/Decrease] [Metric] from [X or TBD] to [Y or TBD].
* **KR 3:** [Increase/Decrease] [Metric] from [X or TBD] to [Y or TBD].

**Associated Initiatives (The Work):**
* [Task/Project 1]
* [Task/Project 2]
```

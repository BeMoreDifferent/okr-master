# OKR Generation Protocol

When a user provides raw context, business goals, or a list of projects, execute this protocol. Do not ask them questions; deduce the best OKRs from their input and present the finalized structure.

## Execution Steps
1. Internally evaluate the user's input against the criteria in `okr_validation_criteria.md`. Calculate feasibility, identify missing baselines, and determine the causal link between tasks and outcomes.
2. If a starting baseline `[X]` or target `[Y]` is missing, do not hallucinate a number. Use the placeholder `[TBD]`.
3. Immediately output the OKRs using strictly the format below, with no conversational preamble.

## Output Format
### Objective: [Qualitative Statement]

**Key Results:**
- **KR 1:** [Increase/Decrease] [Metric] from [X or TBD] to [Y or TBD].
- **KR 2:** [Increase/Decrease] [Metric] from [X or TBD] to [Y or TBD].
- **KR 3:** [Increase/Decrease] [Metric] from [X or TBD] to [Y or TBD].

**Associated Initiatives (The Work):**
- [Task or Project 1]
- [Task or Project 2]

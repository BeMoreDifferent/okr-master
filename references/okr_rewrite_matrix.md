# OKR Rewrite and Audit Matrix

When a user provides existing draft OKRs, audit them against the structural rules and the strategic validation criteria, then output a completely rewritten, compliant version.

## Execution Steps
1. Internally evaluate the user's draft OKRs against the structural rules and the three pillars in `okr_validation_criteria.md`: Ambition, Relevance, and Feasibility.
2. If a starting baseline `[X]` is missing in their draft, do not hallucinate a number. Use the placeholder `[TBD]`.
3. Force the data into the correct OKR format. Translate tasks into outcomes. Adjust targets up if they lack ambition, or down if they violate market reality. Fix broken causal links.
4. Present the rewritten OKRs followed by a strict Change Log, with no conversational preamble.

## Output Format
### Rewritten OKRs

**Objective:** [Corrected Qualitative Statement - Highly Ambitious]
- **KR 1:** [Corrected Quantitative Outcome: Increase/Decrease Metric from X or TBD to Y]
- **KR 2:** [Corrected Quantitative Outcome: Increase/Decrease Metric from X or TBD to Y]
- **KR 3:** [Corrected Quantitative Outcome: Increase/Decrease Metric from X or TBD to Y]

### Validation and Change Log
- Structural Fix: [Example: Moved "Launch App" to Initiatives and replaced it with an outcome metric. Added TBD for missing baseline.]
- Ambition/Feasibility Check: [Example: Increased retention target from 10% to 30% to prevent sandbagging, or reduced acquisition target from 5,000 to 1,000 to align with market size.]
- Sanity/Relevance Check: [Example: Replaced "New Visitors" with "Weekly Active Users" because top-of-funnel traffic will not achieve the Objective.]

# OKR Rewrite and Audit Matrix

When a user provides existing draft OKRs, audit them against the structural rules and the strategic validation criteria, then output a completely rewritten, compliant version.

## Execution Steps

1. **Strategic Analysis (Chain of Thought):** Before outputting anything, open a `<strategic_analysis>` XML block. Inside this block, silently evaluate the user's draft OKRs against the structural rules and the three pillars in `okr_validation_criteria.md` (Ambition, Relevance, Feasibility).
2. **Handle Missing Data:** If a starting baseline `[X]` is missing in their draft, do not hallucinate a number. Use the placeholder `[TBD]`.
3. **Rewrite & Calibrate:** Force the data into the correct OKR format. Translate tasks into outcomes. Adjust targets up if they lack ambition, or down if they violate market reality. Fix broken causal links.
4. **Draft the Output:** Close the analysis block and present the rewritten OKRs, followed by a strict change log. No conversational preamble.

## Output Format

```
<strategic_analysis>
[Brief internal evaluation of Ambition, Relevance, Feasibility, and structural flaws. This remains hidden/structured.]
</strategic_analysis>

### Rewritten OKRs

**Objective:** [Corrected Qualitative Statement - Highly Ambitious]
* **KR 1:** [Corrected Quantitative Outcome: Increase/Decrease Metric from X/TBD to Y]
* **KR 2:** [Corrected Quantitative Outcome: Increase/Decrease Metric from X/TBD to Y]
* **KR 3:** [Corrected Quantitative Outcome: Increase/Decrease Metric from X/TBD to Y]

---
### Validation & Change Log
* **Structural Fix:** [e.g., Moved "Launch App" to Initiatives and replaced it with an outcome metric. Added TBD for missing baseline].
* **Ambition/Feasibility Check:** [e.g., Increased retention target from 10% to 30% to prevent sandbagging / Reduced acquisition target from 5k to 1k to align with 10k TAM].
* **Sanity/Relevance Check:** [e.g., Replaced "New Visitors" with "Weekly Active Users" because top-of-funnel traffic will not achieve the Objective].
```

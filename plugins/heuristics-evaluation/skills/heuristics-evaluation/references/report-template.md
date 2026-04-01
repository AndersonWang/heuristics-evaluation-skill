# Heuristic Evaluation Report Template

Use this for formal evaluations — stakeholder presentations, design reviews, or handoffs to engineering.

---

```markdown
# Heuristic Evaluation Report: [Product / Feature Name]

**Evaluation Date:** [Date]
**Evaluator(s):** [Name(s)]
**Scope:** [Pages, flows, or components evaluated]
**Method:** Nielsen's 10 Usability Heuristics

---

## Executive Summary

[2–3 sentences on overall usability health. E.g.: "The checkout flow has strong system status feedback and consistent visual language. The primary risk is the lack of error recovery on the payment step, which can cause users to lose their cart entirely."]

### Issues by Severity

| Severity | Count | Examples |
|----------|-------|---------|
| 4 — Catastrophe | N | [Brief label] |
| 3 — Major | N | [Brief label] |
| 2 — Minor | N | [Brief label] |
| 1 — Cosmetic | N | [Brief label] |
| **Total** | **N** | |

### Top 3 Recommended Actions

1. **[Action]** — [Why this is the highest leverage fix]
2. **[Action]** — [Expected impact]
3. **[Action]** — [Expected impact]

---

## Detailed Findings

> Findings are grouped by severity (highest first). Skip severity 0–1 unless the report requires completeness.

---

### Severity 4 — Catastrophic

#### Finding: [Short Title]

| Field | Detail |
|-------|--------|
| **Heuristic** | H# — [Name] |
| **Location** | [Screen / component / step] |
| **Severity** | 4 |

**Observation**
[What the current design does. Be specific — quote labels, button names, states.]

**Why it's a problem**
[Which user need this violates and what the real-world impact is.]

**Recommendation**
[Specific, actionable fix. If multiple options exist, list them with tradeoffs.]

---

### Severity 3 — Major

#### Finding: [Short Title]

| Field | Detail |
|-------|--------|
| **Heuristic** | H# — [Name] |
| **Location** | [Screen / component / step] |
| **Severity** | 3 |

**Observation**
[...]

**Why it's a problem**
[...]

**Recommendation**
[...]

---

### Severity 2 — Minor

[Continue same card structure for each finding]

---

### Severity 1 — Cosmetic (Optional)

[List as a brief table if including]

| Location | Heuristic | Issue | Suggestion |
|----------|-----------|-------|-----------|
| [Where] | H# | [What] | [Fix] |

---

## Heuristics Summary

Quick assessment of each heuristic across the evaluated scope:

| Heuristic | Status | Notes |
|-----------|--------|-------|
| H1 Visibility of System Status | ✓ Good / ⚠ Issues / ✗ Failing | [Brief note] |
| H2 Match with Real World | ✓ / ⚠ / ✗ | |
| H3 User Control and Freedom | ✓ / ⚠ / ✗ | |
| H4 Consistency and Standards | ✓ / ⚠ / ✗ | |
| H5 Error Prevention | ✓ / ⚠ / ✗ | |
| H6 Recognition Over Recall | ✓ / ⚠ / ✗ | |
| H7 Flexibility and Efficiency | ✓ / ⚠ / ✗ | |
| H8 Aesthetic and Minimalist Design | ✓ / ⚠ / ✗ | |
| H9 Error Recovery | ✓ / ⚠ / ✗ | |
| H10 Help and Documentation | ✓ / ⚠ / ✗ | |

---

## Methodology

This evaluation applied Nielsen's 10 Usability Heuristics across [scope]. Each issue was rated 0–4 using the three-factor severity model (frequency × impact × persistence). [If multiple evaluators: Findings from N evaluators were consolidated; severity ratings were averaged.]

---

## Appendix: Heuristics Reference

[Optional — include if the audience is unfamiliar with Nielsen's heuristics]

| # | Heuristic | One-Line Definition |
|---|-----------|---------------------|
| H1 | Visibility of System Status | Keep users informed about what's happening |
| H2 | Match Between System and Real World | Speak the user's language |
| H3 | User Control and Freedom | Provide easy exits from unwanted states |
| H4 | Consistency and Standards | Similar things should look and work the same |
| H5 | Error Prevention | Prevent problems before they occur |
| H6 | Recognition Over Recall | Make options visible, not memorized |
| H7 | Flexibility and Efficiency | Support both novice and expert users |
| H8 | Aesthetic and Minimalist Design | Remove anything that doesn't earn its place |
| H9 | Help Recognize/Diagnose/Recover from Errors | Error messages: plain language + solution |
| H10 | Help and Documentation | Help is searchable, task-focused, and concrete |
```

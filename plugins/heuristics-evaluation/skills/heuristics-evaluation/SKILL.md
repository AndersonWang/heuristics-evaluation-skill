---
name: heuristics-evaluation
description: Run a structured heuristic evaluation of a UI design using Nielsen's 10 Usability Heuristics. Trigger with "heuristic evaluation", "usability audit", "evaluate this design against heuristics", "check against Nielsen heuristics", "heuristics review", or when the user wants a systematic, principle-by-principle usability assessment of a screen, flow, component, or prototype. Use this instead of design-critique when the user wants a formal, severity-rated evaluation rather than general feedback.
allowed-tools: Read, Glob, Grep, Task
---

# Heuristics Evaluation

Run a systematic usability audit using Nielsen's 10 Usability Heuristics. Each finding gets a severity rating so the team can prioritize fixes.

> **Reference files available** — load these only when needed:
> - `references/heuristics-reference.md` — Good/Bad examples for each heuristic (H1–H10)
> - `references/severity-guide.md` — 3-factor severity calculation matrix
> - `references/report-template.md` — Formal report with executive summary
> - `references/cognitive-walkthrough.md` — Alternative learnability audit methodology

## The 10 Heuristics

| # | Heuristic | Core Question |
|---|-----------|---------------|
| H1 | Visibility of System Status | Does the UI keep users informed about what's happening? |
| H2 | Match Between System and Real World | Does it speak the user's language, using familiar concepts? |
| H3 | User Control and Freedom | Can users easily undo mistakes and exit unwanted states? |
| H4 | Consistency and Standards | Do similar things look and behave the same way? |
| H5 | Error Prevention | Does the design prevent problems before they occur? |
| H6 | Recognition Over Recall | Are options visible rather than requiring users to remember them? |
| H7 | Flexibility and Efficiency | Can experienced users take shortcuts that novices can't see? |
| H8 | Aesthetic and Minimalist Design | Does every element earn its place? Is anything extraneous? |
| H9 | Help Users Recognize, Diagnose, and Recover from Errors | Are error messages plain-language, precise, and constructive? |
| H10 | Help and Documentation | If help is needed, is it easy to find and action-oriented? |

Load `references/heuristics-reference.md` for Good/Bad examples per heuristic when the user needs concrete illustrations or when evaluating a specific heuristic in depth.

## Severity Scale

Rate each finding **0–4**:

| Rating | Meaning | Action |
|--------|---------|--------|
| 0 | Not a usability problem | None |
| 1 | Cosmetic | Fix if time permits |
| 2 | Minor | Low priority |
| 3 | Major | Important to fix |
| 4 | Catastrophe | Must fix before launch |

**Severity is determined by three factors** — load `references/severity-guide.md` for the full calculation matrix:
- **Frequency**: How often does the problem occur? (Rare / Occasional / Frequent)
- **Impact**: How serious when it occurs? (Low / Medium / High)
- **Persistence**: Can users work around it? (Easy / Moderate / Difficult)

## Evaluation Process

For each heuristic:
1. **Observe** — What specific UI element or interaction does this apply to?
2. **Rate** — Assign severity 0–4 using the three factors above
3. **Recommend** — What concrete change would resolve it?

Skip heuristics that don't apply. Note where a heuristic is satisfied well — this is worth documenting so the team knows what not to change.

## Output Format

### Summary Table
Sort all findings by severity (highest first):

| Severity | Heuristic | Location | Issue |
|----------|-----------|----------|-------|
| 4 | H3 User Control | Checkout flow | No way to go back after entering payment |
| 2 | H1 System Status | Form submit | No loading indicator |

### Per-Finding Cards
For each severity 2+ finding:

**[H# — Heuristic Name] — Severity N**
- **Where**: Exact location (screen name, component, step in flow)
- **Observation**: What the current design does
- **Why it's a problem**: Which user need or principle it violates
- **Recommendation**: Specific, actionable fix

### Closing Note
1–2 sentences on overall usability health and the single highest-leverage fix.

For formal evaluations (stakeholder reports, design reviews), load `references/report-template.md` to produce an executive summary format.

## Principles

- **Quote the UI**: "the 'Place Order' button" not "the button"
- **Separate heuristics from taste**: A non-standard icon violates H4; a color you dislike doesn't
- **One finding per card**: Don't bundle multiple issues even if they share a heuristic
- **Acknowledge strengths**: Note where the design handles a heuristic well
- **Calibrate to context**: Severity 3 on an internal tool may be a 4 on consumer checkout

## Evaluation Checklist

**Plan** — Define scope (screens/flows), identify heuristics to apply, arrange access to design/prototype

**Evaluate** — First pass (explore freely), second pass (systematic per-heuristic), log each issue with location + severity + recommendation

**Report** — Produce summary table, write per-finding cards for severity 2+, add closing note with top fix

## Related Skills

- `design:accessibility-review` — WCAG 2.1 AA audit (contrast, keyboard, screen reader)
- `design:design-critique` — General design feedback (hierarchy, visual design, consistency)
- `design:usability-testing` — User-based evaluation with real participants

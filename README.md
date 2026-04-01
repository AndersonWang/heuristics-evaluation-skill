# Heuristics Evaluation — Claude Code Skill

A structured usability audit skill for Claude Code based on **Nielsen's 10 Usability Heuristics**. Produces severity-rated findings, per-finding recommendation cards, optional formal reports, and cognitive walkthrough methodology — all via progressive disclosure so common queries stay fast and cheap.

## What It Does

Trigger it whenever you want a systematic, principle-by-principle usability review instead of general design feedback:

> *"Run a heuristic evaluation on the onboarding flow"*
> *"Usability audit of this checkout screen"*
> *"Check this design against Nielsen's heuristics"*

Claude will produce:

1. **Summary table** — all findings sorted by severity (4 = catastrophe → 0 = not a problem)
2. **Per-finding cards** — for each severity 2+ issue: where, what's wrong, why it matters, specific fix
3. **Closing note** — overall usability health + the single highest-leverage fix

For formal evaluations (stakeholder reports, design reviews), ask for a full report and it loads the executive summary template automatically.

## Install

### One-line install (recommended)

Add the marketplace and install the plugin:

```shell
/plugin marketplace add AndersonWang/heuristics-evaluation-skill
/plugin install heuristics-evaluation@heuristics-evaluation-skill
/reload-plugins
```

### Manual install

Copy the skill files directly into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/AndersonWang/heuristics-evaluation-skill.git

# Copy skill into your Claude skills folder
cp -r heuristics-evaluation-skill/plugins/heuristics-evaluation/skills/heuristics-evaluation \
  ~/.claude/skills/
```

Then restart Claude Code or run `/reload-plugins`.

### Install for a project (team sharing)

Add to your project's `.claude/settings.json` so all collaborators get it:

```json
{
  "extraKnownMarketplaces": {
    "heuristics-evaluation-skill": {
      "source": {
        "source": "github",
        "repo": "AndersonWang/heuristics-evaluation-skill"
      }
    }
  },
  "enabledPlugins": {
    "heuristics-evaluation@heuristics-evaluation-skill": true
  }
}
```

## Trigger Phrases

Claude will automatically use this skill when you say things like:

| Phrase | What happens |
|--------|-------------|
| `"heuristic evaluation"` | Full audit against all 10 heuristics |
| `"usability audit"` | Same as above |
| `"evaluate this design against heuristics"` | Targeted evaluation |
| `"check against Nielsen heuristics"` | Explicit heuristics review |
| `"heuristics review"` | Quick review mode |
| `"give me a formal heuristics report"` | Loads executive summary template |
| `"cognitive walkthrough of this flow"` | Loads learnability audit methodology |

Use this skill instead of `design:design-critique` when you want a **formal, severity-rated evaluation** rather than general design feedback.

## Severity Scale

| Rating | Label | Meaning | Action |
|--------|-------|---------|--------|
| 4 | Catastrophe | Users will fail or abandon the product | Must fix before launch |
| 3 | Major | Significant frustration; users can push through | Important to fix |
| 2 | Minor | Annoying; users work around it | Low priority |
| 1 | Cosmetic | Barely noticeable | Fix if time permits |
| 0 | Not a problem | — | None |

Severity is calculated from three factors: **Frequency** (how often) × **Impact** (how bad) × **Persistence** (how hard to work around). Load `references/severity-guide.md` for the full matrix.

## What's Included

```
heuristics-evaluation/
├── SKILL.md                        ← Core skill (~120 lines, always loaded)
└── references/
    ├── heuristics-reference.md     ← Good/Bad examples for all H1–H10
    ├── severity-guide.md           ← 3-factor severity calculation matrix
    ├── report-template.md          ← Formal report with executive summary
    └── cognitive-walkthrough.md    ← Learnability audit methodology
```

Reference files are loaded **only when needed** (progressive disclosure), keeping token usage low for quick queries and rich for deep evaluations.

## Nielsen's 10 Heuristics (Quick Reference)

| # | Heuristic | Core Question |
|---|-----------|---------------|
| H1 | Visibility of System Status | Does the UI keep users informed? |
| H2 | Match Between System and Real World | Does it speak the user's language? |
| H3 | User Control and Freedom | Can users undo mistakes and exit? |
| H4 | Consistency and Standards | Do similar things look/work the same? |
| H5 | Error Prevention | Does the design prevent problems? |
| H6 | Recognition Over Recall | Are options visible, not memorized? |
| H7 | Flexibility and Efficiency | Can experts take shortcuts? |
| H8 | Aesthetic and Minimalist Design | Does every element earn its place? |
| H9 | Help Recognize, Diagnose, Recover from Errors | Are errors plain-language + actionable? |
| H10 | Help and Documentation | Is help searchable and task-focused? |

## Design Decisions

**Why progressive disclosure?**
The LobeHub reference skill for this domain puts everything in one 400-line SKILL.md. Every trigger loads all 400 lines — even for a quick query about one heuristic. This skill uses Anthropic's three-level loading system: the 120-line SKILL.md is always in context, and reference files load only when needed. Result: ~5× fewer tokens for common queries, full depth available on demand.

**Why a 3-factor severity model?**
A bare 0–4 scale leaves room for inconsistency. The Frequency × Impact × Persistence model gives evaluators a defensible, repeatable way to arrive at severity ratings that stakeholders can understand and challenge.

**Why `allowed-tools: Read, Glob, Grep, Task`?**
These tools let Claude read Figma exports, HTML files, screenshots, or any design artifacts directly — so you can point it at files rather than pasting content.

## Related Skills

- [`design:accessibility-review`](https://lobehub.com/skills) — WCAG 2.1 AA audit (contrast, keyboard, screen reader)
- [`design:design-critique`](https://lobehub.com/skills) — General design feedback (hierarchy, visual design, consistency)

## Version History

| Version | Changes |
|---------|---------|
| 1.1.0 | Added `allowed-tools`, 3-factor severity model, progressive disclosure with 4 reference files, related skills nav, evaluation checklist |
| 1.0.0 | Initial release — 10 heuristics table, severity scale, summary table + per-finding cards |

## License

MIT — use freely, attribution appreciated.

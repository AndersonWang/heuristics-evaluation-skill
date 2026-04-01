# Cognitive Walkthrough

An alternative to heuristic evaluation focused on **learnability** — how easy it is for a new user to accomplish a specific task without prior training. Use this when the question is "can someone figure this out on their own?" rather than "does this follow usability principles?"

## When to Use Cognitive Walkthrough Instead of (or alongside) Heuristic Evaluation

- The product targets **first-time or infrequent users**
- You need to evaluate a **specific task flow** end-to-end
- You want to identify **learnability barriers** not captured by heuristics
- The design is a **new pattern** with no prior mental model to rely on

## The Four Questions

At each step of a task, ask:

1. **Will the user try to achieve the right effect?**
   — Is the user's goal clear? Do they know what they're trying to do at this step?

2. **Will the user notice that the correct action is available?**
   — Is the right button/link/control visible and findable?

3. **Will the user associate the correct action with the effect they want?**
   — Does the label or affordance match the user's mental model of what it does?

4. **If the correct action is taken, will the user see progress toward their goal?**
   — Is there feedback confirming success and indicating what comes next?

A "No" or "Maybe" on any question is an issue worth logging.

## Walkthrough Process

1. **Define the task** — A specific, realistic task a real user would attempt (e.g., "Add a collaborator to a project")
2. **Define the user profile** — Who is this person? What do they know? What don't they know?
3. **Identify the steps** — Break the task into the discrete UI actions required to complete it
4. **Walk through each step** — Answer the four questions at each step, log any issues
5. **Summarize** — Overall success likelihood, key barriers, priority recommendations

## Walkthrough Log Template

```markdown
## Cognitive Walkthrough: [Task Name]

**Task:** [What the user is trying to accomplish]
**User profile:** [Who is this — first-time user? Expert? Role?]
**Starting point:** [What screen/state the user begins from]

---

### Step 1: [UI Action Required]

| Question | Answer | Issue? |
|----------|--------|--------|
| Will user try to achieve the right effect? | Yes / Maybe / No | [Describe issue if not Yes] |
| Will user notice the correct action? | Yes / Maybe / No | [Describe issue if not Yes] |
| Will user associate action with effect? | Yes / Maybe / No | [Describe issue if not Yes] |
| Will user see progress after acting? | Yes / Maybe / No | [Describe issue if not Yes] |

**Notes:** [Anything else observed at this step]

---

### Step 2: [UI Action Required]
[Repeat structure]

---

## Summary

**Overall success likelihood:** High / Medium / Low

**Key learnability barriers:**
1. [Barrier]
2. [Barrier]

**Recommendations:**
1. [Fix]
2. [Fix]
```

## Cognitive Walkthrough vs. Heuristic Evaluation

| | Heuristic Evaluation | Cognitive Walkthrough |
|---|---|---|
| **Question** | Does the design follow usability principles? | Can a new user figure this out alone? |
| **Scope** | Entire interface | Specific task flows |
| **Output** | Prioritized issue list across all heuristics | Step-by-step learnability barrier map |
| **Best for** | Broad usability audit | Onboarding flows, new features, novel UI patterns |
| **Time** | Moderate | High per flow |

Consider running both: heuristics evaluation for broad coverage, cognitive walkthrough for your highest-risk or most novel flows.

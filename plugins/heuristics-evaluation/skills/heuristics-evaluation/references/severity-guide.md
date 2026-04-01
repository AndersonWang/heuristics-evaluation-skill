# Severity Guide — 3-Factor Model

Use this when you need to justify a severity rating to stakeholders, or when a finding feels ambiguous between two levels.

## The Three Factors

Every severity rating is a judgment about three dimensions:

| Factor | Question | Levels |
|--------|----------|--------|
| **Frequency** | How often does users encounter this problem? | Rare · Occasional · Frequent |
| **Impact** | How badly does it affect task completion when it occurs? | Low · Medium · High |
| **Persistence** | Can users work around it or recover easily? | Easy · Moderate · Difficult |

## Calculation Matrix

Use this as a guide, not a formula. Apply judgment — context always matters.

| Frequency | Impact | Persistence | Suggested Severity |
|-----------|--------|-------------|-------------------|
| Frequent | High | Difficult | **4 — Catastrophe** |
| Frequent | High | Moderate | **3 — Major** |
| Frequent | High | Easy | **3 — Major** |
| Occasional | High | Difficult | **3 — Major** |
| Frequent | Medium | Difficult | **3 — Major** |
| Frequent | Medium | Moderate | **3 — Major** |
| Occasional | High | Moderate | **2 — Minor** |
| Occasional | Medium | Any | **2 — Minor** |
| Rare | High | Difficult | **2 — Minor** |
| Frequent | Low | Any | **2 — Minor** |
| Rare | Medium | Any | **1 — Cosmetic** |
| Any | Low | Easy | **1 — Cosmetic** |
| — | — | — | **0 — Not a problem** |

## Context Modifiers

The same finding can warrant different severity in different contexts:

- **Consumer product vs. internal tool** — A severity 2 on an enterprise admin panel may be a 4 on a consumer checkout where you have one shot to convert
- **First-time vs. returning users** — Learnability issues (H6, H10) hit first-time users hardest; expert users may be unaffected
- **Error recovery cost** — If a mistake costs data, money, or requires contacting support, push severity up by 1
- **Frequency relative to the flow** — A problem on the homepage affects 100% of users; one buried in settings affects <1%

## Quick Severity Shorthand

When writing findings quickly, use this shorthand test:

- **4**: "This will cause users to fail the task or abandon the product entirely"
- **3**: "This will frustrate users and significantly slow them down, but they can push through"
- **2**: "This will annoy users but they'll work around it without much trouble"
- **1**: "Users probably won't notice or care unless they're looking for it"
- **0**: "I noticed it but on reflection it's fine"

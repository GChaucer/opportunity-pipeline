# Skill: `spec-writer`

A Claude Code skill that produces a structured, operator-readable spec
before implementation begins. A spec is not documentation — it is a
decision contract that defines what is being built, why, what success
looks like, and what is explicitly out of scope.

---

## When a spec is worth writing

Write a spec when:
- the work touches multiple files or concerns
- the right solution is not yet obvious
- there is a risk of scope drift
- another session or agent will execute the implementation
- the task involves non-negotiable constraints that must survive the implementation
- you want to define what "done" means before coding starts

Skip the spec when:
- the change is a one-sentence diff
- the work is a pure bug fix with a clear reproduction case
- the task is already fully understood and scoped

## Required spec format

Produce a spec with exactly these sections. Keep each section short.
No padding.

---

## Context
[1–3 sentences. What is the current state? What does this build on or sit next to?]

## Problem
[1–3 sentences. What is broken, missing, or suboptimal? Be specific.
Avoid vague "we need to improve X" framing.]

## Why now
[1–2 sentences. What makes this the right time? What is the forcing function?]

## Constraints
[Bullet list. Hard constraints that must not be violated. Things that
must stay unchanged.]

## Smallest safe slice
[What is the minimum implementation that validates the core hypothesis
or delivers the core value? Be concrete. Not a roadmap — a specific
scoped implementation.]

## Validation plan
[How will we know it works? What tests, checks, fixtures, or manual
steps confirm success? Be specific enough that someone else could run
the validation.]

## Non-goals
[What is explicitly NOT being done in this slice? Prevents scope drift.]

---

## Optional additions

Add a commit boundary if the work is ready to plan:

```
## Commit boundary
[What files change. What the commit message should say. Whether this
is one commit or multiple.]
```

Add open questions if there are things that could change the spec:

```
## Open questions
- [question]
- [question]
```

## Output quality rules

- Write in plain, direct language. Not corporate. Not padded.
- Constraints must be stated as facts, not requests. ("Must not weaken
  suppression logic" not "we should try not to change suppression logic.")
- Smallest safe slice must be specific enough to hand off to another
  session. If it is vague, it is not done.
- Validation plan must be deterministic. "Looks good" is not a
  validation plan.
- Non-goals must be real exclusions — not obvious things that were
  never in scope.

## After writing the spec

Offer to:
1. Review the spec for gaps or ambiguities before implementation begins
2. Identify which constraints should be passed explicitly into the
   implementation prompt — not just stored in the spec doc
3. Start the implementation using the spec as the task prompt

The required final line of every spec output:

> *implement now / observe longer / park it*

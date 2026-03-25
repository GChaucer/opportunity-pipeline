# Skill: `pipeline-review`

A Claude Code skill that runs a binary five-question gate before any
commit touching the pipeline's safety-critical scope. This is not a
code quality review — it is a constraint integrity check.

---

## When to run

Run before committing any change that touches:
- suppression, cooldown, or company state logic (`company_states.py`, related logic in `run.py`)
- scoring or fit analysis behavior (`analyze.py`)
- approval gate logic or approval criteria (`run.py` approval gate section)
- dedup, cross-reference, or tracker logic (`dedupe.py`)
- ATS discovery or the three-lane model (`sources.py`, `ats_discovery_seeds.json`)
- `applied_jobs.json` or `ats_cache.json` data structures
- rate limiting logic (`rate_limit.py`)
- any hard disqualifier (location filters, title filters, role-type filters)

For general changes that do not touch the above (docs, output formatting,
CLI flags), this gate is optional but available.

## The five questions

All five must pass. Any failure blocks the commit.

**Q1 — Hard disqualifier integrity**
Does this change weaken or remove any hard disqualifier, location filter,
title filter, or role-type filter?
- PASS: hard disqualifiers are unchanged
- FAIL: any filter is softened, made conditional, or removed without explicit instruction

**Q2 — Suppression/cooldown integrity**
Does this change alter suppression logic, cooldown periods, or company
state behavior in any way not explicitly requested?
- PASS: suppression/cooldown behavior is unchanged or the change is explicitly sanctioned
- FAIL: items could reach the approval gate or re-enter the pipeline differently than before

**Q3 — Approval gate integrity**
Does this change affect what items reach the approval gate, bypass the
gate, or change the gate's behavior?
- PASS: approval gate behavior is unchanged or explicitly sanctioned
- FAIL: items could reach, skip, or be handled differently by the approval gate

**Q4 — Data model integrity**
Does this change alter `applied_jobs.json`, `ats_cache.json`, or any
other persistent state file in a way that is not backward-compatible?
- PASS: no state file structure changes, or changes are explicitly requested and backward-compatible
- FAIL: field names, types, or structures change in ways that could corrupt existing run state

**Q5 — Scope integrity**
Does this change do anything beyond what was explicitly requested?
- PASS: the change is exactly scoped to what was asked
- FAIL: adjacent code is modified, unrequested cleanup is included, or behavior changes silently beyond the stated task

## Output format

**All pass:**
```
PIPELINE REVIEW: PASS
Q1 Hard disqualifiers: PASS
Q2 Suppression/cooldown: PASS
Q3 Approval gate: PASS
Q4 Data model: PASS
Q5 Scope: PASS

Clear to commit.
```

**Any fail:**
```
PIPELINE REVIEW: FAIL
Q1 Hard disqualifiers: [PASS/FAIL] — [reason if FAIL]
Q2 Suppression/cooldown: [PASS/FAIL] — [reason if FAIL]
Q3 Approval gate: [PASS/FAIL] — [reason if FAIL]
Q4 Data model: [PASS/FAIL] — [reason if FAIL]
Q5 Scope: [PASS/FAIL] — [reason if FAIL]

BLOCKED. Resolve failing items before committing.
```

Do not hedge. Do not say "this is probably fine." If it fails, it fails.

## Non-negotiable constraints (fixed reference)

These cannot change without explicit escalation:
- Hard disqualifiers must not be weakened
- Location filtering must not be weakened
- Suppression/cooldown/company-state logic must not be weakened
- Approval gate behavior must not change silently
- No expansion into uncontrolled crawling
- Scoring/suppression/approval logic must not change unless explicitly in scope

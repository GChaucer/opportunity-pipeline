# Opportunity Pipeline

An operational AI pipeline for multi-source discovery, scoring,
suppression, and artifact generation — with human approval gates and
explicit constraint layers throughout.

The applied domain is my own job search, but the architecture is the
point of the project.

---

## What this is

Most AI workflow tooling is demo-grade: it runs once on clean data,
has no suppression logic, and assumes the user will catch bad output
manually. This pipeline is built to run repeatedly on a real dataset,
stay disciplined across sessions, and never take an irreversible action
without explicit operator approval.

The pipeline does discovery across multiple ATS sources, scores each
opportunity against a fixed profile using an LLM, filters against a
layered suppression model, and generates a complete artifact set for
each approved item. Every cycle ends at a human gate. Nothing past that
gate happens automatically.

The operating layer — behavioral contracts for the AI workers, pre-commit
review gates, session initialization ritual, spec-before-build discipline
— is what keeps the system from drifting as it evolves.

---

## Why I built this

Two reasons, one practical and one architectural.

**Practical:** Discovery and filtering in a job search are repetitive
and low-judgment. The work worth doing — deciding whether a role is
actually worth pursuing and crafting the right artifact for it — I
wanted to keep in my hands. The system handles the former so I can
focus on the latter.

**Architectural:** I wanted to build an AI workflow with real operational
constraints and see where it broke down. The interesting problems aren't
in the LLM call — they're in dedup across runs, suppression logic that
doesn't silently over-filter, rate limiting that holds under load, artifact
keying that doesn't sprawl, and a review gate that stays a gate. A job
search is a good forcing function because the data is messy, the sources
are inconsistent, and the cost of bad output is real.

---

## Pipeline architecture

```
ATS Discovery → Dedupe + Memory → Filtering / Suppression
    → LLM Signal Scoring → Human Approval Gate
        → Artifact Generation → Reports / Handoffs
```

**ATS Discovery** — Queries Greenhouse, Ashby, and Lever across three
named discovery lanes (preferred, candidate, and explore) with per-lane
caps to control noise and rotation.

**Dedupe + Memory** — Cross-references a local tracker and external
history before any item reaches scoring. Prevents re-processing across
runs.

**Filtering / Suppression** — Hard disqualifiers applied before LLM
calls. Cooldown and item-state logic suppresses sources on hold, in
cooldown, or explicitly muted.

**LLM Signal Scoring** — Gemini-based scoring against a fixed profile
and validated skill bank. Rate-limited to 60 calls per 4-hour rolling
window.

**Human Approval Gate** — The pipeline pauses before any action. No
artifact is generated without explicit operator approval. This is a
design constraint, not a limitation.

**Artifact Generation** — Role-specific output keyed by source and item
family to prevent sprawl. Updates refresh in place.

**Reports / Handoffs** — Per-run summaries with yield stats, suppression
counts, and approval queue.

---

## Key design decisions

### 1. Hard disqualifiers are not configurable at runtime

Filters and suppression states are enforced before any LLM call. They
cannot be weakened by a downstream prompt or by adding an item to a
watchlist. This prevents the pipeline from quietly drifting toward noise
as the target set expands.

*Why this matters:* In any AI system that filters or scores real-world
data, the safety logic has to be structurally upstream of the decision
layer. Configurable-at-runtime guardrails are not guardrails.

### 2. Three-lane discovery with per-lane caps

Discovery runs three named lanes: preferred (stable, no cap), candidate
(capped at 3 per run), and explore (capped at 2 per run, operator-rotated).
The caps prevent a single noisy source from flooding scoring. The lanes
make it explicit which sources are validated versus under evaluation.

*Why this matters:* Uncapped discovery in a pipeline that generates
artifacts per item creates compounding noise. The three-lane model keeps
throughput predictable while allowing controlled expansion.

### 3. The approval gate is a hard stop, not a soft default

The pipeline does not auto-approve on high scores or on previously approved
sources. Every cycle ends at a human-facing queue. This is enforced in
code, not by convention.

*Why this matters:* Automated systems that drift into auto-send are a
trust risk. Score and confidence signals are inputs to the operator, not
bypass conditions. The value of an approval gate is that it stays a gate.

### 4. Rate limiting is a first-class constraint

A rolling 60-call/4-hour limiter wraps all LLM calls and tracks usage
state across runs. The pipeline halts before it burns through a quota
silently.

*Why this matters:* LLM call costs compound fast in a pipeline that runs
repeatedly against a large corpus. Rate limiting is an operational
constraint that belongs in code, not in a README note.

### 5. Artifacts are keyed by source and item family

Output is organized by source and item family. Family-aware update logic
prevents multi-variant sprawl. Updates refresh in place rather than
accumulate.

*Why this matters:* Without an explicit keying model, repeated generative
output becomes unmanageable. This is the same artifact deduplication
problem that appears in any content or document pipeline.

---

## Operating layer

The pipeline's behavior is governed by operating artifacts that live
outside the source code. These keep the system disciplined across sessions,
model updates, and the natural drift that happens when a system evolves
incrementally.

### Behavioral contracts (`CLAUDE.md`)

A global-level and repo-level `CLAUDE.md` define how any AI worker
operating on this codebase should behave. These name specific constraints
that must not be weakened, define escalation triggers, and set a priority
order when tradeoffs arise.

See [`docs/claude-global.md`](docs/claude-global.md) and
[`docs/claude-pipeline.md`](docs/claude-pipeline.md) for the full contracts.

From the global contract:

```
## Priority Order
When tradeoffs exist, prefer:
1. correctness
2. clear reasoning
3. safe scope
4. maintainability
5. speed
Speed matters, but not more than getting the shape right.
```

```
## Trust-Sensitive / High-Stakes Work
For transaction-adjacent, financial, operational, or trust-sensitive surfaces:
- distinguish confirmed facts from inferred signals
- avoid overstating certainty
- prefer explicit uncertainty over false confidence
- make supporting evidence easy to inspect
- optimize for defensibility and user trust over novelty
```

```
## Default Safety / Restraint
Unless explicitly requested otherwise:
- do not automate irreversible actions
- do not weaken review gates
- do not silently expand permissions or access
- do not add background complexity for hypothetical future needs
- do not turn an experiment into a production commitment by accident
```

The repo-level contract names the specific files and logic paths that
are safety-critical:

```
## Safety-Critical Rules
Do not weaken these without explicit instruction:
  - hard disqualifiers
  - location filtering
  - suppression/cooldown/item-state logic
  - approval-gate safety
```

### Pre-commit gates

Two reusable Claude Code skills enforce a binary pass/fail gate before
any commit touching sensitive scope.

**`pipeline-review`** runs before any change to suppression logic,
scoring behavior, the approval gate, dedup, discovery, or data models.
Five questions, all must pass. See
[`docs/skills/pipeline-review.md`](docs/skills/pipeline-review.md).

**`strict-review`** is the global equivalent — a binary gate before
committing any change that touches safety controls, data models, or
external dependencies.

### Session initialization

Every work session begins with a five-step startup sequence before any
implementation or debugging. Encoded as a reusable skill, not a convention.
Enforces a known starting state rather than inheriting whatever was left
from the previous session. See
[`docs/skills/pipeline-session-start.md`](docs/skills/pipeline-session-start.md).

### Spec-before-build discipline

Non-trivial changes are preceded by a short written spec: context,
problem, why now, constraints, smallest safe slice, validation plan,
non-goals. The spec defines what "done" means before implementation
begins.

A `spec-writer` skill enforces this pattern. Output includes a required
final line — *implement now / observe longer / park it* — to prevent
implementation from starting before the right shape of the solution is
clear. See [`docs/skills/spec-writer.md`](docs/skills/spec-writer.md).

### Worktree-based parallel sessions

Feature work and exploratory changes run in named git worktrees. Each
worktree runs its own Claude Code session. This isolates experimental
work from the main branch, enables parallel exploration of competing
approaches, and prevents session context from bleeding between unrelated
tasks.

---

## What I'd improve next

- **Cooldown threshold calibration** — tiered cooldown logic is in place
  but thresholds are set by judgment, not observed run data. A few more
  runs would give empirical ground for tuning.
- **Live-form refresh** — some sources rotate their application questions.
  A lightweight sync check before the approval gate would catch
  mismatches before they matter.
- **Duplicate-title dedup** — a known bug in certain role-family detection
  paths. Narrowly fixable, not yet prioritized.
- **Artifact overwrite safety** — family-based update behavior exists but
  edge cases (same source, multiple role families in one run) need a
  targeted validation pass.
- **Automated pre-commit hooks** — the review gates are invoked manually
  as skills. Encoding them as Claude Code hooks would make them
  structurally automatic rather than convention-dependent.

---

## What's public / what stays private

This repo documents architecture and operating discipline. The full source
is not public — it contains personal tracker state, target data, and
profile content. What's shown here is verbatim from the actual operating
files.

---

## What this demonstrates

**AI workflow design** — designing an operational AI system with real
suppression, dedup, rate limiting, and a hard human gate. The interesting
problems are in the constraint layers, not the LLM call.

**Constraint-first architecture** — explicitly encoding what the system
must not do (weaken disqualifiers, bypass gates, auto-approve) and
enforcing those constraints structurally rather than by convention.

**Operating discipline** — behavioral contracts for AI workers, pre-commit
review gates, session initialization rituals, and spec-before-build
patterns. The operating layer is a first-class artifact, not an afterthought.

**Applied human-in-the-loop design** — a hard approval gate that stays
a gate. The system supports the decision; it does not make it.

The applied domain is job search. The system has been running on my own
search since early 2026, which means the operational constraints — noisy
sources, repeated runs against overlapping data, real cost implications
for bad output — are actual, not hypothetical.

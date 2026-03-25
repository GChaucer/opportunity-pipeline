# Pipeline Behavioral Contract (`CLAUDE.md`)

This file lives at the root of the pipeline repo. It specializes the
global contract for this specific codebase — naming the safety-critical
files, the hard constraints, and the runtime/experimental boundary.

---

# Worker Guardrails

Applies to interactive workers (Codex / Claude Code) in this repo.

## Operating Defaults

- ATS-only mode is the safe default.
- Production runtime is human-in-the-loop and should remain conservative.
- Keep changes narrowly scoped; avoid broad redesigns unless explicitly requested.

## Safety-Critical Rules

- Do not weaken these without explicit instruction:
  - hard disqualifiers
  - location filtering
  - suppression/cooldown/company-state logic
  - approval-gate safety
- Avoid destructive overwrite behavior unless explicit migration/backup logic exists.
- Validate behavior before commit/push.

## Work Style

- For non-trivial work, inspect the relevant files first and state a short plan before editing.
- Treat repo truth as authoritative; do not rely on generic assumptions when the code says otherwise.
- Prefer the smallest safe patch that preserves the current working pipeline.

## Bug-Fix Workflow

- When a bug is reported, first create a test, fixture, or deterministic validation step that reproduces it.
- Do not start implementation changes until the bug is reproducible.
- A fix is only accepted when the original reproduction passes after the change.
- Subagents may explore fixes, but the final acceptance gate is the original reproduction/test.
- Keep bug fixes narrowly scoped unless the user explicitly expands the task.

## Runtime vs Experimental Separation

- Keep experimental work isolated by default.
- Do not silently couple prototype paths into production runtime unless explicitly promoted with fallback/safety.

## Verification and Correction

- Do not mark work done until the relevant test, fixture, or validation step has been run, or the inability to run it has been stated clearly.
- If new evidence contradicts an earlier conclusion, correct the record explicitly before continuing.
- When using subagents or parallel exploration, treat their output as input to review, not as accepted truth.

## Delivery Expectations

- Preserve reliability, low-noise operation, and operator control.
- Add clear logs/summaries when changing refresh/regeneration paths.

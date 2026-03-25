# Skill: `pipeline-session-start`

A Claude Code skill that runs a five-step startup sequence at the
beginning of every pipeline work session. The purpose is to start
from a known state before any implementation or debugging begins.

Do not skip steps. Do not begin implementation before completing the
startup sequence.

---

## The startup sequence

### Step 1 — Confirm working directory
```bash
pwd
```
Confirm you are in the pipeline root directory. Stop if not.

### Step 2 — Review recent git history
```bash
git log --oneline -10
git status
```
Read the last 10 commits. Note:
- what changed recently
- any in-progress or incomplete work
- whether the working tree is clean

If the working tree is dirty in unexpected ways, stop and ask before
proceeding.

### Step 3 — Review current pipeline state
Read key state files to understand current run status:

- `applied_jobs.json` — note approximate counts by key (applied, viewed,
  processed, company_cooldown, company_states)
- `ats_cache.json` — note when it was last written and whether the cache
  is fresh or stale (6h TTL)

Do not modify these files. Read only.

### Step 4 — Check environment
```bash
echo $ANTHROPIC_API_KEY | head -c 10
```
Confirm the API key is set (non-empty output). If empty:
```bash
source .env
echo $ANTHROPIC_API_KEY | head -c 10
```
Do not proceed with any LLM-calling work until the key is confirmed set.

### Step 5 — State summary
Report back in this format before any work begins:

```
SESSION START SUMMARY
─────────────────────
Working directory: [path]
Git status: [clean / dirty — describe if dirty]
Recent changes: [1–2 sentence summary of last few commits]
applied_jobs.json: [approximate counts by status]
ats_cache.json: [last updated timestamp / fresh or stale]
API key: [set / not set]

Ready to proceed.
```

Or if anything needs attention:

```
SESSION START SUMMARY
─────────────────────
[fields above]

⚠ FLAG: [describe the issue — dirty tree, missing key, unexpected state, etc.]
Resolve before proceeding.
```

## After the startup sequence

Do not begin implementation until the summary is complete and no flags
are raised. If any flag is raised, address it explicitly before moving
to implementation work.

## Notes

- Run this at the start of every pipeline session, not just new work
- The startup takes under two minutes and prevents most "why did that
  change" debugging sessions
- Reference the session summary at the end of a session too — confirm
  the tree is clean and state files are as expected after changes

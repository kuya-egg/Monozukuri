# Decision trail

When work runs long or unattended, the user returns to a finished diff and no
way to see how it got there. A decision trail is a short log they can audit in
minutes. Use it for unattended runs, multi-phase work, and anything where
trusting the result requires trusting the choices behind it. Skip it for
ordinary tasks; the evidence ledger is enough.

## Format

One row per decision, newest last:

| Time | Step | Decision | Why | Evidence | Result |
| --- | --- | --- | --- | --- | --- |
| 14:05 | baseline | recorded 120 reference screenshots first | so any visual change shows up | `baseline/` | saved |
| 15:20 | styles | threw out the second attempt | its screenshots were blank | commit `1a2b3c4` | reverted |

- **Decision** and **Why** are plain sentences a teammate would say aloud.
- **Evidence** is a pointer: a commit, path, or command. Not a paragraph.
- **Result** is what was observed. `inconclusive` is allowed and is not a pass.

Log forks taken, checkpoints reached, reversals, blockers, and changes of plan.
Do not log routine actions.

## Rules

- Append only. Correct a wrong row with a new row that names it.
- Write each row when it happens, not from memory at the end.
- Keep it at `.monozukuri/state/<task>-trail.md` when that directory exists or
  the user agrees to one; otherwise in working notes, included in the final
  report. Commit it only if a reviewer needs it.

## Before handing back

Walk the trail against what happened: does every row point to something real,
and is any choice that shaped the result missing? For high or critical risk,
have a fresh reviewer read it for weak evidence and skipped checks. Then tell
the user which rows deserve their attention, or that none do.

## Relationship to other references

- `evidence-and-completion.md` is the summary of what is true at the end. The
  trail is how it got there.
- `task-state.md` records the position in the playbook for resuming.
- `keep-why.md` is where a decision goes when it outlives the task.

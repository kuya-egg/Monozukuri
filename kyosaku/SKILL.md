---
name: kyosaku
description: "Make several independent attempts at the same brief, judge them against criteria fixed in advance, keep the strongest as the base, and graft in the best of the rest. Use when one attempt would lock in the wrong shape: architecture, API or schema design, UI direction, naming, a hard algorithm, or requests like 'give me options' and 'let them compete'."
---

# Kyosaku

Kyosaku (競作) is several makers creating a work on the same theme so the
results can be judged side by side. In software, the first plausible design
tends to win only because it came first. Competing attempts show what it was
hiding. This is a Japanese-inspired engineering metaphor.

## Use this skill when

- the choice is hard to reverse and good answers could look very different;
- the user wants to compare directions before committing;
- there is no precedent in the codebase to follow; or
- a first attempt feels fine and nobody can say what it was compared with.

Do not use it for a bug with one correct fix, a change that follows an existing
pattern, or anything cheaper to redo than to run three times. `kanso` compares
options on paper; use kyosaku when they must exist to be judged.

## Outcome

- one synthesized result, verified;
- the base chosen and why;
- what was grafted in and from where; and
- what was rejected, so the question stays closed.

## Workflow

### 1. Fix the brief

Write one brief that every attempt receives unchanged: the goal, constraints,
what to produce, and what is out of scope. If the brief is vague, the attempts
will differ by accident. Run `gengoka` or `nemawashi` first.

### 2. Fix the criteria before seeing anything

Write three to six criteria that can be scored from the artifact, most
important first. "Handles a retry without a second charge" can be scored; "is
elegant" cannot. Do not show the criteria to the makers, or they will
write to the test. Any hard requirement belongs in the brief itself.

### 3. Make the attempts apart

Two or three is usual. Give each a fresh subagent and its own worktree or
directory, following `monozukuri-core/references/orchestration.md`. Send
independent attempts together. If the host offers different models, mix them.
For open design work, give each a different starting stance, such as "fewest
concepts" or "best first-time experience".

Each attempt returns its artifact, its key choice, and what it rejected.

Without subagents, make the attempts one after another. Finish and set aside
each before starting the next, make each start from a different premise, and
say that they were not independent.

### 4. Judge

Read every attempt completely. Run what can be run. Score criterion by
criterion with a reason for each score, not by overall impression. For high-risk
choices, have a fresh reviewer score them too, without knowing your pick.
Where you disagree, reread; one of you is wrong or the criterion is vague.

If the criteria are about taste, present the attempts with your recommendation
and let the user choose.

### 5. Choose one base

Take the attempt the next maintainer could extend most safely. On a tie, take
the smaller one. Do not average: half of one design joined to half of another
is a third design nobody tested.

### 6. Graft

Go through each losing attempt once more and take the one or two ideas that
are clearly better than the base. Rework each to fit the base's structure
instead of pasting it.

- If all attempts agree, that is strong evidence. Take the shared shape and
  graft nothing.
- If they answer different questions, the brief was unclear. Fix it and rerun.

### 7. Verify the result

Grafting makes something new. Verify the combined result itself; the attempts'
own checks no longer count. Then clean up the losing worktrees.

## Evidence standard

Report scores with the observation behind them. Name any attempt that failed or
dropped out. State the number of attempts and whether they were independent.

## Boundaries

- Do not change the criteria after reading the attempts without saying so.
- Do not run a competition to avoid making a decision.
- Do not keep the losing code in the codebase as an option or a flag.
- Do not hide the cost: three attempts use roughly three times the work.

## Handoff

Record a significant choice as a decision (`monozukuri-core/references/keep-why.md`).
Continue with `kata` to build on the base, or `ginmi` when the winner should be
attacked before it ships.

If a referenced skill is not installed, apply its named lens inline instead of
trying to invoke it.

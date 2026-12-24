---
name: tmfv-review-fix-loop
description: Only when the user asks for it by name. Review and fix the current branch in rounds until the review returns zero hard findings, then hand leftover judgement calls to the user. Nothing is committed.
disable-model-invocation: true
---
# Review Fix Loop

Fixed point: the first argument, default `master`. Round cap: the second argument, default `3`.

Each round runs `tmfv-code-review`, the three-axis Standards + Spec + Quality review defined in that skill. A review command built into the harness is a different tool. Load `tmfv-code-review` — through the harness's skill mechanism, or by reading `../tmfv-code-review/SKILL.md` — and run its steps yourself: you are its lead, and its three read-only reviewers are the sub-agents, dispatched as that skill prescribes.

Runs review → fix → review in **rounds**. A round ends when its hard findings are fixed and tests are green. The loop ends **clean** when a round's review returns zero hard findings.

Reviewers always find something, so "zero findings" is never the target. The loop converges on hard findings only; judgement calls are the user's.

## Triage

The review tags every finding **hard** or **judgement** by its finding schema, and its `## Hard findings` list, already deduplicated across axes, is the round's work list. Judgement calls go to the log, not the fixes.

A hard finding you believe is a false positive becomes **rejected**: skip it, write one line of reasoning, and it counts as resolved for this round.

## Setup (once)

1. Pin the fixed point and the round cap.
2. Resolve the spec source per `tmfv-code-review` step 2. Ask the user at most here; every round hands the answer over.

## Each round

1. Run `tmfv-code-review` steps 1–5 on the fixed point, with the spec source from Setup. Its diff is the working tree against the merge-base, so uncommitted fixes from earlier rounds are reviewed. Give its reviewers only what the skill prescribes, and nothing from earlier rounds; a fresh reviewer is the point. Its step 6 does not run: the loop owns the fixes.
2. Fix every hard finding, then run the tests covering the touched files. Done when every hard finding is fixed or rejected, and those tests are green.
3. Log the round: each finding fixed (file:line, one line), each rejected (with reasoning), each judgement call.

## Stop

Stop at the first of these and say which one fired:

- **Clean**: the round's review returned zero hard findings.
- **Cap**: the round cap is reached.
- **Ping-pong**: a finding fixed or rejected in an earlier round comes back. Leave the code as it is and report both sides.
- **Red**: tests stay red after two fix attempts. Leave the code in its last state and report the failing test with its first error line.

Everything stays uncommitted; the user commits.

## Report

1. The stop reason, plus hard findings fixed per round (e.g. `5 → 2 → 0`).
2. Fixed, grouped by round: file:line, source axis, and one line each.
3. Rejected and ping-pong items, with reasoning.
4. Judgement calls from the final round, ranked by severity, so the user can pick which to take.

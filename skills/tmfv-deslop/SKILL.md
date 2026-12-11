---
name: tmfv-deslop
description: Only when the user asks for it by name. Remove AI-generated code slop and clean up code style.
disable-model-invocation: true
---

# Remove AI code slop

Check the diff against the fixed point and remove AI-generated slop introduced in the branch. Leave the edits uncommitted.

Fixed point: the first argument, default `master`.

## Steps

1. Pin the fixed point and confirm it resolves (`git rev-parse <fixed-point>`). The diff is the working tree against the merge-base: `git diff $(git merge-base <fixed-point> HEAD)`. Read each changed file in full, plus untracked files shown by `git status --porcelain`. Done when the fixed point resolves. An empty diff and no untracked files ends the skill: say there is nothing to strip.

2. Mark slop the diff introduced, using the Focus Areas below. Done when every added or untracked line has been checked and each hit is named.

3. Remove each hit. The Guardrails below bound the edit. Done when a fresh diff against the same merge-base shows none of the hits from step 2.

4. Summarize in Russian. Keep code identifiers in English. Length is the third Guardrail. Done when the summary names what was removed and states that behavior is unchanged.

## Focus Areas

- Extra comments that are unnecessary or inconsistent with local style
- Defensive checks or try/catch blocks that are abnormal for trusted code paths
- Casts to `any` used only to bypass type issues
- Deeply nested code that should be simplified with early returns
- Other patterns inconsistent with the file and surrounding codebase

## Guardrails

- Keep behavior unchanged unless fixing a clear bug.
- Prefer minimal, focused edits over broad rewrites.
- Keep the final summary concise (1-3 sentences).

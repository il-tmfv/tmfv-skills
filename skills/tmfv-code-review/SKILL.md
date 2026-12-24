---
name: tmfv-code-review
description: 'Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to "review since X", or wants their changes checked for bugs, security risks or SOLID violations. Reviews the diff since a fixed point along three axes — Standards, Spec, Quality — in parallel sub-agents, and reports them side by side.'
---
Three-axis review of the diff between a fixed point and the working tree:

- **Standards**: does the code conform to this repo's documented coding standards and the smell catalogue?
- **Spec**: does the code faithfully implement the originating spec or ticket?
- **Quality**: does the code hold up — bugs, security, reliability, design (SOLID), dead code?

Each axis runs as its own **read-only sub-agent** so the axes don't pollute each other's context. The agent running this skill is the **lead**: it prepares the inputs, dispatches the three reviewers, and aggregates their reports. A skill that runs this review (such as `tmfv-review-fix-loop`) is the lead itself, so the reviewers are never nested a level deeper.

Sub-agents here are **capabilities**, not type names: dispatch each through the harness's sub-agent mechanism, with the type picked by what it may do and a fresh context window. A harness without sub-agents: run that step inline as its own pass, and say so. All three reviewers are **read-only**; where the harness has a parallel-dispatch mechanism, use it for all of them in one call; otherwise one after the other.

The issue tracker is local markdown under `.tmfv/` in the repo root — hardcoded, no setup: specs in `.tmfv/specs/`, tickets in `.tmfv/tickets/`.

## Process

### 1. Pin the fixed point and write the diff

The fixed point is what the user or the calling skill named (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If none was named, ask for it. Confirm it resolves: `git rev-parse <fixed-point>`.

Run `git add -N` on untracked files the branch created, so they appear in the diff (intent-to-add: nothing is staged). The diff is the working tree against the merge-base, `git diff $(git merge-base <fixed-point> HEAD)`, so committed and uncommitted work are reviewed together.

Write the diff **plus the commit list** (`git log <fixed-point>..HEAD --oneline`) to an artifact file (e.g. `/tmp/<feature>.diff`) and hand the reviewers that path: a read-only sub-agent may have no shell to run the diff itself, and a path keeps the diff out of the prompt in every harness. Over ~500 changed lines, open the artifact with the changed files grouped by module or feature area, so reviewers work through it in batches.

Done when the fixed point resolves and the artifact holds a non-empty diff. A bad ref or an empty diff ends the skill here, not inside three sub-agents: say so and ask whether the fixed point is right.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. A spec or ticket path the user or the calling skill passed — or its answer that there is none.
2. Spec files under `.tmfv/specs/` or tickets under `.tmfv/tickets/` matching the branch name, task number, or feature.
3. Legacy locations: a spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** reviewer is skipped and the report says "no spec available".

The spec feeds **all three** reviewers: Spec checks the diff against it; Standards and Quality read its decisions to tell a breach from a settled choice (_Review contract_). Beside the spec, note its tickets (`.tmfv/tickets/<spec basename>/`) and exploration notes (`.tmfv/notes/<spec basename>/`, plus what the spec links to — an API contract note, a mock report) when they exist.

Done when the spec source is pinned, or confirmed absent.

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list. Done when the list holds every such file.

### 4. Dispatch the three reviewers

Every reviewer's prompt includes:

- The path to the diff artifact from step 1 — the file path, never a diff command.
- The spec path from step 2 with the tickets and notes beside it, or a line saying there is no spec. For Standards and Quality it is **context, not a second spec review**: the spec's documented decisions, a ticket's **Boundaries** (the border the code was allowed to fill) and its `## Comments` (what the implementer settled on the way) tell a breach from a settled choice.
- The _Review contract_ and _Finding schema_ sections below, pasted in full.
- Its axis brief, ending with: "Write the report in Russian, in the shape the finding schema gives."

Reference files are named by their absolute path in this skill's directory; a reviewer that cannot read files gets their contents pasted instead.

**Standards** also gets the standards-source files from step 3 and `references/smells.md`. Brief: "Report (a) every place the diff breaches a documented standard: cite the standard (file + the rule); and (b) every catalogue smell you spot: name it and quote the hunk. Under 400 words."

**Spec** brief: "Report (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but are implemented wrongly, each with its closed trace. Quote the spec line for each finding. Under 400 words." Without a spec, Spec is skipped and the other two run as written.

**Quality** also gets the four checklists in `references/expert/`. Brief: "Work the checklists against the changed lines: design and SOLID (`solid-checklist.md`); removal candidates — code the diff made unused or redundant, split into safe delete now and defer with a plan (`removal-plan.md`); security and reliability, races included, each with its exploitability and impact (`security-checklist.md`); error handling, performance and boundary conditions (`code-quality-checklist.md`). Propose minimal, safe fixes, and an incremental plan for a non-trivial refactor. Under 400 words."

Done when every dispatched reviewer has reported.

### 5. Aggregate

The report, in this order:

1. `**Вердикт**: REQUEST_CHANGES` when any finding is hard, `COMMENT` when all are judgement calls, `APPROVE` when there are none.
2. The axis reports under `## Standards`, `## Spec` and `## Quality`, verbatim or lightly cleaned. Findings stay inside their axis and keep their order, because the axes are deliberately separate (see _Why three axes_).
3. `## Hard findings`: every hard finding, one line each (`path:line` — axis — what to fix), P0 first. The same issue raised by two axes is one line naming both. This list is what gets fixed; without hard findings it reads `Нет.`
4. A one-line summary: per axis, the hard and judgement counts and the worst issue _within that axis_. No single winner across axes: that's the reranking the separation exists to prevent.

The report is in **Russian**; keep code identifiers, file paths, quoted standard names, verdicts and severity tags in English. When the harness has an inline code-comment mechanism and the user asked for the review, also post each file-specific finding through it, in the format that mechanism expects.

### 6. Next steps — when the user asked for the review

Ask the user how to proceed, through the harness's structured question tool; otherwise as numbered markdown questions in chat, with the recommended answer:

1. Fix every hard finding (recommended).
2. Fix the P0 and P1 hard findings only.
3. Fix specific items the user names.
4. Change nothing.

Implement nothing until the user picks. When another skill runs this review, that skill owns what follows: hand it the step 5 report and stop there.

## Review contract

These rules bind every axis.

- **Diff scope.** A finding cites a line the diff adds or modifies. Read that changed file in full before judging the line. Code outside the diff is read only to close a trace, and is never itself a finding. On a batched diff, each batch obeys the same rule; group findings by logical feature, not file order.
- **Closed trace.** A finding that depends on a caller, a callee, or the other side of a boundary is ready only after that code is open and the path is finished. Ready means the trace shows the problem. A path that already handles it is not a finding; a path you cannot open goes under _not covered_.
- **The task's decisions override the standards.** The spec's documented decisions — Testing Decisions, Out of Scope, the API contracts and schema changes among the Implementation Decisions, the mock references — are settled for this change. Read them before flagging: a missing test is answered by the seam the Testing Decisions name, an "unused" column or parameter by the API contract or the sibling repository that consumes it, a missing error surface by the mock that draws it inline.
- **The repo overrides the catalogues.** Where a documented repo standard endorses something the smell catalogue or a checklist would flag, suppress the finding.
- **Tooling owns what it enforces.** Leave to the linter, formatter and type checker everything they already check.

## Finding schema

Every finding, on every axis, is one numbered entry:

``N. **[P1 · hard]** `path:line` — what is wrong — the evidence (the rule, the spec line, or the trace) — the fix``

**Severity** grades impact:

| Level | Impact |
|---|---|
| **P0** | security vulnerability, data loss, correctness bug |
| **P1** | logic error, a requirement delivered wrong, performance regression |
| **P2** | maintainability concern, smell, missed edge case of low reach |
| **P3** | style, naming, minor suggestion |

**Kind** grades what the finding rests on, independently of severity:

- **hard** (gets fixed): on Standards, a breach of a documented repo rule; on Spec, a requirement missing, partial or implemented wrongly; on Quality, a closed trace to a bug, a vulnerability, a race, data loss or a regression.
- **judgement** (the user decides): every catalogue smell on any axis — Fowler's on Standards, SOLID's on Quality — whatever its severity; Spec scope creep, which may be intentional; removal candidates; maintainability concerns.

An axis report is its numbered findings, or exactly `No issues found.`, followed by one coverage line: what was checked, what was not covered (files not read, traces not closed), and the residual risk.

## Why three axes

A change can pass one axis and fail another:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**
- Code that follows the conventions and the spec, while a closed trace shows it losing data → **Quality fail.**

Reporting them separately stops one axis from masking another. Standards and Quality read the spec too — not to check the diff against it, but because a documented decision settles whether a rule applies to this change. Whether the diff implements the spec stays the Spec axis.

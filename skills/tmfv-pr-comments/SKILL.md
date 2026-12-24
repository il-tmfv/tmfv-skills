---
name: tmfv-pr-comments
description: Only when the user asks for it by name. Work through reviewers' comments on the user's own pull request — judge each against the code and the task's artifacts, draft fixes and replies; applies and posts only what the user approves.
disable-model-invocation: true
---
Answers the review of a pull request the user wrote. The deliverable is a **draft**: per comment a verdict, a fix plan and a reply text, which the user reads, edits and approves. Code and PR change only in step 7, and only with what the user approved there.

**Approval gate.** Every edit to the code and every write to the PR — a reply, a comment, resolving a thread, a reaction, a commit, a push — waits for the user's explicit approval of that exact fix or text in this conversation. Until then the skill only reads. An edit after approval is a new draft and is approved again.

**Reply shape.** An inline comment is answered inline, as a reply in its thread. A review summary or a conversation comment is answered with a conversation comment that opens by quoting the part it answers (`> `) with a link to the original; a short reply to the one comment directly above it may skip the quote.

Talk to the user in **Russian**; keep code identifiers, file paths and severity tags in English. Reply texts are written in the language the PR's discussion uses.

Sub-agents here are **capabilities**, not type names: dispatch each through the harness's sub-agent mechanism, with the type picked by what it may do and a fresh context window. A harness without sub-agents: run that step inline as its own pass, and say so.

GitHub commands for every step live in [`references/github.md`](references/github.md).

## Steps

### 1. Pin the PR and the checkout

Take the PR link from the request; ask for it if absent. Fetch its metadata: title, body, author, state, base and head refs, head SHA, linked issues. Note the current GitHub user; a PR authored by someone else: say so and suggest `tmfv-review-pr`.

**Task key.** Resolve the task number — the internal tracker key, e.g. `core-123` — from the PR title, then its body, then its commit messages (`CORE-123` → `core-123`). One key found: take it. None, or several: ask the user through the harness's structured question tool (fallback: a numbered markdown question in chat, with the found keys as options). The key leads the draft file's name: `.tmfv/pr-comments/<task>-pr-<number>-<slug>.md` in the repo root.

**Checkout.** Fixes land in the user's working tree, so it must sit on the PR's head branch, level with `origin`, with no foreign uncommitted changes. Anything else: say what differs and ask how to proceed.

Done when the task key is known, the draft file exists, the PR is open, and the checkout is on the head branch at the head SHA.

### 2. Collect the comments

Gather all three kinds: inline review threads (with resolved and outdated flags and every reply), review summaries, and conversation comments. Mark each author **bot** or **human**.

The work list is every **open** item: an unresolved thread, or a summary or conversation comment with substance, whose last word is not the user's. Resolved threads, the user's own comments, and items the user already answered with no reviewer reaction after are listed as skipped, with the reason.

Done when every item is either on the work list, with its author, kind, location and full text, or listed as skipped.

### 3. Gather the task's artifacts

The context every verdict is judged against: the PR body and linked issues; the tracker ticket for the task key, where the harness can reach the tracker (an unreachable one is named with its link); under `.tmfv/`, the spec in `specs/` matching the task key or branch, its tickets in `tickets/<spec basename>/`, its notes in `notes/`, the ADRs in `adr/` and `GLOSSARY.md`; the repo's coding standards (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, `AGENTS.md` and the like).

Write the diff `git diff origin/<base>...HEAD` to an artifact file (e.g. `/tmp/pr-<number>.diff`).

Done when the artifact list holds every source found, each named as found or absent, and the diff artifact exists.

### 4. Analyze each comment

**Up to three items**: analyze them inline, one after another. **More than three**: dispatch one **read-only sub-agent** per item; where the harness has a parallel-dispatch mechanism, use it for all of them in one call; otherwise one after the other.

Each analysis — yours or a sub-agent's — gets the item's full text with its whole thread, its `path:line` and diff hunk, the diff artifact path, the artifact list from step 3 as paths, and the brief below pasted in full. A sub-agent's brief ends with: "Report in Russian, in the verdict shape."

> Judge the comment against the code at the head SHA: read the file it points at in full, and close every trace it depends on — open the caller, the callee, the other side of the boundary. Then check it against the task's artifacts: a comment that contradicts a documented decision of the spec, a ticket's Boundaries or an ADR is answered with that decision, not fixed.
>
> Verdict shape:
> - **Validity**: `верно`, `частично`, `неверно` or `шум` (a nit the linter owns, a restatement of the diff, a bot's generic advice), with the evidence — the trace, the spec line, the rule. A valid point gets a severity: P0 security, data loss, correctness; P1 logic error, requirement delivered wrong, regression; P2 maintainability, edge case of low reach; P3 style, naming.
> - **Status**: `открыто`, or `уже исправлено` when the head code no longer has the problem.
> - **Action**: `исправить` (fix and reply), `ответить` (reply only: explain, cite the decision, or disagree with the reason), `уточнить` (ask the reviewer a question when the trace cannot be closed), or `пропустить` (no reply needed).
> - **Fix** for `исправить`: the files and lines to change, and the change itself — a patch for a few lines, a precise description for more — plus the tests that cover it.
> - **Reply**: the exact text, in the PR discussion's language, short and concrete; for a fix, what changed.

Done when every work-list item has a verdict in that shape.

### 5. Reconcile

Read the verdicts side by side. Fixes touching the same lines merge into one change; fixes that contradict each other, or a fix that contradicts another comment's verdict, go to the user as a choice instead of a plan. Several comments raising one problem get one fix and replies that point to each other.

Done when the fix plan holds no overlaps or conflicts left unflagged.

### 6. Present the draft

Write the draft into the draft file under `## Черновик` and show it in chat:

1. **Сводка**: how many items, how many per action, the skipped ones with reasons.
2. **Комментарии**: per item, in PR order — author (bot/human), location with link, gist, validity with severity and evidence, action, the fix plan, and the reply text.
3. **Конфликты**: the choices from step 5.

Then ask the user, through the harness's structured question tool (fallback: numbered markdown questions in chat, each with its recommended answer): apply and post as drafted, edit (the user names items to change, drop or re-decide), or do nothing. Revise and show the changed items again until the user approves a final set or stops.

Done when the user has approved a final set of fixes and replies, or said to do nothing.

### 7. Apply the approved set

1. **Fixes.** Apply exactly the approved fixes in the checkout, then run the tests covering the touched files. Red after two attempts: stop, leave the code as it is, and report the failing test with its first error line. Nothing is committed: show the change summary and leave committing and pushing to the user.
2. **Replies.** Post the approved `ответить` and `уточнить` replies right away, in the reply shape above. Replies about a fix wait until the user says the fix is pushed; then post them with the commit SHA that carries it. Resolve a thread only where the user approved it.

Record `Применено` (files changed, test results) and `Опубликовано` (each reply's link) in the draft file and report both in chat.

Done when every approved fix is applied with its tests green, and every approved reply is posted and linked or waits on a push the user knows about — or the user said to do nothing.

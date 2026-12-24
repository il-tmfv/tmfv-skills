---
name: tmfv-review-pr
description: Only when the user asks for it by name. Review of someone else's pull request — description vs diff, existing comments, code — drafted as P0–P3 rated comments; posts only what the user approves.
disable-model-invocation: true
---
Review of a pull request someone else wrote. The deliverable is a **draft**: findings and comment texts the user reads, edits and approves. The PR itself changes only in step 8, and only with what the user approved there.

**Approval gate.** Every write to the PR — a review, an inline comment, a reply, an approve or request-changes event, resolving a thread, a reaction, a label, a commit — waits for the user's explicit approval of that exact text in this conversation. Until then the skill only reads. An edit after approval is a new draft and is approved again.

Talk to the user in **Russian**; keep code identifiers, file paths and severity tags in English. Comment texts meant for the PR are written in the language the PR's description and discussion use.

GitHub commands for every step live in [`references/github.md`](references/github.md).

## Steps

### 1. Pin the PR

Take the PR link or number from the request; ask for it if absent. Fetch its metadata: title, body, author, state, draft flag, base and head refs, head SHA, linked issues, commits, CI checks. Note who the current GitHub user is: their own earlier comments on this PR are a re-review to check, not someone else's opinion.

**Task key.** Resolve the task number — the internal tracker key this PR belongs to, e.g. `core-123`, `it-234` — from the PR title, then its body, then its commit messages (a bare key or a tracker link; `CORE-123` → `core-123`). One key found: take it. None, or several different ones: ask the user through the harness's structured question tool (fallback: a numbered markdown question in chat, with the found keys as options); the key is mandatory and leads the draft file's name.

Write the PR title, link, author and body verbatim, plus the text of every linked issue or ticket you can open (a tracker the harness can reach counts; an unreachable one is named with its link), into `## Описание PR` of the draft file `.tmfv/reviews/<task>-pr-<number>-<slug>.md` in the repo root of the main checkout.

**CI is a readiness marker.** Record the overall state of the head SHA's checks — passed, failed or pending — and the names of the failed checks. The state is all you take: why a check failed stays out of this review. A failed or pending CI means the PR is not quite ready for review; it heads the step 7 summary.

Done when the metadata and the CI state are fetched, the task key is known, the draft file exists with `## Описание PR` filled, and the PR is open. A merged or closed PR: say so and ask whether to continue.

### 2. Get the code

Check out the PR head into a **separate git worktree** under a temp directory, detached at the head SHA, so the user's checkout and branch stay as they are. Fetch the base branch too; the fixed point is `origin/<base>`. When the PR belongs to a repository other than the working directory's, ask for its local checkout; without one, clone it into a temp directory.

Done when the worktree sits at the PR head SHA and `git merge-base origin/<base> HEAD` resolves inside it.

### 3. Collect the existing review

Gather all three kinds of feedback: review summaries (with their event: approved, changes requested, commented), inline review threads (with resolved and outdated flags and every reply), and conversation comments on the PR. Mark each author **bot** or **human**.

Done when every thread and comment is listed with its author, kind, location and state.

### 4. Check the description against the diff

Read the description as a list of claims — what changed, why, how it was tested — and match each claim to the diff:

- **claimed, not in the diff** — promised work that is missing or partial;
- **in the diff, not claimed** — changes the description never mentions (scope creep, a hidden migration, a config change, a dependency bump);
- **claimed differently** — the diff does something other than the description says;
- **missing parts** — no description at all, no test plan, no link to the task, no screenshots for a UI change, no rollout note for a migration or a flag.

Done when every claim is matched or flagged, and every changed file is either covered by a claim or flagged as unclaimed.

### 5. Review the code

Load `tmfv-code-review` — through the harness's skill mechanism, or by reading `../tmfv-code-review/SKILL.md` — and run its steps 1–5 yourself as its lead, inside the worktree from step 2: fixed point `origin/<base>`; spec source `## Описание PR` of the draft file, plus the repo's own `.tmfv/` spec when the PR's task has one. Its step 6 does not run: this skill owns what follows.

Done when you hold its step 5 report.

### 6. Audit the existing comments

For every thread and comment from step 3, decide two things, each against the code at the head SHA:

- **Validity**: `верно`, `частично`, `неверно` or `шум` (formatting nits a linter owns, restating the diff, a bot's generic advice). A valid comment gets a severity from the finding schema of `tmfv-code-review`. Judge a bot's comment by the same closed-trace rule as a human's.
- **Status**: `исправлено` (the head code no longer has the problem — the resolved flag alone proves nothing), `отвечено` (the author replied; say whether the reply holds up), `открыто` (no fix, no reply), `устарело` (the line is gone for an unrelated reason).

Then a proposed action: nothing, reply (agree, dispute with the reason, ask the author to finish the fix), or support. Merge each of your step 5 findings that an existing thread already raises into that thread's action instead of a new comment.

Done when every thread and comment has validity, status and action.

### 7. Present the draft

Write the full draft into the draft file under `## Черновик ревью` and show it in chat:

1. **Сводка**: the CI state first — a failed or pending CI as «PR не готов к ревью: CI …» with the failed check names — then what the PR does in two lines, and the proposed review event — `REQUEST_CHANGES` when a P0 or P1 hard finding stands, otherwise `COMMENT`; `APPROVE` only when the user picks it.
2. **Описание vs изменения**: the step 4 flags.
3. **Существующие комментарии**: a table — author (bot/human), location, gist, validity with severity, status, proposed action with the reply text.
4. **Новые замечания**: numbered, P0 first, each in the finding schema of `tmfv-code-review` and followed by the exact comment text for the PR: `path:line`, the problem, why it matters, the fix — a suggestion block where the fix is a few lines. An unclosable trace becomes a question to the author, not an assertion.
5. **Текст общего комментария** to the review.

Then ask the user, through the harness's structured question tool (fallback: numbered markdown questions in chat, each with its recommended answer): post as drafted, edit (the user names items to change, drop or re-rate), or post nothing. Revise and show the changed items again until the user approves a final set or stops.

Done when the user has approved a final set of comments, replies and the review event, or said to post nothing.

### 8. Post the approved set

Post exactly the approved set, as **one review** carrying the inline comments, the summary and the event, so the author gets one notification; replies to existing threads go out as replies. Then report each posted item's link. Record `Опубликовано` with the links in the draft file.

Remove the worktree from step 2 once the user is done with the PR.

Done when every approved item is posted and linked, or the user said to post nothing, and the worktree is removed.

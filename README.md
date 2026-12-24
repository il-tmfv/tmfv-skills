# tmfv-skills

A collection of `tmfv-*` engineering skills for coding agents. Derived from Matt Pocock's skills (v1.3.2) with overrides baked in, plus original ones. Evolved independently from here — Pocock's sync is not used.

## Install

With the GitHub CLI (`gh skill` is in preview):

```bash
# all skills, user scope, pick the agent interactively
gh skill install il-tmfv/tmfv-skills --all --scope user

# or one skill for a specific agent (here: pi)
gh skill install il-tmfv/tmfv-skills tmfv-to-spec --agent pi --scope user
```

Omit `--scope user` to install into the current repository at project scope. `gh skill update --all` updates installed skills. Without `gh`, point the agent's skills directory at `skills/<name>` (a symlink works where the agent follows symlinks).

## Skills in other harnesses

The skills are harness-agnostic. Each names what a step needs — a read-only or full-tool sub-agent, a structured question, another skill to load — and carries a fallback for a harness without it; no tool names, sub-agent types or harness commands inside. User-invoked skills keep `disable-model-invocation: true` (pi, Claude Code) and open their description with "Only when the user asks for it by name.", the guard where that key is ignored (ZCode). The `.tmfv/` convention holds in every harness. Rules for writing one: `skills/tmfv-writing-for-agents/SKILL-MECHANICS.md`.

## Names

Every skill carries the `tmfv-` prefix, so nothing collides with other sources.

## `.tmfv/` convention (hardcoded)

All agent working files live under `.tmfv/` in the repo root of the target project. `.tmfv/` is gitignored globally. No setup skill, no per-repo config.

| Path | What |
|---|---|
| `.tmfv/GLOSSARY.md` | domain glossary (`tmfv-domain-modeling`) |
| `.tmfv/adr/` | ADRs (`tmfv-domain-modeling`) |
| `.tmfv/specs/<task>-<slug>.md` | specs (`tmfv-to-spec`) |
| `.tmfv/tickets/<task>-<slug>/` | tickets (`tmfv-to-tickets`, closed by `tmfv-implement-spec`) |
| `.tmfv/notes/` | exploration notes (`tmfv-implement-spec`, subdirs named after the spec), research and QA notes (`tmfv-research`, flat `<task>-<topic>-research.md`) |
| `.tmfv/qa/` | manual QA instructions (`tmfv-qa-guide`, `<task>-<slug>.md`) |
| `.tmfv/handoffs/` | conversation handoffs (`tmfv-handoff`, `<YYYY-MM-DD>-<slug>.md`) |
| `.tmfv/scripts/` | console scripts (`tmfv-console-script`, `<task>-<slug>.rb` / `.exs`) |
| `.tmfv/pr/` | PR bodies (`tmfv-pr`) |
| `.tmfv/reviews/` | drafts of reviews of other people's PRs (`tmfv-review-pr`, `<task>-pr-<number>-<slug>.md`) |
| `.tmfv/pr-comments/` | drafts of answers to the review of your own PR (`tmfv-pr-comments`, `<task>-pr-<number>-<slug>.md`) |

Task artifacts always start with the task number (tracker key, e.g. `core-2401`): `core-2401-push-limit.md`, `core-2401-push-limit/01-schema.md`. If the number isn't in context, the skill asks for it — the prefix is never omitted.

## Skills

- `tmfv-to-spec` — conversation → spec in `.tmfv/specs/`
- `tmfv-to-tickets` — spec → tracer-bullet tickets in `.tmfv/tickets/`
- `tmfv-validate-spec` — read-only pre-flight of a spec and its tickets against the real code and the repo's rules before an implementer reads a ticket; findings by severity, no edits
- `tmfv-implement` — implement a spec/ticket; affected tests only, no commits
- `tmfv-implement-spec` — task-graph execution as a queue: one implementer subagent per ticket, one after the other, on a single integration branch in the main checkout
- `tmfv-review-fix-loop` — review→fix rounds with `tmfv-code-review` until zero hard findings; nothing committed
- `tmfv-code-review` — three-axis review (Standards + Spec + Quality: bugs, security, SOLID, dead code); every finding tagged P0–P3 and hard/judgement
- `tmfv-review-pr` — review of someone else's PR: description vs diff, audit of existing bot and human comments, code via `tmfv-code-review`; drafts P0–P3 rated comments and posts only what the user approves → `.tmfv/reviews/`
- `tmfv-pr-comments` — answer the review of your own PR: each comment judged against the code and the task's artifacts (a sub-agent per comment when there are more than three), fixes and replies drafted, inline comments answered inline; applies and posts only what the user approves, nothing committed → `.tmfv/pr-comments/`
- `tmfv-deslop` — strip AI slop from the branch diff; behavior unchanged
- `tmfv-grilling` — relentless interview over a design tree
- `tmfv-grill-with-docs` — grilling + domain modeling
- `tmfv-domain-modeling` — glossary + ADRs in `.tmfv/`
- `tmfv-tdd` — red→green reference
- `tmfv-research` — background research against primary sources → `.tmfv/notes/`
- `tmfv-handoff` — conversation compaction for the next agent → `.tmfv/handoffs/`
- `tmfv-pr` — PR body template, always in Russian → `.tmfv/pr/`
- `tmfv-qa-guide` — manual QA instruction in Russian from PRs + `.tmfv/` artifacts → `.tmfv/qa/`
- `tmfv-writing-for-agents` — reference for writing agent-consumed docs (skills, `AGENTS.md`); `SKILL-MECHANICS.md` for invocation choice, frontmatter across harnesses and the harness-agnostic rules
- `tmfv-add-skill` — create a new harness-agnostic `tmfv-*` skill (`.tmfv/` stays hardcoded)
- `tmfv-retro` — retrospective on a coding session
- `tmfv-console-script` — paste-safe Ruby/Elixir scripts for Rails console (IRB/Pry) and IEx: dry run, rollback, idempotent scope, batching → `.tmfv/scripts/`

## Updating

Edit files under `skills/`, commit; run `gh skill update` where the skills are installed.

---
name: tmfv-add-skill
description: Use when the user says "add a skill", "create a skill", "vendor a skill into the collection", or wants a new `tmfv-` skill. Writes `skills/tmfv-<base>/SKILL.md` in the checkout of the `il-tmfv/tmfv-skills` collection, found from any working directory, from inputs the user provides.
---

The collection is the git repository `il-tmfv/tmfv-skills`, the source `gh skill` installs from. Its local clone is the **checkout**, and it is where this skill writes, whatever project the session runs in; an installed copy, such as the directory the harness loaded this skill from, is what `gh skill update` overwrites. Skills live in `skills/tmfv-<base>/SKILL.md`; every name carries the `tmfv-` prefix.

Every skill in the collection is **harness-agnostic**: one file, run by any harness. What stays hardcoded is the collection's own contract: `.tmfv/` in the repo root for every artifact the skill writes, the `tmfv-` prefix, the artifact names.

Write the skill following the reference in `tmfv-writing-for-agents` (pointers, hierarchy, completion criteria), pick the invocation mode per its `SKILL-MECHANICS.md`, and keep it portable per its *Harness portability* rules.

## Steps

1. **Locate the checkout.** Take the first that holds: the repository containing the working directory, when its `origin` remote (`git remote get-url origin`) names `il-tmfv/tmfv-skills`; otherwise a repository under the home directory, to a depth of four, whose `origin` does:

   ```bash
   find ~ -maxdepth 4 -name .git 2>/dev/null | sed 's|/\.git$||' | while read -r d; do git -C "$d" remote get-url origin 2>/dev/null | grep -q tmfv-skills && echo "$d"; done
   ```

   One hit is the checkout. With none or several, ask which directory is the checkout, through the harness's structured question tool (fallback: a numbered markdown question in chat, with your recommended answer).

   Done when one directory is named and it contains `skills/tmfv-writing-for-agents/SKILL.md`.

2. **Collect inputs.** From the user's request, and only asking for what is missing:
   - base name (strip/add `tmfv-` so the final name is `tmfv-<base>`)
   - what the skill does (purpose, one line)
   - trigger branches: distinct cases where the agent should fire it
   - body: steps and/or reference; for a vendored skill, the source URL
   - invocation: model-invoked (default) or user-invoked
   - artifacts: every file the skill writes, with its `.tmfv/` path and name; "none" for a skill that writes nothing

   Done when all six are known.

3. **Write the skill.** Create `skills/tmfv-<base>/SKILL.md` in the checkout with frontmatter per `SKILL-MECHANICS.md`: `name: tmfv-<base>`, and a `description` that is model-facing with the trigger branches first (model-invoked), or human-facing and one line (user-invoked). In the body, each step names the **capability** it needs — a sub-agent by what it may do, a structured question, another skill to load — and a harness-dependent step carries its fallback in the same breath. Vendor source material with overrides baked in and its harness specifics translated to capabilities: a tool name or sub-agent type from the source is rewritten, never copied. Don't fork behavior per repo or per harness. Extra reference goes in sibling files, linked with relative paths.

   Done when the file exists and its body follows `tmfv-writing-for-agents` and `SKILL-MECHANICS.md`.

4. **Verify.** Name is unique across the checkout's `skills/`; frontmatter YAML parses; `name` matches the directory; relative links resolve; the body names no tool, sub-agent type, tool parameter or harness command (`ask_user`, `agent: "worker"`, `AskUserQuestion`, `/reload` are the usual leftovers) — each one becomes a capability with its fallback.

   Done when all checks pass.

5. **Report.** Print the path in the checkout and one line on what the skill does, then the publish steps for the user to run: commit and push the checkout, install as its `README.md` *Install* section says, reload the session — the harness now lists the skill.

   Done when the user has the path.

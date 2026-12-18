---
name: tmfv-pr
description: Only when the user asks for it by name. Write the PR body for the branch: always in Russian, saved to .tmfv/pr/.
disable-model-invocation: true
---
Always write the PR body **in Russian**. Keep code identifiers, file paths, and diagram labels untranslated.

Save the finished body to `.tmfv/pr/<task>-<slug>.md` in the repo root — hardcoded, no setup (`.tmfv/` is gitignored globally). This overrides any instruction to write PR bodies to the OS temp dir: the draft stays with the project, survives reboots, and is findable later. The task key (tracker key, e.g. `core-2401`) leads the name — take it from the branch name, ticket reference, or conversation, and use the feature slug alone when no task key exists.

Use this template for writing the PR body:

```markdown
## Summary

<one sentence: what will be different for the user — an outcome, not a mechanism>

<bugfix only — **Cause:** why it broke, one sentence>

<diagram, diff-sketch, or tree>

<a real fork existed — **Chosen over:** rejected option, why not; price accepted>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## Sections

Skip all preambles and keep prose brief. Use the user's domain language from `.tmfv/GLOSSARY.md`.

### Summary

Open with one sentence on what will be different for the user — an outcome, not a mechanism ("a long report no longer freezes the cabinet", not "assembly moved to a background job").

**Cause** — bugfix only: the observed reason it broke, one sentence. The diff shows what changed; the cause shows why that was the thing to change.

**Chosen over** — when the task or the diff shows a real fork, close `Summary` with it: the rejected option and why, plus the price accepted. One or two lines, or a mini-table of options with pluses and minuses. No real fork — one line saying so.

Then pick the smallest view that makes the key point clear.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow with Mermaid:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->UI: stream result
```

GitHub-safe syntax in a PR body: the verb goes on the edge — `User -- "chooses a command" --> UI` — and every node is quoted — `Cron["Cron on the 1st"]`. The `A -->|text| B` form loses its `>` in a PR body and the diagram dies with a lexical error.

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### Guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed to answer the user's current question or the options to resolve the current discussion point.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the user.

### Evidence

Concrete evidence that the change works. Show a before and after.

Screenshots are S-tier - when the environment is set up for it and the change is visual.

Execution-based evidence is A-tier. Test results, console output. Show the exact test that now fails and passes, using pseudocode.

### Merge Danger

Describe whether it's a one-way or two-way door. You can walk back through two-way doors, but not one-way doors. A PR that is cheap to roll back is lower risk. Changes that involve destructive actions or hard-to-reverse decisions are one-way doors.

The blast radius is the potential impact or scope of the changes introduced by this PR. Consider all possibilities. Examples are layout shift, breakages for consumers, mobile responsiveness, etc.

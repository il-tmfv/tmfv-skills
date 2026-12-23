---
name: tmfv-delegation
description: Delegating implementation work to a sub-agent — any writing task you hand off, whatever its size — runs through this skill — a full-tool sub-agent with a role file as its prompt. senior-worker for a change that crosses layers which must agree (service + endpoint + migration, context + schema + controller), locks, transactions, idempotency, hand-run commands that change DB state, or a bug a cheap model failed to fix; figma-worker for Figma/frontend design implementation — layouts, design-to-code, Code Connect, Tailwind UI.
---
Sub-agents here are **capabilities**, not type names: dispatch each through the harness's sub-agent mechanism, with the type picked by what it may do and a fresh context window. A harness without sub-agents: run that step inline as its own pass, and say so.

Two roles, each a **role file** in this directory whose text becomes the child's first message: [`senior-worker.md`](senior-worker.md), the implementer for work too hard or too risky for a cheap model; [`figma-worker.md`](figma-worker.md), the designer for Figma and frontend work. A child here is a **full-tools** sub-agent: it reads, edits, runs commands, and asks its parent. The lead that dispatched it stays the decision authority and the only one talking to the user.

Both roles run on **this session's model**. A cheap model is for mechanical work — reading, listing, summarising — and neither role is mechanical: the model that writes the change is the one that reviews it.

## Steps

### 1. Pick the role

Reaching this skill **is** the decision to delegate — the user named it, or the task met a trigger; what follows chooses how, not whether.

- **figma-worker** — a Figma layout, design-to-code, Code Connect mappings, Tailwind UI.
- **senior-worker** — every other task that writes: a change across layers that must agree, locks, transactions, idempotency or data-rewriting migrations, hand-run commands that change DB state, a bug a cheap model already failed to fix — down to a small change delegated on request.

A task that needs both is two dispatches in their own lanes; the one that lands second gets the first's outcome in its task block.

Done when one role file is named.

### 2. Write the task block

The goal in one or two sentences; the **entry points** — paths, the ticket or spec under `.tmfv/`, the seams and symbols to start from; the **constraints** — what stays untouched, which tests to run, the repo rules that bind this task. Communication to and from the child is sparse: a pointer to a document beats its copy, and the role file already carries the working rules, so the task block carries only what this run changes.

Done when the entry points are named, so the child needs no broad search to start.

### 3. Assemble the prompt

The role file's text **verbatim**, then `## Task`, then the task block. Read it back as the child will read it: fresh context, nothing behind it.

Done when every sentence stands on its own — none refers to "above", to the conversation, or to something only the lead knows.

### 4. Dispatch

A **full-tools** sub-agent, **in the background** — where sub-agents run only in the foreground, wait for its report, and say so — on this session's model: where the harness has a model choice, that is its default; a cheap one is the wrong pick here. Keep it **addressable** after its report — resident, or resumable through its session — so a question or a follow-up lands in the same context instead of a fresh one that reads everything again; where the harness keeps neither, a follow-up is a fresh child with the previous report and the answer in its task block.

Done when its **handle** is written down — the id of the addressable child, or the session path to resume; the report itself where the harness keeps neither.

### 5. Handle the report

The role's report shape: *Implemented / Changed / Validation / Open risks / Recommended next step*. Three ways it goes:

- **A question that needs a decision** — answer on the channel the question came by, and wait; the child continues in its context. One that arrived in the report instead goes back as the step-4 follow-up.
- **Accepted** — release the child: stop it through the harness's sub-agent mechanism, so it holds no process.
- **Not the shape, or no changes where the task expected them** — send it back with what is missing. The role file bars a success summary without changes, so this is a defect of the run; read the second report the same way.

Done when the report is accepted or sent back.

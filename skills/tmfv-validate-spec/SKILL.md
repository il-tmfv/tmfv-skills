---
name: tmfv-validate-spec
description: Only when the user asks for it by name. Read-only pre-flight between tmfv-to-tickets and tmfv-implement-spec — checks a spec and its tickets against the real code and the repo's rules before an implementer reads them, and reports findings by severity; fixes stay with the ticket author.
disable-model-invocation: true
---
# Validate Spec

A spec and its tickets are **claims about the repo**: the files, symbols, props, namespaces and routes they cite, the prior art they lean on, the behaviour they describe as current, and where each new piece of code goes. A fresh-context implementer trusts every one of them. This skill settles each claim against the real code and the repo's rules **before an implementer reads a ticket** — the pre-flight between `tmfv-to-tickets`, which writes the tickets, and `tmfv-implement-spec`, which dispatches them. One stale claim costs a scout pass; Boundaries that omit a module a deliverable needs put that code in the nearest file the ticket lists, where the review later finds the violation.

Read-only throughout: the check opens files and searches code, and edits nothing — code, spec, tickets or notes. Its output is a findings list; fixes belong to the ticket author or the lead, who rerun the check after fixing. The tickets go to an implementer when a rerun has no Blocker or Major left.

The tracker is local markdown under `.tmfv/` in the repo root — hardcoded, no setup: the spec in `.tmfv/specs/<task>-<slug>.md`, its tickets in `.tmfv/tickets/<task>-<slug>/`, notes under `.tmfv/notes/`.

Sub-agents here are **capabilities**, not type names: dispatch each through the harness's sub-agent mechanism, with the type picked by what it may do and a fresh context window. A harness without sub-agents: run that step inline as its own pass, and say so. One role: an **explorer** (read-only) that settles the claims of one ticket; where the harness has a parallel-dispatch mechanism, dispatch one per ticket in a single call; otherwise one after the other.

## Process

### 1. Collect the documents

Take the spec path the user passed; without one, the spec under `.tmfv/specs/` matching the branch name or task number — or ask. Around it: every ticket in its tickets directory; the notes the spec and the tickets link to (an API contract, a mock report, an ADR, a prototype); and the **placement rules** — the root `AGENTS.md` and the nested `AGENTS.md` of every directory the documents cite, plus `CODING_STANDARDS.md` / `CONTRIBUTING.md` where they exist. A spec that spans repositories (a section titled with a sibling repo's name) takes that repo's code and rules from its own checkout.

Done when every document is on the list with the repo it lives in. A link that opens nowhere is the first finding.

### 2. Settle the claims against the code

Go through the spec and every ticket and list each **claim about the repo**:

- **Anchors** — every backticked path, module, class, function, component, prop, route, locale key, migration.
- **Prior art** — "as in `X`", "the pattern of `X`", "what `X` does today".
- **Current behaviour** — what the documents say the code does now.
- **New files** — what the ticket says it creates.

Then open the code and settle each one. Three outcomes:

- **Holds** — the code shows what the document says.
- **Contradicts** — the file or symbol is missing; the name differs (a prop, a namespace level, an arity); the cited precedent lacks the property attributed to it (`Sbp.jsx` named as a `QRCode type="svg"` precedent and containing none); the behaviour differs from the one stated.
- **Unverified** — the claim is about a repo or branch not on this machine: listed, never counted as confirmed.

A file the ticket creates passes when the ticket announces it as new; a path that exists nowhere and nobody announces is a finding.

This is the explorer's pass: one sub-agent per ticket, each given the spec, its ticket, the repos and the brief — "List every claim about the repo in the ticket and in the spec sections it cites. For each: the quote, the `file:line` that settles it, and holds / contradicts / unverified. A claim without its evidence is not settled."

Done when every claim has an outcome with its evidence: the `file:line` or the quote that settles it.

### 3. Hold each ticket's Boundaries against the placement rules

Take what the ticket's **What to build** delivers and what its **Boundaries** name, and compare where the ticket puts the code with where the repo's rules put it. Read the rule files in the ticket's path from the root down: a nested `AGENTS.md` refines its parent, and a rule with a stated exception ("offer to migrate, ask first") applies with the exception. Three finding shapes:

- **Misplaced** — the ticket puts code where a rule says it doesn't go: a validation in a model where contracts live, a locale key in the wrong file or namespace.
- **Missing from Boundaries** — a deliverable needs a module the Boundaries never name. A data endpoint's ticket that names only the controller ends with view data composed there, where the repo has presenters.
- **Rule contradicted** — the ticket pins something a rule forbids, with no exception stated: a new service on a legacy base class where the rules name a newer one. Reported for the lead to settle — move the ticket, or record the exception.

Done when every ticket's Boundaries have been held against each rule file in its path.

### 4. Hold the tickets against the spec's decisions

Read the spec's **Testing Decisions**, **Out of Scope**, the API contracts and schema changes among its Implementation Decisions, the mock references it names, and an ADR it cites. For each ticket:

- **Forbidden** — the ticket requires, lists or implies something a decision rules out: a service spec where the Testing Decisions name one HTTP seam, a toast where the mock draws the error inline, JS tests where none are added.
- **Missing deliverable** — something a decision documents that no ticket carries: a field of the API contract, a key in every locale file, a release-order step, a decision with no acceptance criterion anywhere.
- **Distorted** — the ticket restates a decision with its meaning changed: another status code, another error mapping, another default.

Done when every sentence of those sections maps to a ticket that carries it — or sits in the findings as uncovered — and every ticket requirement traces to a decision, or is flagged as unasked for.

### 5. Hold the tickets against each other

- **Overlap** — two tickets edit the same file for the same reason, or both claim one module.
- **Gap** — something every ticket assumes and none builds: a helper, a migration, a namespace.
- **Contradicting assumptions** — two tickets cite one anchor with different shapes, or use one name for different things: the shared state, the namespace of a key, the base class of a new service.
- **Blocking edges** — every "Blocked by" names an existing ticket; numbers run from `01` in dependency order; no cycle, no ticket blocked by a later number.

Done when every pair of tickets that shares a file or a name agrees, or the disagreement is a finding.

### 6. Check the ticket structure

Each ticket file: named `NN-<slug>.md`; carrying every field of the template — title, **What to build**, **Boundaries**, **Blocked by**, **Status**, the acceptance checklist; `Status` a value the workflow knows (`ready-for-agent`, `done`) and consistent with its boxes — `done` with every box ticked; relative links (spec, notes, ADR, mock screenshots) resolving; code snippets absent unless prototype-derived; every relative reference ("as today", "like the other types") written out.

Done when every ticket passes, or each defect is a finding.

### 7. Report

Order by what it costs when an implementer follows the ticket as written. A `ready-for-agent` ticket with a Blocker or Major against it leads the list, whatever its number: an implementer may pick it up any moment.

1. **Blocker** — the wrong thing gets built, or a rule gets broken: a load-bearing claim the code contradicts, a Boundaries gap that misplaces code, a forbidden requirement, a missing deliverable.
2. **Major** — a detour: a stale path, mis-cited prior art, an unannounced new file, tickets disagreeing on a shared name, a wrong blocking edge.
3. **Minor** — structure: a broken link, a missing field, a snippet, a `Status` that doesn't fit.

Each finding on one line: **[severity] ticket or spec — `file:line` or the quote — the contradiction** (what the document says against what the code, rule or decision says, with its evidence) **— the fix**. Before a finding enters the list, open its evidence: the cited line says what the finding says; a finding whose evidence doesn't open moves to **Unverified**. List unverified claims after the findings.

Write the report in **Russian**; keep code identifiers, file paths and quoted document text as written.

End with one line: the count per severity, and `clean` when only Minor remains — the tickets are ready for `tmfv-implement-spec`.

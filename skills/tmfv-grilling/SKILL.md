---
name: tmfv-grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---
Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Grow the tree from the plan's **premises** — each one starts a branch:

- an existing rule the plan relies on or bumps into (a validation, a gate, a «required», a consent check) → *why it exists*: law, product intent, or residue of an older task;
- an «X happens at moment M» the plan takes as given → *the counterexample*: the real case in which it does not.

Both answers are facts to look up before the branch's question goes to the user — the rule's commit, the tracker issue and design it came from, a count of the cases on the failing path. A rule that is residue is a constraint no longer; a path that turns out empty is a cost no longer.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, then wait for the user's answers before the next round.

Ask every round through the harness's **structured question tool** — the one that puts a question with discrete options in front of the user — and, where the harness has none, as numbered markdown questions in chat. Either way, wait for the answers before the next round.

Per question, in whichever mechanism:

- The question.
- The short trade-off summary plus your recommended answer, stated explicitly ("Рекомендую: …"): the tool's context field where it has one, otherwise the line before the options. The summary and the options **price every option** — what each one costs, the recommended one included — so the user sees both sides of the fork whatever you recommend.
- 2–4 discrete choices with the recommended one first and marked as such; skip the choices only when the question is genuinely open-ended.
- A way to answer in the user's own words or push back: the tool's free-text option where it has one, otherwise a last option saying so («Другое»).

Batching, when the tool takes several questions in one call:

- One frontier question → a single-question call.
- 2–4 independent frontier questions → one call with all of them, one entry per question, each with its own context and choices.
- More than 4 → chunk into consecutive calls of up to 4 within the same round. Frontier questions are independent by definition, so chunking is safe.

In the markdown fallback each question is followed by a `➡️ <recommended answer>` line.

**Language**: every question is asked in **Russian** — the question, the trade-off summary, and the choices, in the tool and in the markdown fallback alike. Keep code identifiers, file paths, and glossary terms as written.

A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a **read-only sub-agent** to find it, and look it up inline where the harness has none; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, every premise with its origin looked up and its counterexample asked or ruled out, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

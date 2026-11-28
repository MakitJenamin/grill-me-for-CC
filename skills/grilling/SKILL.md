---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, giving your recommended answer for each. Then wait for the user's answers before the next round.

Ask every round with the **AskUserQuestion** tool so the user can pick instead of typing:

- One question per frontier decision. The tool takes at most 4 questions per call; if the frontier is bigger, send the first 4, then the next batch right after the answers come back — still the same round.
- Give each question a short `header` chip (≤12 chars) naming the decision, and 2–4 concrete, mutually exclusive options. The tool adds "Other" automatically for free-text answers — don't add your own.
- Put your recommended option **first** and append " (Recommended)" to its label.
- Use each option's `description` for its consequence or trade-off (what it pulls in, what it rules out), so the user can choose without reading anything else.
- Use `multiSelect: true` only when choices genuinely combine.
- Use `preview` when the user needs to compare concrete artifacts (code shapes, layouts, schemas).
- If a decision needs more context than the tool's fields can carry, write that context as brief text just before the tool call — then still ask through the tool.

Fall back to plain text only for a question that truly has no enumerable options.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

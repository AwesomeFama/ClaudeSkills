---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round, each question with your recommended answer. Then wait for the user's answers before the next round.

## Asking a round

Ask with the **AskUserQuestion** tool, so the user answers by clicking instead of typing:

- One call holds at most 4 questions. If the frontier is bigger, ask it in several calls one after another. They're all the same round, so don't recompute the frontier until the last one is answered.
- `header`: a short label for the decision (12 characters at most).
- `question`: the full question, self-contained and ending with "?". The user may see only the dialog, so include the context needed to answer it, briefly.
- `options`: 2 to 4 distinct answers. Put your recommended answer **first**, with " (Recommended)" at the end of its label. Use each `description` for the trade-off. Don't add an "Other" option: the dialog adds one for free-text answers.
- An open question with no natural choices (a name, a goal, a number) still gets your 2 or 3 best candidate answers as options. The user types their own through "Other".
- Use `multiSelect: true` when the choices aren't mutually exclusive, such as which items are in scope.
- When an option needs more detail than a line (a list, a code snippet, a layout), put it in that option's `preview`.

Read the user's notes and "Other" text as part of their answer. If an answer raises something new, it goes in a later round.

If AskUserQuestion isn't available (for example, you're running as a subagent or non-interactively), ask the round as text instead. Number each question, give your recommendation, and word the question so "yes" accepts it:

```
❓ **Q1** - **<question title>**: <question body, including choices>

➡️ <your recommended answer>
```

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.

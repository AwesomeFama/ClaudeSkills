---
name: grill-factory
description: Interview the user to turn an idea, feature or backlog into a plan file for the asdf software factory. Use when the user wants to plan work for the factory, asks to grill a plan before running asdf, or uses the grill-factory trigger.
---

Interview the user until you share an understanding of the work, then write it up as a plan the asdf factory can run from.

The plan file is the only thing that carries over. asdf runs in a fresh session and never sees this conversation, so anything that isn't in the plan is lost.

## What to settle

Settle these with the user:

- **Goal:** what is different when the work is done.
- **Scope:** what is in, and what is explicitly out.
- **Work items, grouped by area** (a subsystem of the codebase). If `docs/factory/map.md` exists, use its area names.
- **Done when** for every item: something verifiable, such as a test, a behaviour you can observe or a command's result.
- **Priorities:** the order of the areas, and why.
- **Consequential decisions:** anything that changes what the user sees, data or save formats, public interfaces, new dependencies, anything expensive to reverse.
- **Constraints:** what must not change, conventions to keep, technical limits.
- **Factory settings:** a wave limit and a focus area, if the user wants them.

**Don't ask about routine implementation choices**, such as naming, internal structure, which helper to use or how tests are laid out. The factory's orchestrator decides those. If one is worth mentioning, list it under "Orchestrator's call" in the plan. To tell whether something is routine, ask yourself whether the user would mind if it went either way without them. If they wouldn't, it's the orchestrator's call.

## How to interview

Map the work as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every question whose prerequisites are already settled, meaning questions you can ask *now* without guessing at answers you haven't heard yet. Ask the whole frontier in one round, each question with your recommended answer. Then wait for the user's answers. After each round, recompute the frontier. A question that depends on another question still open in the same round belongs to a later round.

Ask with the **AskUserQuestion** tool, so the user answers by clicking instead of typing:

- One call holds at most 4 questions. If the frontier is bigger, ask it in several calls one after another. They're all the same round, so don't recompute the frontier until the last one is answered.
- `header`: a short label for the decision (12 characters at most).
- `question`: the full question, self-contained and ending with "?". The user may see only the dialog, so include the context needed to answer it, briefly.
- `options`: 2 to 4 distinct answers. Put your recommended answer **first**, with " (Recommended)" at the end of its label. Use each `description` for the trade-off. Don't add an "Other" option: the dialog adds one for free-text answers.
- An open question with no natural choices (the goal, a wave limit) still gets your 2 or 3 best candidate answers as options. The user types their own through "Other".
- Use `multiSelect: true` when the choices aren't mutually exclusive, such as which items are in scope.
- When an option needs more detail than a line, such as the list of items with their Done when criteria, put it in that option's `preview`.

Read the user's notes and "Other" text as part of their answer. If an answer raises something new, it goes in a later round.

Keep the rounds few. Group related items into one question where you can, such as "Accept the Done when criteria for AI-1 to AI-6?", with the list in the recommended option's preview.

If AskUserQuestion isn't available (for example, you're running as a subagent or non-interactively), ask the round as text instead. Number each question, give your recommendation, word the question so "yes" accepts it, and accept "yes to all":

```
❓ **Q1** - **<question title>**: <question body, including choices if there are any>

➡️ <your recommended answer>
```

**Finding facts is your job, never the user's.** When a question needs a fact from the code (what exists today, how a system behaves, which area an item belongs to), send a read-only sub-agent on Sonnet to find it, and don't ask the user. Don't wait on it: only the questions that depend on that fact wait, and you ask the rest of the frontier now.

**If `docs/factory/status.md` exists** (the factory-status registry), check new items against it. Reuse an existing ID when it is the same work, and don't plan items it already marks done or dropped.

**Vocabulary and lasting decisions.** If `GLOSSARY.md` (or `GLOSSARY-MAP.md`) exists, use its terms in your questions and in the plan, and challenge terms that conflict with it. Load the domain-modeling skill and record two kinds of things as soon as they are settled, not at the end:
- a project-specific term, as a glossary entry
- a decision that is hard to reverse, surprising without context and the result of a real trade-off, as an ADR in `docs/adr/`

Every other decision goes only in the plan.

**When the input is an existing backlog,** read it, group its items into areas and grill only the gaps: unclear items, missing Done when criteria, priorities, scope. Don't re-ask what the backlog already states.

## Finishing

The interview is done when the frontier is empty. That means every item has a Done when, every area has a priority, every consequential decision is settled and the scope boundary is explicit.

Then show a short summary (areas with item counts, the priority order, open risks) and ask the user to confirm it, using AskUserQuestion with the summary in a preview where it fits. Don't write the plan until they confirm.

## The plan file

Write it to `docs/factory/<noun>-plan.md`, where `<noun>` names the work in a word or two, in kebab-case, e.g. `ai-plan.md` or `inventory-rework-plan.md`. Don't use `remaining-plan.md`, which factory-status generates. Don't reuse an existing plan's name unless you are revising that same plan. In that case, update it in place and keep its item IDs.

```markdown
# <Noun> plan
Created: <date>

## Goal
<1–3 sentences>

## Scope
- In: …
- Out: …

## Priorities
1. <Area>: <why first>
2. <Area>: <why>

## Decisions
- <decision>: <reason>

## Orchestrator's call
- <choice left to the factory, plus any preference the user expressed>

## Constraints
- …

## Work by area
### <Area>
- <ID> <item>. Done when: <verifiable criterion>
  - <detail a worker needs, only if necessary>

## Factory settings
Waves: <n | none>
Focus: <area | none>
```

Rules for the plan:

- **IDs** are a short area prefix plus a number (`AI-1`, `INV-3`). Reuse backlog IDs where they exist. The factory's ledger and briefs cite them.
- **Items are backlog entries, not tasks.** The factory batches small items into tasks and splits big ones. Each item only has to be checkable on its own.
- **Keep it terse:** one line per item where possible, no narration and no record of the interview.
- **A decision that has an ADR** cites it on its line (`… (ADR-0003)`) rather than repeating it.

When the plan is written, give the user its path and tell them how to run it. Start a new session in the project, so the long interview doesn't fill the orchestrator's context, and run:

```
/asdf docs/factory/<noun>-plan.md
```

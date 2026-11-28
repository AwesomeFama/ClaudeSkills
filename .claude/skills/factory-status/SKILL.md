---
name: factory-status
description: Check what has been implemented and what remains across all of a project's plan and backlog files, keep a single registry of item status, and write the remaining work as a plan the asdf factory can run. Use when the user asks what's left to do, asks for plan or backlog status, or wants the remaining backlog prepared for asdf.
---

# Factory status

Find every plan and backlog in the project, work out which items are done and which remain, and turn the remaining work into a plan the asdf factory can run.

The user cares most about **what remains**. Keep the summary of finished work short.

## Rules that prevent conflicting backlogs

- **Source files describe the work, and this skill never writes status into them.** Plans and backlogs, whether hand-written or from grill-factory, stay as they are.
- **Status lives in one place: `docs/factory/status.md`**, the registry. Every item from every source has exactly one row there. Duplicates across sources are merged into one row.
- **The remaining-work plan is generated, never edited.** `docs/factory/remaining-plan.md` is rewritten from the registry on every run, so it can't drift or keep finished items. To change it, change the registry (e.g. mark an item dropped) or a source file, and run this skill again.
- **IDs are the identity.** An item keeps its original ID everywhere it appears. asdf's ledger records the IDs it completes, which is how finished work flows back into the registry.

## The registry

```markdown
# Item registry
Checked: 2026-11-28 at <commit>

Sources:
- docs/qol-backlog.md
- docs/factory/ai-plan.md

| ID             | Item                | Area      | Source                            | Status  | Evidence |
|----------------|---------------------|-----------|-----------------------------------|---------|----------|
| AI-3           | Flee threshold      | AI        | ai-plan.md                        | done    | ledger W4 |
| UI-2           | Clear spell casting | UI        | qol-backlog.md                    | partial | cast button exists; buffer hotkeys missing (src/ui/Spells.cs:40) |
| INV-3 = QOL-12 | Auto-stack items    | Inventory | inventory-plan.md, qol-backlog.md | open    | |
| QOL-7          | Larger font         | UI        | qol-backlog.md                    | dropped | user 2026-11-28: covered by UI-1 |
```

- **Statuses:** `done`, `partial`, `open`, `dropped`, `unclear`.
- **Rows whose Evidence starts with `user`** were decided by the user. Later runs never overwrite them. The user may also edit the registry by hand in the same way.

## Steps

1. **Find the sources.**
   - If the registry exists, start from its Sources list.
   - Then look for new sources: `docs/factory/*-plan.md`, plus `.md` files in the project root and `docs/` whose name contains plan, backlog, todo or roadmap.
   - Skip `remaining-plan.md`, `status.md`, `ledger.md` and `map.md`, and skip dependency, build and archive folders.
   - If the user named files, use those instead.
2. **Extract the items.** For each item, record its ID, a one-line title, its area and its Done when.
   - Use the IDs from the source. If an item has no ID, give it `<file prefix>-<n>` and record it in the registry. On later runs, match ID-less items by title.
   - Take the area from the source's own grouping, using `docs/factory/map.md` area names where they fit.
   - Take Done when from the source. If the source has none, derive it from the description and mark it as derived.
   - Read small sources yourself. For many or large sources, give the extraction to a Sonnet worker that returns registry rows.
3. **Merge duplicates.**
   - The same ID in two sources becomes one row.
   - Different IDs for the same work become one row listing both IDs (`INV-3 = QOL-12`).
   - If two items are similar but not clearly the same, or the sources disagree (different decisions or criteria), mark the row `unclear` and list it under Needs decision.
4. **Determine the status, cheapest evidence first:**
   1. If the registry already says `done` or `dropped`, keep that and don't recheck it, unless the user asks for a recheck.
   2. If asdf's ledger lists the ID as completed, in a merged task or a Wave history line, it is `done`, with evidence `ledger W<n>`.
   3. Otherwise check the code with CHECK tasks for `factory-worker` subagents (pass `model: "sonnet"`). Give each worker one area and that area's batch of items. Run up to 3–4 areas in parallel. CHECK tasks are read-only and need no worktree.
   
   If a source marks an item as done (a ticked checkbox, strikethrough, "Done"), that is only a claim. Verify it in the same CHECK batch.
5. **Update the registry.** Set the `Checked:` line to today's date and the current commit.
6. **Ask one round of questions, only if needed.** Use grill-factory's question format, with a recommended answer for each question. Cover:
   - the priority order of the areas with remaining work
   - what to include, e.g. skip P3 polish
   - the Needs decision items
   
   Skip the round if the user's request already answers these (e.g. `/factory-status AI first, skip P3`) or if nothing needs deciding. Record the answers in the registry as `user <date>: …`.
7. **Write `docs/factory/remaining-plan.md`** in grill-factory's plan format:
   - First line under the title: `Generated by factory-status from docs/factory/status.md on <date>. Don't edit: change the registry or a source and rerun.`
   - **Goal:** "Finish the remaining backlog", unless the user gave a goal.
   - **Scope:** In lists the included areas. Out lists what was excluded, and why.
   - **Priorities:** from step 6.
   - **Decisions, Constraints, Orchestrator's call:** carried over from the source files, for included items only. Name the source of each.
   - **Work by area:** the open and partial items, with their original IDs and Done when. For a partial item, Done when lists only what is still missing.
   - **Factory settings:** as the user said, otherwise none.
   - Leave out items that are still `unclear`. The report lists them.
8. **Report** in chat, in the format below.

## Report

```
Status: 31 done · 4 partial · 18 open · 2 dropped · 1 unclear (3 sources)

Remaining, in priority order:
AI (4 open, 1 partial)
- AI-7 Regroup behaviour
- AI-9 Ranged units keep their distance (partial: no retreat when cornered)
UI (…)

Needs decision:
- INV-3 / QOL-12: the same feature? Recommended: yes, merge.

Done since last check: AI-3, AI-5, INV-1 to INV-8
New sources: docs/combat-notes.md

Plan: docs/factory/remaining-plan.md
Run in a new session: /asdf docs/factory/remaining-plan.md
```

Keep finished work to the "Done since last check" line and the counts. Give details of finished work only if the user asks.

## Cost

- **Run incrementally.** Never recheck `done` or `dropped` items. Check only new, `open`, `partial` and `unclear` items.
- **Skip areas whose code hasn't changed.** In a git project, check `git log <registry commit>..HEAD -- <area paths from map.md>` for each area. If an area has no commits since the last check, its open items stay open without a CHECK.
- **Use the ledger before the code**, and use workers for the code checks. Don't read code yourself.
- This skill runs fine in a Sonnet session. It doesn't need Opus.

# Skillit: an autonomous software factory for Claude Code

A set of Claude Code skills that plan software work, hand it out to cheaper worker agents, review and merge the results, and track what's left.

- An **Opus orchestrator** plans and reviews.
- **Sonnet workers** do the implementing, exploring and checking.
- Work runs in **focused waves**: one area and one visible goal at a time, instead of scattered small fixes.

## Contents

```
.claude/
├── agents/
│   └── factory-worker.md        Sonnet worker used by all factory skills
└── skills/
    ├── asdf/SKILL.md            the factory: plans waves, delegates, reviews, merges
    ├── grill-factory/SKILL.md   interviews you and writes a plan for asdf
    ├── factory-status/SKILL.md  shows what's done and what's left; writes a plan of the remaining work
    ├── domain-modeling/         keeps GLOSSARY.md and ADRs (decision records) (third-party, see Credits)
    └── grilling/                general-purpose grilling for plans that aren't factory work (third-party, see Credits)
```

## Installation

Copy the `.claude` folder into the root of a project. It merges with an existing `.claude` folder and overwrites older copies of these files. From this folder, for example:

```powershell
robocopy .claude "F:\Claude Code\DemiseProject\.claude" /E
```

Restart Claude Code (or start a new session) in that project so it picks up the skills and the agent.

## Workflow

```
grill-factory  →  docs/factory/<noun>-plan.md  →  asdf  →  ledger.md
                                                               │
factory-status  ←  reads plans, backlogs and ledger  ←─────────┘
      │
      └→  docs/factory/remaining-plan.md  →  asdf  …
```

1. **Plan** with `grill-factory`. It interviews you and writes a plan file.
2. **Build** with `asdf` in a **new session**, so the long interview doesn't fill the orchestrator's context.
3. **Check** progress with `factory-status`. It writes the remaining work as a new plan for asdf.

The skills keep their state in `docs/factory/` in each project:

| File | Written by | Purpose |
|------|-----------|---------|
| `<noun>-plan.md` | grill-factory | A plan: goal, scope, priorities, decisions, items with "Done when" criteria |
| `map.md` | a worker, once | Map of the codebase's areas, key files and test commands |
| `ledger.md` | asdf | Progress: current wave, tasks, item IDs completed per wave |
| `status.md` | factory-status | The **single** registry of every item's status across all plans and backlogs |
| `remaining-plan.md` | factory-status | Generated plan of the remaining work. Don't edit it; rerun factory-status |

Two more files live at the project level, kept by the domain-modeling skill:

| File | Written by | Purpose |
|------|-----------|---------|
| `GLOSSARY.md` | grill-factory, asdf (via domain-modeling) | One agreed term per concept, so all workers name things the same way |
| `docs/adr/NNNN-<slug>.md` | grill-factory, asdf (via domain-modeling) | Short records of decisions that are hard to reverse, surprising and the result of a real trade-off |

Workers use the glossary's terms and treat ADRs as binding. Plans cite ADRs instead of repeating them.

Plans and backlogs describe the work, and `status.md` is the only place that records what's done. That way an old backlog can never "un-finish" an item.

## Prompt examples

### grill-factory: plan the work

```
/grill-factory Enemy AI: enemies should flee when badly hurt and regroup with their group.
```

```
/grill-factory Turn docs/qol-backlog.md into a factory plan. Only the P1 and P2 items.
```

```
/grill-factory I want to rework the inventory: stacking, sorting, and a weight limit.
Ask me as few rounds as possible.
```

It asks numbered questions in rounds, each with a recommended answer. Answer per question ("Q1 yes, Q2: use per-unit morale") or with "yes to all". When it's done, it shows a summary. After you confirm, it writes e.g. `docs/factory/ai-plan.md` and tells you the command to run next.

### asdf: run the factory

Run it in a fresh session, starting from a plan file:

```
/asdf docs/factory/ai-plan.md
```

Limit the number of waves, or force a focus area:

```
/asdf docs/factory/inventory-rework-plan.md
Waves: 2
```

```
/asdf docs/factory/remaining-plan.md
Focus: Combat
```

Continue where the last run stopped (it resumes from `ledger.md`):

```
/asdf
```

Give a small assignment directly, without a plan file:

```
/asdf Fix the save/load bugs listed in docs/bugs.md. Waves: 1
```

It works on its own branch (`factory/<name>` if you started on the default branch), merges the workers' work itself and doesn't push. After each wave it writes a short wave report, and at the end a final report.

### factory-status: what's left?

```
/factory-status
```

```
/factory-status AI first, then UI. Skip P3 items.
```

```
/factory-status Only docs/qol-backlog.md and docs/factory/ai-plan.md
```

```
/factory-status Recheck everything, including items marked done.
```

It reports what remains by area, items that need a decision (possible duplicates, conflicting sources), and what has been finished since the last check. It then writes `docs/factory/remaining-plan.md`, which you run with:

```
/asdf docs/factory/remaining-plan.md
```

To drop an item for good, either tell it ("QOL-7 is obsolete, drop it") or mark the item's row in `status.md` as `dropped` with Evidence `user <date>: <reason>`.

### domain-modeling: settle terms and record decisions

grill-factory and asdf use it automatically. Call it directly to work on the vocabulary or to record a decision:

```
/domain-modeling Go through the combat code and docs/game-modes.md and build a GLOSSARY.md.
```

```
/domain-modeling Record an ADR: the rebuild keeps Classic mode rules identical to the original game.
```

### grilling: stress-test any idea

For decisions that aren't factory work:

```
/grilling Should the rebuild use a fixed 1440p layout or a fully resizable UI?
```

## Models and cost

- **asdf** should run on **Opus**. It plans, reviews and merges, and doesn't implement.
- **grill-factory** works well on Opus or Sonnet.
- **factory-status** runs fine on **Sonnet**.
- **`factory-worker`** is set to Sonnet at medium effort, and the skills pass `model: "sonnet"` explicitly when they spawn it.

Each skill spends tokens carefully in its own way:

- asdf batches small related items into tasks, scales its review depth to the risk, keeps workers on areas they already know, and stores state in files instead of in its context.
- factory-status checks incrementally: it never rechecks finished items, and it skips areas whose code hasn't changed since the last check.

## Credits

- The `grilling` skill is by Matt Pocock, from [mattpocock/skills](https://github.com/mattpocock/skills), used under the MIT License. Its license is in [`.claude/skills/grilling/LICENSE`](.claude/skills/grilling/LICENSE).
- The `domain-modeling` skill (with `GLOSSARY-FORMAT.md` and `ADR-FORMAT.md`) is also by Matt Pocock, from the same repository, under the MIT License. Its license is in [`.claude/skills/domain-modeling/LICENSE`](.claude/skills/domain-modeling/LICENSE).
- `grill-factory` adapts the grilling skill's interview method (the design tree, frontier rounds and question format) for planning factory work.

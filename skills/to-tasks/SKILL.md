---
name: to-tasks
description: Break a SPEC into vertical-slice tasks — each a tracer bullet that cuts through every layer, declares what blocks it, and traces back to the SPEC's stories and acceptance criteria. Use when the user wants a spec split into tasks, tickets, or work items ready to hand to an agent.
---

Break a SPEC into **tasks** — tracer-bullet vertical slices, each declaring the tasks that **block** it and the SPEC stories and acceptance criteria it implements.

This skill ends at the task files. Do NOT start implementing the feature.

Write in whatever language the SPEC is written in — the breakdown, the questions, and the task files.

Don't spawn subagents for code you know where to find — task titles have to use the project's existing vocabulary, and a subagent hands back a summary instead of the words themselves. Read and search yourself, in this context.

The exception is a genuinely wide search — sweeping an unfamiliar codebase across many files and naming conventions for a small answer. There the fan-out is worth the handoff; dispatch a read-only search subagent, where your agent has one, and keep the file dumps out of the breakdown.

## Step 0 — Locate the SPEC

Take the spec path from the skill argument. If none was given, glob `docs/specs/*/spec.md`; if several exist, let the user pick with a multiple-choice prompt — never split one they didn't intend.

If a SPEC was just written earlier in this conversation, use it. Don't ask again.

## Step 1 — Index the SPEC

Every later step reads from this, so extract it once, up front:

- Story numbers.
- AC numbers and each AC's `(stories: …)` tag, and which ACs the Testing Decisions declares **manually verified**.
- Implementation Decisions: the modules, interfaces, and contracts the work touches.
- **The Out of Scope list.**

## Step 2 — Explore the codebase

Read the code to understand the current state. Task titles and descriptions should use the project's existing vocabulary, and respect the decisions already made in the areas you're touching.

Look for opportunities to **prefactor** — "make the change easy, then make the easy change." Prefactoring always goes first, as the earliest tasks.

## Step 3 — Draft vertical slices

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests) — vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice is sized to fit in a single fresh context window
- Any prefactoring is done first

</vertical-slice-rules>

Give each task its **blocking edges** — the other tasks that must complete before it can start. A task with no blockers can start immediately. An edge has to survive the test: *without A finished, B cannot even be written.* "It feels like it should come first" is not an edge.

**Wide refactors are the exception to vertical slicing.** A wide refactor is one mechanical change — rename a column, retype a shared symbol — whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites in batches sized by blast radius (per package, per directory), each batch its own task blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a task blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify task — green is promised only there.

## Step 4 — Coverage check

Before you show the user anything, walk the Step 1 index against your draft in three directions:

- **Forward.** Does every AC land in some task? An AC no task makes true is a hole in the breakdown — the SPEC promised a verification the work doesn't deliver. Name each one.
- **Stories.** Name the *high-risk* stories no task delivers. Don't dump every uncovered story; tasks and stories are not one-to-one.
- **Reverse.** Anything a task delivers that traces back to no story and no AC is scope creep. And nothing on the Out of Scope list may become a task.

Report the gaps in Step 5. Do NOT patch them yourself by inventing an AC or a requirement the SPEC never made — that decision is the user's.

## Step 5 — Quiz the user

Present the breakdown as a numbered list. For each task:

- **Title** — short and descriptive
- **Blocked by** — which tasks must complete first, or none
- **What it delivers** — the end-to-end behaviour this task makes work
- **Implements** — the story and AC numbers it covers

Then the coverage gaps from Step 4.

Ask with a multiple-choice prompt: is the granularity right (too coarse / too fine)? Are the blocking edges real? Should anything be merged or split further? **Always lead with your own recommended answer** — the user should be able to say "go with yours" without thinking from scratch — and close the options with one for an answer of their own, so a breakdown you didn't think of has somewhere to go.

Iterate until the user approves. Only then write files.

## Step 6 — Write the task files

Write to `docs/specs/<spec-slug>/tasks/NN-<slug>.md`, where `<spec-slug>` is the name of the directory containing the SPEC. Create the directory if it doesn't exist. **One task per file — never a single combined file.**

`NN` starts at `01` and runs in dependency order, blockers first. When tasks are added later, keep numbering upward; never renumber existing files. The number is the stable id that Blocked by points at, and renumbering breaks every reference to it.

Tell the user the directory and the task count. **Stop there. Do not start implementing.**

### Template

```markdown
# NN — <Task title>

**Blocked by:** <the NN numbers that gate this one, or "None — can start immediately">
**Implements:** stories 3, 7 · AC2
**Status:** ready-for-agent

## What to build

The end-to-end behaviour this task makes work, from the user's perspective — not a
layer-by-layer implementation list.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2
```

`Status` runs `ready-for-agent` → `in-progress` → `done`; the `implement` skill advances it as it works the task.

Where a criterion traces back to an AC the SPEC declared manually verified, mark that one line `(manual — SPEC AC2)`. Only those lines — a task's checklist rarely maps one-to-one onto the SPEC's ACs, and `implement` otherwise has to guess which of its own criteria the exception covers.

For the same reason, a criterion that mixes behaviour from a manually verified AC with behaviour from an automatically verified one gets **split into two lines**. A `(manual — SPEC ACN)` marker exempts only the behaviour belonging to the AC it names; left on a mixed line it would carry testable behaviour out of the loop with it.

Same prohibition the SPEC template carries: **no specific file paths or code snippets** — they go stale fast. One exception: where a decision is captured more precisely by a schema, type shape, or state machine than by prose, inline just that fragment. The decision-rich parts only, not a working demo.

## Anti-patterns

- **Horizontal slices.** "Finish all the schema work" is a layer, not a task. Nobody can verify it on its own.
- **One task per story.** A story is a unit of requirement; a task is a unit of independently verifiable delivery. They don't map one-to-one.
- **Invented dependencies.** A Blocked by edge you can't justify with "without A, B can't be written" is a serialization you're imposing for no reason. It stops work that could have started.
- **Splitting Out of Scope work into tasks.**
- **Silently patching the SPEC's gaps.** Report the coverage holes; the user decides.
- **Writing files before approval, or drifting into implementation after it.**

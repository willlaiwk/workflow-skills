# workflow-skills

> Inspired by and adapted from [mattpocock/skills](https://github.com/mattpocock/skills) — that repo is where the idea of shipping a workflow as a set of composable skills came from.

A set of **agent-agnostic skills** that chain into one spec-driven development pipeline: interview a rough idea into a SPEC, review that SPEC, break it into vertical-slice tasks, then implement one task at a time test-first and review it before it lands.

Every deliverable here is a Markdown file under `skills/<name>/SKILL.md`. There is no application code, no build step, and no dependencies. The instructions are written against *capabilities* ("ask with a multiple-choice prompt", "read and search yourself") rather than one vendor's tool names, so they run on Claude Code, Cursor, Codex, Gemini CLI, or whatever comes next.

## The pipeline

```
clarify-to-spec  →  docs/specs/<spec-slug>/spec.md
   spec-reviewer     reviews that spec (read-only)
to-tasks         →  docs/specs/<spec-slug>/tasks/NN-<slug>.md   (one file per task)
implement        →  one task per run: red → green, review, commit
   tdd               the loop's rules, read by implement
   code-reviewer     three-axis review before the change lands
```

The `docs/specs/**` paths are the contract between the skills. They are written by `clarify-to-spec` and `to-tasks` and read by everything downstream — in the project you are working on, not in this repo.

## The skills

| Skill | What it does | Where it stops |
| --- | --- | --- |
| `clarify-to-spec` | Interviews you **one question at a time**, multiple-choice only, then writes a SPEC. Models the problem as a design tree and always asks the highest-leverage question on the frontier. | At the spec file. |
| `spec-reviewer` | Grades a SPEC on seven dimensions — Why / What / How / acceptance criteria, plus traceability, internal contradictions, and non-functional gaps — and returns a verdict with Blocking / Should-fix / Nice-to-have findings. | Read-only; ends at the report. |
| `to-tasks` | Splits a SPEC into tracer-bullet vertical slices, each with its blocking edges and a trace back to the SPEC's stories and ACs. Runs a forward/stories/reverse coverage check and reports the holes instead of patching them. | At the task files. |
| `implement` | Picks the next unblocked task, confirms the test seams with you, runs the red → green loop one acceptance criterion per cycle — bar any the SPEC declares manually verified, which it runs or hands to the named performer, then records — verifies the full suite, reviews, then commits to the current branch. | One task per run. No push, no PR. |
| `tdd` | Reference material, not a session: what a good test is, how to choose a seam, the rules of the loop, and the anti-patterns that produce tests nobody trusts. `tests.md` holds good/bad pairs (TypeScript, but the rules are language-agnostic). | — |
| `code-reviewer` | Reviews a change on three axes kept deliberately separate — Task/Spec, Standards, Tests — plus a Fowler smell baseline the repo's own conventions override. | Read-only; ends at the report. |

## Install

Copy the skill directories into wherever your agent looks for skills. For Claude Code:

```bash
# available in every project
cp -R skills/* ~/.claude/skills/

# or scoped to one project
mkdir -p /path/to/project/.claude/skills
cp -R skills/* /path/to/project/.claude/skills/
```

Each skill is self-contained — take the whole pipeline or just the parts you want. For another agent, put the same directories in its skills location; the instructions themselves need no changes.

## Use

Run them in order, letting each one hand its artifact to the next:

```
/clarify-to-spec    turn the idea into docs/specs/<slug>/spec.md
/spec-reviewer      check it is buildable without guessing
/to-tasks           split it into docs/specs/<slug>/tasks/NN-*.md
/implement          build one task; repeat until the set is done
```

`clarify-to-spec` also works on plans and decisions that are not code changes — the spec keeps a single **Decisions** section instead of separate Implementation and Testing Decisions.

Every skill writes its output in whatever language you (or the source artifact) are using.

## Shared conventions

These are what make the skills compose. Changing one means changing it everywhere.

- **Task front matter.** `Blocked by:` points at the two-digit `NN` prefix, `Implements:` at SPEC story and AC numbers, and `Status:` runs `ready-for-agent` → `in-progress` → `done`. Only `implement` advances it. `NN` is a stable id: new tasks number upward, existing files are never renumbered.
- **SPEC section names.** `spec-reviewer`, `to-tasks`, `implement`, and `code-reviewer` all read *Acceptance Criteria*, *Implementation Decisions*, *Testing Decisions*, and *Out of Scope* by name.
- **Seams.** `tdd` defines the term, the SPEC's Testing Decisions declares them, `implement` confirms them with you before any test exists, and `code-reviewer` grades the tests against them. No test is written at an unconfirmed seam.
- **Stop lines are load-bearing.** `clarify-to-spec` stops at the spec, `to-tasks` at the task files, both reviewers at their report. None of them drifts into implementation.
- **Subagents are off by default**, so findings quote the real hunk and the red → green loop turns on what the test run actually printed. The one documented exception is a genuinely wide search in `clarify-to-spec` and `to-tasks`.
- **Human decisions stay human.** Coverage gaps, review findings that need a judgement call, and SPEC holes are reported as options — the skills do not quietly decide them for you.

## Contributing

`CLAUDE.md` holds the editing conventions in full: front matter is the routing layer, skills close with an Anti-patterns section, templates forbid file paths and code snippets, and instructions name the capability rather than a vendor's tool. "Testing" a change means invoking the skill in a real session and watching whether the instructions hold.

`CLAUDE.md` also ships a general set of behavioral guidelines — think before coding, simplicity first, surgical changes, goal-driven execution — that you can lift into another project's instructions.

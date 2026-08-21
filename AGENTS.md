# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A set of **agent-agnostic skills** that chain into one spec-driven development pipeline. The goal is skills any coding agent can run — Claude Code, Cursor, Codex, Gemini CLI, and whatever comes next — not skills tied to one vendor. There is no application code, no build, no test runner, and no dependencies — every deliverable is a Markdown file under `skills/<name>/SKILL.md`. "Testing" a change means invoking the skill in a real session and watching whether the instructions hold.

The pipeline's real substance is portable: the artifacts on disk, the section names, and the sequencing. The vendor-specific part is only *how* a step is carried out — which tool asks the user a question, which one reads a file. Keep new instructions written against the capability ("ask the user with a multiple-choice prompt"), not against one product's tool name.

## The pipeline

The skills are designed to be run in sequence, each handing an artifact to the next:

```
clarify-to-spec  →  docs/specs/<spec-slug>/spec.md
   (spec-reviewer reviews that spec, read-only)
to-tasks         →  docs/specs/<spec-slug>/tasks/NN-<slug>.md   (one file per task)
implement        →  one task per run, red → green, then commit
   (reads tdd for the loop's rules; calls code-reviewer before landing)
```

Those `docs/specs/**` paths are the contract between the skills — they are written by `clarify-to-spec` / `to-tasks` and globbed by everything downstream, in a *consuming* project, not in this repo. Changing a path in one skill means changing it in all of them.

Other shared conventions the skills depend on each other for:

- **Task front matter.** `Blocked by:` points at the two-digit `NN` prefix, `Implements:` at SPEC story and AC numbers, `Status:` runs `ready-for-agent` → `in-progress` → `done` and only `implement` advances it. `NN` is a stable id: new tasks number upward, existing files are never renumbered.
- **SPEC section names.** `spec-reviewer`, `to-tasks`, `implement`, and `code-reviewer` all read *Acceptance Criteria*, *Implementation Decisions*, *Testing Decisions*, and *Out of Scope* by name. A code-change spec has Implementation/Testing Decisions; a plan-or-decision spec replaces both with a single *Decisions* section.
- **Seams.** `tdd` defines the term; the SPEC's Testing Decisions declares them, `implement` Step 2 confirms them with the user, and `code-reviewer` Axis C grades the tests against them. Testing Decisions is also the one place an AC can be declared *manually verified* — the only authorisation for `implement` to leave the red → green loop, and what `code-reviewer` demands a record against.

## Conventions when editing a skill

- **Front matter is the routing layer.** Each `SKILL.md` opens with `name` and a `description` that ends in the "Use when …" trigger phrasing. The description is all Claude sees when deciding whether to load the skill, so it carries both what the skill does and when to reach for it.
- **Skills state their own boundaries and mean them.** `clarify-to-spec` stops at the spec, `to-tasks` at the task files, `spec-reviewer` and `code-reviewer` are read-only. These stop lines are the load-bearing part; don't soften them into "then optionally continue".
- **Subagents are off by default.** Every session skill says "Do not spawn subagents. Use Read / Grep / Glob directly." The single documented exception is `clarify-to-spec`'s wide-search escape hatch. Adding another exception is a deliberate change, not a cleanup.
- **A multiple-choice prompt with the recommended option first** is the standard way these skills ask anything (`AskUserQuestion` on Claude Code; the equivalent, or a plain numbered list, elsewhere). `clarify-to-spec` is stricter still: exactly one question per turn, never open-ended.
- **Skills close with an Anti-patterns section.** It's where the failure modes live; extend it rather than padding the steps with warnings.
- **Templates forbid file paths and code snippets** (SPEC and task alike) because they go stale. The one exception is a schema, type shape, or state machine fragment that captures a decision more precisely than prose.
- **Write in the user's language.** Every skill instructs the agent to produce its output in whatever language the user or the source artifact uses.
- **Name the capability, not the tool.** No instruction in a skill names a vendor's tool: ask "with a multiple-choice prompt", not `AskUserQuestion`; "read and search yourself", not "Use Read / Grep / Glob"; "load the `tdd` skill", not "call the Skill tool". One product name survives on purpose, in `clarify-to-spec`'s ask rule, and only as an example of the mechanism — because Claude Code supplies the free-text escape option automatically and a skill that adds its own would produce two.
- `skills/tdd/` is reference material, not a session: `SKILL.md` holds the rules, `tests.md` the good/bad examples (TypeScript, but the rules are language-agnostic).

---

The rest of this file is the behavioral guideline set this repo also ships as a starting point for other projects.

# Behavioral guidelines

Behavioral guidelines to reduce common LLM coding mistakes. Merge with project-specific instructions as needed.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

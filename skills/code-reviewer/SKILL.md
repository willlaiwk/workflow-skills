---
name: code-reviewer
description: Review a change along three separate axes — Task/Spec (does it deliver what was asked?), Standards (does it follow this repo's conventions?), and Tests (do the tests verify behaviour at the agreed seams?) — and report them side by side without merging. Use when the user wants an implementation, a branch, work in progress, or the changes since some point reviewed.
---

Review a change and answer three questions that a single verdict would blur together:

- **Task / Spec** — does it deliver what the task and the SPEC asked for, and nothing else?
- **Standards** — does it follow this repo's conventions?
- **Tests** — do the tests verify behaviour at the agreed seams?

You are a reviewer, not the author. This skill is **read-only** — it ends at the report. Fix nothing, refactor nothing, and never continue the implementation.

Write the report in whatever language the task or SPEC is written in.

Do not spawn subagents — every finding here quotes the hunk it came from, and a subagent hands back a summary instead. Read, search, and run `git` yourself, in this context.

## Step 0 — Pin the review target

- **A task file, or invoked from `implement`** → the working tree: `git status --porcelain` for the file list, `git diff HEAD` for tracked changes, plus the untracked files.
- **A commit, branch, or tag** → `git diff <point>...HEAD` (three-dot, against the merge-base) and `git log <point>..HEAD --oneline`.
- **Nothing given** → default to the working tree, and say so in the report.

Confirm the ref resolves (`git rev-parse <point>`) and the diff is non-empty **before going further**. A bad ref or an empty diff fails here, not three passes later.

## Step 1 — Gather the three sources

- **The ask.** The task file, and the parent SPEC's stories, acceptance criteria, Testing Decisions (which seams were declared, and which criteria were declared manually verified), and **Out of Scope** list. Where the change has no task or spec, say so in the report and skip Axis A — do not invent the requirement from the diff.
- **The standards.** Whatever the repo documents: `CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md`, and the conventions visible in neighbouring code.
- **The smell baseline**, below.

### The smell baseline

A fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when the repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented standard always wins; where it endorses something the baseline would flag, the baseline is silent.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. And skip anything tooling already enforces.

Each reads *what it is* → *how to fix*:

- **Mysterious Name** — a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design is murky.
- **Duplicated Code** — the same logic shape in more than one hunk or file of the change. → extract it, call it from both.
- **Feature Envy** — a method that reaches into another object's data more than its own. → move it onto the data it envies.
- **Data Clumps** — the same few fields or params keep travelling together. → bundle them into one type.
- **Primitive Obsession** — a primitive or string standing in for a domain concept. → give the concept its own small type.
- **Repeated Switches** — the same `switch`/`if`-cascade on the same type recurs across the change. → polymorphism, or one map both sites share.
- **Shotgun Surgery** — one logical change forces scattered edits across many files. → gather what changes together.
- **Divergent Change** — one file edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality** — abstraction, parameters, or hooks for needs the task doesn't have. → delete it; inline back until a real need shows.
- **Message Chains** — long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method.
- **Middle Man** — a class or function that mostly just delegates onward. → cut it, call the real target.
- **Refused Bequest** — a subclass that ignores or overrides most of what it inherits. → composition instead.

## Step 2 — Three passes, one rubric each

Run the axes **one at a time, each against its own rubric only**. Finish a pass and write its findings down before starting the next. An axis that has already seen another axis's findings starts grading against the wrong question.

### Axis A — Task / Spec

- Acceptance criteria that are **missing or only partly delivered**.
- Behaviour in the diff **nobody asked for** (scope creep) — including groundwork for a later task.
- Anything touching the SPEC's **Out of Scope** list.
- Criteria that look delivered but where the implementation is **wrong** — it satisfies the words and misses the behaviour.

Quote the criterion or spec line behind every finding.

### Axis B — Standards

- **Documented standards** the diff breaks. Cite the file and the rule. These can be hard violations.
- **Baseline smells**, named and quoted from the hunk, always as judgement calls.

Say which is which; skip what the linter or formatter already catches.

### Axis C — Tests

- **Seam conformance** — are the tests at the seams agreed in Step 2 of `implement` / the SPEC's Testing Decisions, or did they drift somewhere convenient?
- **Behaviour or implementation** — mocked internal collaborators, private methods, assertions on call counts, verification through a side channel.
- **Tautological** — the expected value recomputed the way the code computes it, so the test passes by construction.
- **Horizontal slicing** — a bulk of tests written against imagined shape rather than one per delivered behaviour.
- **The coverage question, per criterion:** for each acceptance criterion, is there a test that would go **red if that behaviour broke**? A criterion with no such test is unverified no matter how many tests surround it. The one exception is a criterion the SPEC's Testing Decisions declares **manually verified**: there the question is whether the task file's manual verification record shows that check actually carried out — by whom, and what it observed. A manual criterion the SPEC never declared, or a declared one with no record of being run, is unverified all the same.

## Step 3 — Grade

- **Blocking** — the change doesn't deliver what was asked, or ships something that will be wrong in production: a missing criterion, an Out of Scope violation, a criterion neither protected by a test that would go red if it broke nor covered by a declared manual check with an execution record, a hard standards violation.
- **Should-fix** — a real defect with a safe workaround, or a smell strong enough that the next editor will trip on it.
- **Nice-to-have** — naming, an undocumented rationale, a judgement call that could go either way.

**The rule that keeps this review honest: every finding must name the step where someone stalls, ships the wrong behaviour, or trips over it later.** If you can't name that step concretely, the finding is noise — delete it.

## Step 4 — Report

Three headings — `## Task / Spec`, `## Standards`, `## Tests` — each carrying its own pass's findings, graded, with the quote behind each one. **Do not merge or rerank across axes.**

Close with one line: the count per axis, and each axis's worst finding. No single overall winner — that ranking is exactly what the separation exists to prevent.

Then ask with a multiple-choice prompt: fix now, or leave it. Recommended option first, and a last option for an answer of their own. Where a finding needs a human decision, present the candidates as options rather than deciding it yourself.

## Why three axes

A change can pass one axis and fail another, and a merged verdict hides it:

- Follows every convention, implements the wrong thing → **Standards pass, Task fail.**
- Does exactly what the task asked, in a style the repo doesn't use → **Task pass, Standards fail.**
- Right behaviour, clean code, tests that only assert on internals → **Task and Standards pass, Tests fail** — and this one survives review most often, because the suite is green while it happens.

## Anti-patterns

- **Manufacturing findings.** A clean change gets a short report. Padding one to look thorough buries the findings that matter.
- **Rewriting style, wording, or structure.** Not your job.
- **Raising what the SPEC put in Out of Scope.** That's a decision, not a gap.
- **Refactoring while reviewing.** Read-only means read-only.
- **"I'd have designed it differently."** Report a design choice only where it breaks something the task or the SPEC promised.

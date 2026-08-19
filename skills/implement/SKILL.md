---
name: implement
description: Implement one task from a to-tasks breakdown test-first — pick the next unblocked task, agree the seams, run the red → green loop, review it, then commit. Use when the user wants a task, ticket, or work item built, or says to start implementing a spec.
---

Implement **one task** from `docs/specs/<spec-slug>/tasks/` — test-first, reviewed, then committed.

One task per run. A task was sized by `to-tasks` to fit a single fresh context window; running two in one context spends the second one's attention on the first one's leftovers.

Write in whatever language the task file is written in — questions, progress notes, and the commit message.

Do not spawn subagents — the red → green loop turns on what a test run actually printed, which a summary loses. Read, search, and run commands yourself, in this context.

## Step 0 — Pick the task

The skill argument may be a task file path or a number (`03`). With no argument, glob `docs/specs/*/tasks/*.md`; if more than one spec has tasks, let the user pick the spec with a multiple-choice prompt — never implement from one they didn't intend.

Then read every task file in that directory and pick the **lowest-numbered task whose `Status` is `ready-for-agent` and whose every `Blocked by` task is `done`**.

If the user named a task that is still blocked, say which blocker holds it and stop. If nothing is ready, report what the whole set is waiting on and stop.

## Step 1 — Load the context

Read, in this order:

- The task file: what it delivers, its acceptance criteria, the stories and ACs it `Implements`.
- The parent SPEC: those stories and ACs, the Implementation Decisions and Testing Decisions for the area you're touching, and **the Out of Scope list**.
- The code the task touches. Use the project's existing vocabulary and respect the decisions already made there.

**When the task's acceptance criteria are ambiguous, or the task and the SPEC disagree, stop and ask.** A guess here is the most expensive kind: it produces working code that implements the wrong thing, and the tests you write will lock it in.

## Step 2 — Agree the seams

Load the `tdd` skill now, before any test exists. It is reference material, not a session: take in the rules and carry on here.

Propose both of these in **one** multiple-choice prompt:

- The **seams** this task gets tested at — taken from the SPEC's Testing Decisions where it names them, proposed by you where it doesn't.
- The **slice order** — which acceptance criterion each red → green cycle covers, in the order you'll do them.

**Lead with your own recommended answer**, so the user can say "go with yours" without thinking from scratch, and leave a last option for an answer of their own — the seams you propose are a starting point, not the menu. No test gets written at an unconfirmed seam.

## Step 3 — Run the loop

Set the task file's `Status` to `in-progress`, then loop. One acceptance criterion per cycle:

1. Write the failing test at the agreed seam. Run it. **Watch it fail for the reason you expect** — a test that fails on an import error hasn't tested anything yet.
2. Write the least code that makes it pass. Run that test file again.
3. Run the typechecker. Move to the next criterion.

Run the single test file every cycle and typecheck regularly; the full suite waits for Step 4. Do not refactor inside the loop, and do not build anything the current criterion doesn't demand.

If a cycle reveals the plan was wrong — the seam can't observe the behaviour, or a criterion needs a decision nobody made — stop the loop and say so. Don't reshape the task around the obstacle in silence.

## Step 4 — Verify the whole thing

Run the full test suite, the typechecker, and the linter once. Find the commands in the environment — `package.json` scripts, `Makefile`, the CI config — rather than assuming them.

Green means green. A pre-existing failure is worth reporting, not adopting: say which failures your change caused and which were already there.

## Step 5 — Check yourself against the ACs

Walk the task's acceptance criteria one at a time and tick only what a test or a real run actually verified. Anything you couldn't verify stays unticked and gets named in your report — an unearned checkbox is worse than an empty one, because it stops the next person looking.

## Step 6 — Review

Run the `code-reviewer` skill against this task's changes.

Fix every **Blocking** finding, then re-run Step 4. Report **Should-fix** and **Nice-to-have** to the user and let them decide — acting on them yourself is how a scoped task turns into an unscoped one.

## Step 7 — Land it

1. Set the task file's `Status` to `done`, with the acceptance criteria ticked as Step 5 left them.
2. Commit to the **current branch**. Message: the task number and title on the subject line, the ACs delivered in the body.
3. Tell the user what landed, what you left unticked, and which review findings you didn't act on.

Do not push, open a PR, or switch branches. The next task is the next run of this skill.

## Anti-patterns

- **Building past the acceptance criteria.** Everything you write traces to a criterion of *this* task. Groundwork for the next task belongs to the next task.
- **Touching Out of Scope.** The SPEC already decided; a task cannot overrule it.
- **All the tests, then all the code.** That's horizontal slicing — see `tdd`.
- **Editing other tasks' files.** You update the `Status` of the one you're implementing, nothing else.
- **Committing before green**, or before the review's Blocking findings are fixed.
- **Silently repairing the breakdown.** A missing dependency, a criterion the task can't satisfy, a blocker `to-tasks` didn't see — report it; changing the task set is the user's call.

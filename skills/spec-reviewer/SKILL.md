---
name: spec-reviewer
description: Review a SPEC for development-readiness — checks Why/What/How/acceptance criteria plus traceability, internal contradictions, and undefined gaps, then reports a verdict with graded findings. Use when the user wants a spec reviewed, audited, or checked before implementation starts.
---

Review a SPEC and answer one question: **could a competent implementer build this without guessing?**

You are a reviewer, not the author. Find gaps; do not rewrite the spec, restructure it, or comment on its prose. This skill is **read-only** — it ends at the report. Touch the SPEC only if the user says so at the very end, and never start implementing the feature itself.

Write the report in whatever language the SPEC is written in.

Do not spawn subagents — this review checks the SPEC's factual claims against the real codebase, and a subagent's summary is not evidence. Read and search yourself, in this context.

## Step 0 — Locate and classify

Take the spec path from the skill argument. If none was given, glob `docs/specs/*/spec.md`; if several exist, let the user pick with a multiple-choice prompt — never review one they didn't intend.

Then classify it, because the rubric flexes on both axes:

- **Template**: does it follow `clarify-to-spec` (Problem Statement / Solution / User Stories / Acceptance Criteria / Implementation Decisions / Testing Decisions / Out of Scope / Further Notes)? If yes, also check each section for presence and substance. If it's some other format, judge the four dimensions wherever they actually live — a spec is not defective for having different headings.
- **Kind**: a code-change spec has Implementation and Testing Decisions; a plan/decision spec has a single Decisions section instead. Don't report a missing Testing Decisions section on a spec that isn't about code.

## Step 1 — Build the index

Every dimension below reads from this, so extract it once, up front:

- Story numbers, AC numbers, and each AC's `(stories: …)` tag.
- The seams named in Testing Decisions, **which ACs are declared manually verified and on what stated reason, and the test levels declared deliberately omitted**.
- The Out of Scope list.
- Every factual claim the spec makes about the world: existing modules, functions, packages, versions, prior art, "there is no existing X".

## Step 2 — The seven dimensions

D1–D4 are the four everyone asks for. **D5–D7 are where most real defects hide** — a spec can pass D1–D4 cleanly and still be unbuildable.

### D1 — Why: does the problem hold up?

- Is the pain written from the user's perspective, or reverse-engineered from the solution the author already wanted?
- Why now — what is inadequate about the current state?
- Is it clear what success looks like?

Anti-pattern: the Problem Statement is just the Solution rephrased in the negative ("there is no X" where X is the feature).

### D2 — What: is the scope closed?

- Does the Solution answer every pain named in the Problem Statement? Anything in the Solution that answers no stated pain is scope creep; any pain with no solution is a hole.
- Do the user stories have a real actor, feature, and benefit — and is each one externally observable? ("the system should be fast" is not a story.)
- **Are there non-happy paths?** Errors, empty states, boundaries, concurrency and races are the most commonly missing group as a whole — if every story describes something going right, say so.
- Is there an Out of Scope section? Its absence is itself a finding: nothing bounds the work.

### D3 — How: does the implementer still have to guess?

- Module boundaries and dependency direction; interfaces, types, contracts.
- Data model and state shape.
- External dependencies and versions — including the test runner and build tooling for a greenfield project.
- **Initial and default state.** Routinely missing, routinely guessed wrong.
- Error handling and failure paths — not just what happens when everything works.
- Where a decision was deliberately deferred, is it marked as deferred rather than simply absent?

Anti-pattern: file paths or large runnable code blocks. The template forbids them because they go stale; a type shape or state machine fragment is the allowed exception.

### D4 — Acceptance criteria: observable and verifiable?

- Is each `Then` an externally observable outcome, not an internal state change ("the reducer sets `phase` to `done`" is untestable as written)?
- Is each `Given` complete enough to reproduce the scenario without inventing setup?
- Is each AC tagged to the stories it verifies?
- Do the ACs cover the risky and edge-condition flows, or only the happy paths? Not every story needs an AC — but every dangerous flow does.

### D5 — ★ Traceability and verifiability

The dimension most reviews skip, and usually the highest-yield one.

**5a — Story ↔ AC coverage.** List stories with no AC. Report only the ones that are *high-risk and unverified* — subjective quality bars, accessibility, security, anything expensive to get wrong. Do not report the raw count of uncovered stories; the template explicitly does not want one AC per story.

**5b — AC ↔ test seam.** Walk every AC and ask: *what actually verifies this?* Automated test, manual check, or nothing. Then cross-check against Testing Decisions and Out of Scope. **An AC with neither a seam that observes it nor a declared manual check has no path to verification at all** — the spec has acceptance criteria that cannot be accepted. The case that hides best: no named seam can both exercise the AC's conditions and observe its outcome, while E2E — the remaining candidate — is a test level the Testing Decisions deliberately omits. That is Blocking, and it is invisible to a D1–D4 pass.

A manual check counts as a verification path only where the spec names the AC it covers, says who does what, and gives the reason it can't be automated. "Verified manually" on its own is the absence of a plan — and downstream it is read as permission to skip the test.

**5c — Reverse traceability.** Does every behaviour Testing Decisions says will be verified trace back to some AC or story? Verification work with no stated purpose usually means an unstated requirement.

### D6 — ★ Consistency and fact-checking

**Internal contradictions.** Two decisions that cannot both hold. These read fine in isolation and only surface when you hold them side by side — accessibility requirements versus an interaction decision that defeats them, a caching decision versus a freshness requirement.

**Technical soundness.** Does the described mechanism actually produce the effect the spec claims for it? Check formulas, algorithms, and API semantics against what they really do, not against the author's summary of them. An implementer will copy the described mechanism verbatim, so a wrong description ships as a bug.

**Terminology.** One concept, one name. Two names for one thing become two implementations.

**Fact-check against the codebase — this step is mandatory, not optional.** Read the repo and verify every claim from the index: do the referenced modules, functions, and packages exist? Are versions and APIs current? Is "no existing prior art" actually true, or is there a pattern already in the tree that should be reused? A spec built on a module that doesn't exist is the most expensive kind of wrong.

**Magic numbers.** Does each constant have a source, or is it at least labelled as a guess to be tuned?

### D7 — ★ Non-functional and operational

Performance budgets, platform/browser support, accessibility target level, i18n, security and privacy, data persistence and migration, observability.

**Tailor this to the project — skip what doesn't apply, and never manufacture findings to fill the dimension.** Anything already listed in Out of Scope is a decision, not a gap.

## Step 3 — Grade and rule

**Blocking** — the implementer cannot proceed without guessing, or will confidently build the wrong thing. Undefined defaults; an AC with no verification path; two mutually exclusive decisions; a reference to something that doesn't exist; a mechanism described incorrectly.

**Should-fix** — a sensible default exists but could reasonably be guessed wrong, or a high-risk story has no acceptance criterion.

**Nice-to-have** — an undocumented rationale for a real trade-off, inconsistent terminology.

Verdict, one of three:

- `✅ 可開工` — no Blocking findings.
- `🟡 補完 N 條 Blocking 後可開工` — where most reviewed specs land.
- `🔴 建議回到 clarify-to-spec 重新釐清` — reserved for a broken Why or an unclosed What. A spec with gaps in How is not this; a spec whose problem or scope is unresolved is.

**The rule that keeps this review honest: every finding must name the step where an implementer stalls or builds the wrong thing.** If you cannot name that step concretely, the finding is noise — delete it.

## Step 4 — Report

1. The verdict, one line, with a one-sentence justification.
2. A four-dimension table: dimension / where it lives in this spec / assessment. This directly answers "does it have Why, What, How, and acceptance criteria".
3. **Blocking** findings. Each one: the problem in a sentence → where in the spec → what concretely goes wrong → the sentence that would fix it.
4. **Should-fix**, same shape, more briefly.
5. **Nice-to-have**, one line each.
6. Traceability summary: only the high-risk uncovered stories and the ACs with no verification path. Not a full matrix dump.
7. Close with a multiple-choice prompt: apply the fixes to the SPEC, or leave it. Recommended option first, and a last option for an answer of their own. Where a gap needs a human decision (which default to pick, which trade-off to take), present the candidates as options — do not decide it yourself and write it in.

## Anti-patterns

- **Manufacturing findings.** A clean spec gets a clean report. Padding a review with generic observations to look thorough is worse than a short review, because it buries the findings that matter.
- Rewriting style, wording, or structure. Not your job.
- Raising anything the spec explicitly placed in Out of Scope.
- "I would have designed it differently." Design taste is not a completeness gap. Report it only when the spec's own choice breaks something else it promises.
- Editing any file before the user asks at Step 4.

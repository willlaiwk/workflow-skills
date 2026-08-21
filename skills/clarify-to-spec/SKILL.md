---
name: clarify-to-spec
description: Interview the user one question at a time to clarify a plan, decision, or idea, then write a SPEC file. Use when the user wants to stress-test their thinking, pin down requirements, or turn a rough idea into a spec.
---

Clarify a plan, decision, or idea by interviewing the user **one question at a time**, then synthesize the result into a SPEC file.

Two phases. Phase 1 finds the decisions; Phase 2 writes them down. Do not implement anything — this skill ends at the spec.

Write in whatever language the user is writing in — questions, summaries, and the spec itself.

## Phase 1 — Interview

Model the problem as a **design tree**: every decision branches into the decisions that hang off it. The **frontier** is every decision whose prerequisites are already settled — the questions you can ask _now_ without guessing at answers you haven't heard yet.

**Ask exactly one question per turn.** Pick the highest-leverage question on the frontier: the one that collapses the most downstream branches, or the one that's most expensive to get wrong. Ask it, then stop and wait. Do not preview the questions coming after it. Do not bundle two questions into one.

Each answer reshapes the tree — settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next single question.

### How to ask

**Always ask with a multiple-choice prompt** — on Claude Code that is the `AskUserQuestion` tool, with exactly one entry in `questions`; on any other agent, its equivalent, or a plain numbered list. Put your recommended option first and mark it `(recommended)`. **Always leave a last option for an answer of the user's own** — "none of these, I'll say it myself". Where the prompt mechanism supplies that escape hatch automatically (Claude Code's does), don't add a second one.

**Never ask an open-ended question.** The user may not know what they want yet — an open question hands the thinking back to them and gets a shrug. Your job is to convert every fuzzy area into 2–4 concrete, mutually exclusive candidate answers they can simply react to. Reacting to a real option is easy; inventing one from nothing is not.

If you can't name concrete candidates for something, that's not a signal to ask openly — it's a signal you haven't researched enough. Go read the code, the docs, the prior art, then come back with candidates.

When a topic genuinely has many possible answers, pick the 3–4 most plausible and let that escape hatch catch the rest. It belongs to the user; it is not yours to fall back on.

Give every option a `description` that says what it actually means and what it costs — the tradeoff, not a restatement of the label. Where the choice is between concrete artifacts the user needs to see side by side (a file layout, a format, a schema shape, a snippet), put them in `preview`.

**Always give your recommended answer.** The user should be able to say "go with yours" without thinking from scratch. A question with no recommendation is a question you haven't thought about hard enough.

Before each question, emit one progress line so a one-at-a-time interview doesn't feel endless:

```
Settled: <N> · frontier: ~<M> left
```

### Facts are your job; decisions are the user's

When a question needs a fact from the environment — file contents, an existing implementation, a package version, a config value — go find it yourself: read the file, search the code, fetch the page. Never ask the user for something you could look up. Look it up first, then ask the decision that depends on it.

Don't spawn subagents for a fact you know where to find — a targeted read or search is cheaper and gives you the fact itself, not a summary of it. In a one-question-at-a-time interview the lookup sits on the critical path, so a subagent's cold start buys you nothing.

The exception is a genuinely wide search — sweeping an unfamiliar codebase across many files and naming conventions for a small answer. There the fan-out is worth the handoff; dispatch a read-only search subagent, where your agent has one, and keep the file dumps out of the interview.

### When Phase 1 ends

The frontier is empty: every branch visited, nothing silently assumed. Summarize the shared understanding and get the user's confirmation before writing anything.

### When to skip Phase 1

Skip straight to Phase 2 if the user says to just write the spec, or if the conversation so far already covers every decision the spec needs. Don't re-interview ground you've already covered.

## Phase 2 — Write the SPEC

1. Choose the path: `docs/specs/<spec-slug>/spec.md`, relative to the project root, with a kebab-case `<spec-slug>` describing the feature. Create the directory if it doesn't exist.

2. If this involves code changes, sketch the **seams** you'd test the feature at before writing. Prefer existing seams to new ones. Use the highest seam possible. The fewer seams, the better — one is ideal. Check all three with the user — the seams, whatever will need a manual check instead of a test, and any test level you're deliberately omitting — then write.

3. Write the file using the template below and tell the user the path. **Stop there. Do not start implementing.**

### Template

```markdown
# <Title>

## Problem Statement

The problem the user is facing, from the user's perspective.

## Solution

The solution to that problem, from the user's perspective.

## User Stories

A LONG, numbered list covering every aspect of the feature:

1. As a <actor>, I want <feature>, so that <benefit>

Example: As a mobile bank customer, I want to see the balance on my accounts,
so that I can make better informed decisions about my spending.

## Acceptance Criteria

Gherkin, but only for the flows that earn it: the critical paths, the risky
ones, the ones with real edge conditions. Not one per story. Tag each with the
stories it verifies.

### AC1 — <flow name>  (stories: 3, 7)

    Given <precondition>
    When  <action>
    Then  <observable outcome>

## Implementation Decisions

The decisions settled during the interview: modules built or modified, their
interfaces, architectural choices, schema changes, API contracts, specific
interactions.

Do NOT include file paths or code snippets — they go stale fast.

Exception: if a decision is captured more precisely by a schema, type shape, or
state machine than by prose, inline just that fragment. The decision-rich parts
only, not a working demo.

## Testing Decisions

- What makes a good test here (test external behavior, not implementation details)
- The seams the tests observe behaviour at — the ones agreed with the user above
- Which ACs a manual check verifies instead of a test, who performs it, and why it can't
  be automated — this is the only thing that authorises `implement` to leave the red → green
  loop, so an AC not named here gets a test
- Which test levels are deliberately omitted, with the reason
- Prior art — similar tests already in the codebase

## Out of Scope

What this spec explicitly does not cover.

## Further Notes

Anything else worth recording.
```

For a plan, decision, or idea that isn't a code change, replace **Implementation Decisions** and **Testing Decisions** with a single **Decisions** section. Everything else stays.

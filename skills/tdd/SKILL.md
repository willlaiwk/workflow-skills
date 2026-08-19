---
name: tdd
description: The red → green loop and the rules that make its tests worth keeping — what a good test is, which seam to test at, and the anti-patterns that produce tests nobody trusts. Use when building a feature or fixing a bug test-first, or when the user mentions TDD or red-green.
---

Reference for building test-first. This is material to consult, not a session to run — `implement` reads it before and during its loop, and you can read it on its own.

Consult it before the first test, not after the loop has gone wrong.

## What a good test is

A test verifies behaviour through a public interface. The code underneath can change entirely; the test shouldn't. A good test reads like a specification — "user can checkout with valid cart" names a capability — and survives a refactor because it never looked inside.

See [tests.md](tests.md) for the good/bad pairs and the mocking rules.

## Seams — where tests go

A **seam** is the public boundary you observe behaviour at without reaching inside.

**No test is written at an unconfirmed seam.** Take the seams from the SPEC's Testing Decisions where it names them; where it doesn't, name the ones you would use and confirm with the user before writing anything. You can't test everything — agreeing the seams up front is how the effort lands on critical paths and complex logic instead of on every edge case.

Use the highest seam that still observes the behaviour, and the fewest seams you can. One is ideal.

## Rules of the loop

- **Red before green.** The failing test comes first, and you watch it fail *for the reason you expect* — a test that has never been red proves nothing, and one that fails on a typo proves something else. Then write only enough code to pass it.
- **One slice at a time.** One seam, one test, one minimal implementation, then repeat. Each test is a tracer bullet that responds to what the last cycle taught you.
- **Refactoring is not part of the loop.** It belongs to the review stage — see `code-reviewer`.

## Anti-patterns

- **Implementation-coupled** — mocks internal collaborators, reaches for private methods, or verifies through a side channel (querying the database instead of asking the interface). The tell: the test breaks on a refactor while the behaviour is unchanged.
- **Tautological** — the assertion recomputes the expected value the way the code computes it (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand with the same algorithm), so it passes by construction and can never disagree with the code. Expected values come from an independent source of truth: a known-good literal, a worked example, the acceptance criterion.
- **Horizontal slicing** — all the tests first, then all the implementation. Bulk tests verify *imagined* behaviour: you commit to a test structure before understanding the implementation, and the suite goes insensitive to the changes that matter.
- **Green by concession** — reaching green by weakening the assertion, skipping the test, or widening the expectation to whatever the code happened to return. When a test won't pass, the code is wrong until you have proven the test is.

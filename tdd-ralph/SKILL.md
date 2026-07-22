---
name: tdd-ralph
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle — consult them before and during the loop, not after.

When exploring the codebase, read `CONTEXT.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching.

## What a good test is

Tests verify behavior through public interfaces, not implementation details. Code can change entirely; tests shouldn’t. A good test reads like a specification — “user can checkout with valid cart” tells you exactly what capability exists — and survives refactors because it doesn’t care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams — where tests go

A **seam** is the public boundary you test at: the interface where you observe behavior without reaching inside. Tests live at seams, never against internals.

Before writing any test, identify and record the seam under test. No test is written at an unnamed seam.

Prefer the highest stable public boundary that can verify the behavior end to end:

* HTTP endpoint
* CLI command
* public module API
* service method exposed to other modules
* event handler input and observable output
* UI interaction and visible result

If multiple seams are plausible, choose the seam that is most public, behavior focused, and least coupled to implementation details. Record the choice briefly before writing the test.

If no public seam can be identified, stop and report the ambiguity instead of testing internals.

Ask internally: “What’s the public interface, and which seam verifies this behavior without reaching inside?”

## Anti-patterns

- **Implementation-coupled** — mocks internal collaborators, tests private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological** — the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth — a known-good literal, a worked example, the spec.
- **Horizontal slicing** — writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead — one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** Write the failing test first, then only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** It belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle. Get the intended behavior green first, then review the completed diff.

## Workflow

### 1. Planning

Before writing any code:

- [ ] Read `CONTEXT.md if it exists
- [ ] Respect ADRs in the area being touched
- [ ] Define what interface changes are needed
- [ ] Identify the seam or seams under test
- [ ] Define which behaviors to test and prioritize them
- [ ] Identify opportunities for [deep modules](deep-modules.md) (small interface, deep implementation)
- [ ] Design interfaces for [testability](interface-design.md)
- [ ] List the behaviors to test (not implementation steps)

Planning must stay lightweight. Do not turn it into a full upfront test plan. The goal is to name the public boundary, choose the first behavior, and start the first red test.

### 2. Tracer Bullet

Write ONE test that confirms ONE behavior through ONE identified seam:

```
RED:   Write test for first behavior → test fails
GREEN: Write minimal code to pass → test passes
```

This is your tracer bullet. It proves the path works end to end through the public interface.

### 3. Incremental Loop

For each remaining behavior:

```
RED:   Write next test → fails
GREEN: Minimal code to pass → passes
```

Rules:

- One identified seam at a time
- One test at a time
- One behavior per test
- Only enough code to pass the current test
- Don’t anticipate future tests
- Don’t add speculative features
- Keep tests focused on observable behavior
- Let each completed cycle inform the next test

### 4. Review Handoff

After all intended behaviors are green, stop the TDD loop.

Refactoring is not part of the red → green implementation cycle. It belongs to the review stage.

Hand off the completed diff to the `code-review` skill. The review checks the change along two separate axes:

- Standards: whether the diff follows the repo’s documented coding standards and smell baseline
- Spec: whether the diff faithfully implements the originating issue, or spec

Do not run code review inside each red → green cycle. Run it after the intended vertical slices are green.

If the review finds issues, handle them as follow-up work:

- For behavior or spec issues, return to the TDD loop with a new failing test at an identified seam
- For standards or refactor issues, make the smallest safe cleanup supported by the existing green tests
- If a standards issue reveals missing behavior coverage, add a behavior test before changing production code
- **Never refactor while red**

The TDD loop produces the green change. The `code-review` skill decides whether that green change is clean, compliant, and faithful to the spec.

## Checklist Per Cycle

```
[ ] Seam is identified and recorded
[ ] Test describes behavior, not implementation
[ ] Test uses public interface only
[ ] Expected value has an independent source of truth
[ ] Test would survive internal refactor
[ ] Test fails before implementation
[ ] Code is minimal for this test
[ ] No speculative features added
```

## Checklist After Green

```
[ ] All intended behavior tests pass
[ ] No speculative behavior was added
[ ] The completed diff is ready for review
[ ] The `code-review` skill is used for standards and spec review
[ ] Any review finding becomes explicit follow-up work
```
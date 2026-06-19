---
trigger: model_decision
description: Decide what to test, at which level, and how to name it - before or during writing a test suite. Use when asked "how should I test this", "what tests do I need for X", "is this the right level for this test", or when a suite is slow/brittle/duplicative and needs rebalancing. Steers toward testing observable behavior over implementation, and the cheapest level that still catches the bug.
---

# test-suite-design - what to test, at which level

Decide the *shape* of a test suite: which behaviors deserve a test, at what level
(unit / integration / e2e), and how to write them so they survive a refactor.
The goal is a suite that fails when behavior breaks and stays green when only the
implementation changes.

## When this applies

- "How should I test this module / endpoint / feature?"
- "What's missing from these tests?" / "Is this over-tested?"
- A suite is slow, flaky, or rewritten every refactor - rebalance the levels.
- New service or feature: deciding the test split before writing code.

## Method - in priority order

**1. Pick the level by blast radius and cost, not by dogma.**
Two shapes, pick deliberately:
- **Pyramid** (many unit, fewer integration, few e2e) fits logic-heavy code:
  algorithms, calculations, state machines, parsers.
- **Trophy** (lots of integration, thin unit layer, few e2e) fits glue-heavy
  code: web handlers, services wiring DB + queue + API, where the bugs live *at
  the boundaries*, not inside one function.
Default to the cheapest level that can actually catch the failure. A bug in
request validation belongs in an integration test of the handler, not 9 unit
tests of private helpers that pass while the endpoint 500s.

**2. Test behavior, not implementation.**
The test should read like a spec of the contract: given this input/state, the
observable output/effect is X. Assert on return values, emitted events, persisted
state, HTTP responses - things a caller can see. Never assert on private method
calls, internal field names, or call order that the contract doesn't promise. If
renaming a private method or reordering two internal steps breaks the test while
behavior is identical, the test is coupled to implementation - rewrite it against
the observable result.

**3. Name tests as falsifiable claims.**
`test_<unit>_<condition>_<expected>` or "it <does X> when <Y>". A reader should
know what broke from the name alone, without opening the body.
- Good: `withdraw_more_than_balance_is_rejected`, "returns 404 when user is deleted".
- Useless: `test_withdraw`, `test_works`, `test_case_3`, `test_happy_path`.
The name names the behavior; the body proves it.

**4. Cover the cases that actually fail.** Per unit, in order:
empty/zero/null, the boundary (off-by-one: max, max+1, min-1), the error path
(the throw/reject - not just the success), and one representative happy path.
One sharp test per distinct behavior beats ten near-duplicate happy-path tests
that all break together and catch nothing new.

**5. Make every test independent and order-free.** No test may depend on another
running first or on leftover state. Fresh fixtures per test; no module-level
mutable shared between cases. If the suite passes only in file order, it's
already broken - see `flaky-test-triage`.

**6. Each test asserts one behavior.** A test with assertions on five unrelated
things fails ambiguously and stops at the first. Split by behavior. Shared setup
is fine; shared *assertion intent* is not.

## Don't

- Don't test the framework, the language, or the ORM - assume `+`, the router,
  and `save()` work. Test *your* logic on top of them.
- Don't write tests that re-implement the code under test to compute the expected
  value (same bug in both → green on broken). Hand-write expected values.
- Don't chase a coverage number by adding assertion-free tests that only execute
  lines - see `coverage-strategy`. Execution is not verification.
- Don't push a behavior to e2e because it's "more realistic" when an integration
  test catches the same bug in a tenth the time - see `e2e-review`.
- Don't mirror the production file tree 1:1 with one trivial test per function;
  test behaviors, which often span functions.

---

*`test-suite-design` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*

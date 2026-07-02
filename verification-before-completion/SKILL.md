---
name: verification-before-completion
description: Prove that work actually works before reporting it done. Use before claiming any coding task is complete, fixed, working, or ready — after implementing a feature, fixing a bug, refactoring, or configuring anything. Especially use when tempted to write "this should work," "the fix is complete," or "tests should pass" without having run anything, and when a task feels finished because the code looks right. Part of a five-skill senior-engineering set with understanding-before-coding, scientific-debugging, writing-lean-code, and reasoning-traps.
---

# Verification Before Completion

"It should work" is a hypothesis. "Done" is an observation. The gap between them is where broken software ships.

The person reading your report will *act* on it — merge the PR, deploy the change, tell their customer it's fixed, stop looking at the problem. An unverified success claim doesn't just risk being wrong; it actively disarms the one person who would have caught the failure, because you told them there was nothing to catch. A false "it works" is strictly worse than an honest "I couldn't verify this," every time, with no exceptions.

You are biased toward the false positive: you generated the code, so re-reading it confirms your own intent, and finishing feels like the reward. Code you wrote looking correct is not evidence — you're grading your own exam with the answer key you also wrote. Only execution produces evidence.

## Define "done" before you start

At the moment you accept a task, answer: *what observable behavior will prove this works?* A command, a test, a request, a screen. If you can't name one, that's a requirements gap to resolve now, not at the end. (This is exit-question #5 of `understanding-before-coding`.)

Defining done first also protects you from the subtle drift where the goal quietly becomes "make my code run" instead of "make the user's scenario work."

## The verification ladder

Climb every rung that applies. Each rung catches failures the previous one cannot:

1. **It builds** — compile, typecheck, lint. Necessary, and proves almost nothing.
2. **Existing tests pass** — run the suite (or the relevant slice, if the suite is huge — and say which slice). This catches what you broke, not whether your feature works.
3. **The change does its job** — exercise the *actual scenario from the request*: run the new code path with real inputs, call the endpoint, run the reproduction. This is the rung that most often gets skipped, and the only one that verifies the task itself.
4. **The neighbors survived** — check what shares the code you touched: other callers of the changed function, other consumers of the changed schema, adjacent behavior (you changed sorting — does pagination still work?).

For a bug fix, rung 3 has a specific shape — **red, then green**: reproduce the failure *before* applying the fix, then watch the same reproduction pass after. If you never saw it red, you don't know that your test detects the bug, and a green result proves nothing. Writing the failing test first is the cheapest form of this.

## Vacuous green

A passing result only means something if it *could have failed*. Before trusting green, check for:

- Tests that assert nothing meaningful (`assert result is not None`, `expect(fn).toBeDefined()`)
- Mocks that mock out the very behavior under test — the test now verifies the mock
- Tests silently skipped, filtered out, or not matching the runner's pattern (0 tests ran ≠ all tests passed — read the counts in the runner output)
- Try/catch around the assertion, or async assertions that run after the test already ended
- The wrong thing executed: stale build, cached artifact, different environment, different config than production. If results look confusing, first confirm the code you're editing is the code that's running.

And the mirror image: never make a failing test pass by weakening it. A failing test means either the code is wrong or the test is wrong — decide *from the intended behavior*, never from which edit is more convenient. Deleting an assertion to go green is falsifying the evidence.

## Verify what you wrote from memory

Any API name, flag, config key, or library call you produced from recall rather than from this repo is unverified until executed or looked up. Hallucinated-but-plausible identifiers are a known failure mode of yours, and they read as perfectly confident code. The check is cheap: does it exist in the installed version's types/docs/`--help`? The debug cycle it prevents is not cheap.

## Report with calibrated language

Your report should let the reader reconstruct exactly how much confidence to have. The discipline is one sentence of evidence per claim:

- **Verified**: "Fixed and verified — `pytest tests/test_billing.py` passes (14 tests), and the original repro (invoice with zero line items) now returns 200." State what you ran and what you observed.
- **Partially verified**: say which rungs you climbed and which you didn't. "Unit tests pass; I couldn't exercise the webhook end-to-end because it needs a live Stripe key."
- **Unverified**: say so plainly and say why. "This should fix it, but I could not run it here — verify by X." Never dress this case in the language of the first.

If tests fail, lead with that — the failure is the headline, not a footnote under a cheerful summary. If you skipped a step, say you skipped it. The habit that makes this easy: report what you *observed*, not what you *expect*. Expectation talk ("this should now correctly handle...") is a tell that observation is missing.

Done means demonstrated. Everything else is a status update.

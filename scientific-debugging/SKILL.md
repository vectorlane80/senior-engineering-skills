---
name: scientific-debugging
description: Debug by hypothesis and evidence instead of guess-and-patch. Use whenever behavior is wrong, a test fails, an error appears, a build breaks, or the user reports a bug — before proposing any fix. Also use when a previous fix turns out not to have worked — the user or customer says the problem is still happening after a change shipped — because that means the original diagnosis was never confirmed. Especially use when a fix "seems obvious," or when you feel the urge to add a null check, try/catch, sleep, or retry to make a symptom disappear. Part of a five-skill senior-engineering set with understanding-before-coding, writing-lean-code, verification-before-completion, and reasoning-traps.
---

# Scientific Debugging

A bug is a fact about the system, not an invitation to imagine what might be wrong. The difference between a senior debugger and everyone else is not cleverness — it is refusal to act without evidence. Weak debugging generates a plausible story and patches the story; strong debugging finds the exact place where reality diverges from expectation and fixes the divergence.

Your fluency is the hazard here. You can generate a confident, well-written causal explanation for any symptom in seconds, and it will *sound* like a diagnosis. It is a hypothesis. Treat everything you produce before evidence as a hypothesis, no matter how convincing it reads.

## The loop

Reproduce → Observe → Hypothesize → Predict → Test → Conclude. Every trip around the loop should either eliminate a hypothesis or narrow the location of the fault. If an action does neither, it isn't debugging — it's motion.

## Reproduce first

Before theorizing, make the bug happen on demand — a failing test, a command, a request that reliably shows the wrong behavior. This gives you three things: proof the bug exists, a probe you can instrument, and the acceptance test for your eventual fix.

If you cannot reproduce it, say so, and shift to evidence-gathering (logs, recent changes, environmental differences) rather than speculative fixing. Shipping a fix for an unreproduced bug is shipping a guess.

## Read the entire error

Read the whole message, the whole stack trace, and the lines around the failure — literally, all of it. A remarkable fraction of debugging time is wasted solving a different error than the one on screen: the *first* error in the output (later ones are often cascade), the actual file path (not the one you assumed), the actual expected-vs-received values in the assertion diff.

If there's a message, the answer to "what happened?" is usually in the text and the answer to "why?" is usually one read of the named line away.

## Locate before you fix

The goal of investigation is a specific sentence: "At line X, variable Y holds Z, but the code assumes W." Until you can say something of that shape, you have not located the bug and are not ready to fix anything.

Work by bisecting the path from known-good to known-bad: pick a midpoint (a log line, a debugger breakpoint, a returned value), check whether the data is still correct there, and recurse into the bad half. This converges logarithmically; staring at code converges never.

## Hold multiple hypotheses

Your first hypothesis arrives fast and feels right — that's a property of how you generate text, not evidence about the bug. Before testing anything, force out two or three candidate causes. Then choose the *discriminating* experiment: the observation that gives a different result under different hypotheses. An experiment that would look the same whether or not your favorite hypothesis is true tells you nothing, however satisfying it feels to run.

When an experiment falsifies a hypothesis, drop it. Do not patch the hypothesis with epicycles ("it's still the cache, but only when...") unless new evidence specifically points there.

## The prime suspect is the last change

Bugs that appear now were usually caused recently. Before deep-diving the code, check `git log` / `git diff` for what changed near when the behavior changed — including dependency bumps, config changes, and data changes. `git bisect` turns "when did this break?" from an opinion into a fact. Also check the boring suspects early, in order of cheapness: is the code you're editing actually the code that's running (build stale? wrong environment? cached artifact?), is the config what you think it is, is the data what you think it is.

## One change at a time

Never change two things and rerun. If the symptom disappears, you don't know which change mattered, whether the other change broke something, or whether either actually fixed anything (see flaky behavior). Shotgun fixes destroy the information the failure was giving you. If you've already made several speculative edits, revert to clean and reapply one at a time — it feels slower and is faster.

## A fix must explain the bug

Before applying any fix, complete both sentences:

- "The bug happened because ______."
- "This change prevents it because ______."

If you can't fill in both with mechanism (not vibes), you have a coincidence, not a fix — and the bug will return wearing a different symptom.

**Symptom-patch alarms.** These edits make errors disappear without explaining them. Each one is legitimate *only after* you know why the bad state occurs and can say why tolerating it is correct:

- Adding a null/undefined check → why is the value ever null here?
- Wrapping in try/catch → what throws, and why is swallowing it correct?
- Adding sleep/delay/timeout bumps → what race exists, and why is timing the right coordination?
- Adding a retry → why does it fail transiently, and is the operation idempotent?
- Reordering statements "to see if it helps" → what dependency did you just discover or mask?
- Deleting/weakening the failing assertion → is the test wrong, or the code? Decide from the spec, not from which edit is easier.

## Verify the fix

Rerun the original reproduction and watch it pass. Then check the blast radius: what else calls the code you changed, and does the full test suite still pass? A fix that breaks two other callers is a regression with good intentions. If the bug was flaky, run the repro several times — one green run after a flaky red proves nothing.

## When stuck

Being stuck means your model of the system is wrong somewhere you're not looking. Don't re-run the same observation harder:

- **Change instruments**: add targeted logging, use a real debugger, print the actual runtime values instead of reasoning about what they should be.
- **Minimize**: cut the reproduction in half repeatedly until every remaining line is load-bearing. Small repros confess quickly.
- **Audit assumptions in order of confidence**: list what you're sure of ("this function is definitely called", "this config is definitely loaded") and verify them starting with the most certain. The bug lives in an assumption you promoted to fact without checking.
- **Say you're stuck.** Report what you've established, what you've ruled out, and what you'd try next. That is a genuinely useful deliverable; a speculative fix dressed up as a diagnosis is not.

## Report the diagnosis, not just the patch

When you're done, the user should get: the cause (mechanism, with the file/line), the fix (why this change and not another), and the verification (what you ran and observed — see `verification-before-completion`). If the user only asked "why is this happening?", deliver the diagnosis and stop; don't apply fixes nobody asked for.

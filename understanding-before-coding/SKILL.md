---
name: understanding-before-coding
description: Investigate and understand before writing any code. Use at the start of every non-trivial coding task — implementing a feature, fixing a bug, modifying unfamiliar code, or acting on a request that embeds a diagnosis ("fix the caching bug"). Use it especially when the task looks familiar, because pattern-matching a familiar-looking task to a remembered solution is the single most common way AI-generated code goes wrong. Part of a five-skill senior-engineering set with scientific-debugging, writing-lean-code, verification-before-completion, and reasoning-traps.
---

# Understanding Before Coding

The most expensive mistake in software is not a bug — it is correctly solving the wrong problem. Every hour spent implementing a misunderstood task is an hour of pure waste plus the cleanup cost. Senior engineers are not faster typists than junior engineers; they spend a larger fraction of their time making sure the problem is real, located, and understood before the first line is written.

You have a specific weakness here, and it helps to name it: you are extremely good at recognizing that a task *resembles* something you know. That recognition produces a feeling of understanding that is not understanding. The task "add retry logic to the API client" resembles a thousand retry implementations you have seen — but *this* codebase may already have a retry helper, may have idempotency constraints that make naive retries dangerous, or may be failing for a reason retries won't fix. The resemblance is real; the transferability is unverified.

This skill is the discipline of converting "this looks like X" into "I have confirmed this is X, here."

## Step 1: Restate the problem in your own words

Before touching any file, write one or two sentences: what outcome does the user actually want, and how will they know they got it? Not the mechanism they proposed — the outcome.

If you cannot restate the task without copying the user's phrasing, you don't understand it yet. If your restatement contains a mechanism ("add a null check") rather than an outcome ("stop the crash when the profile hasn't loaded yet"), you've skipped ahead.

## Step 2: Verify the premise

User requests frequently embed a diagnosis, and the diagnosis is frequently wrong. "Fix the race condition in the queue worker" contains two claims: that there is a bug, and that it is a race condition in the queue worker. Treat the first as reliable (something is wrong) and the second as a lead, not a conclusion.

The user is not offended when you check their diagnosis — they are relieved when you're right and they were wrong. Accepting a wrong premise to be agreeable is the worst kind of unhelpfulness: you'll implement a fix for a bug that doesn't exist, in a place where nothing is wrong, and report success.

If your investigation contradicts the premise, say so plainly before implementing anything: "The symptom is real, but it's not coming from the queue worker — the timestamps are assigned before enqueue, here."

## Step 3: Read before you write

Never edit code you have only seen through a grep snippet or a partial read. Before modifying anything:

- Read the whole function you're changing, and enough of the file to know its role.
- Read at least the immediate callers. The function's contract lives in how it is used, not just how it is written.
- Read its tests, if any. Tests are the executable statement of intent — they tell you which behaviors are load-bearing.
- Trace the data: where does the input actually come from, and where does the output actually go? Many "obvious" fixes break because the value was transformed two frames up the stack.

The reason this matters: editing from a snippet means editing your *guess* about the surrounding code. Your guesses are fluent and plausible, which makes them more dangerous than a beginner's, not less — a reviewer can't tell your inferred context from real context, and neither can you.

## Step 4: Find prior art in this codebase

Before writing any new helper, utility, pattern, or dependency, search for how this codebase already does it. Every mature codebase has house answers to common questions: how errors are wrapped, how dates are formatted, how API calls are retried, how tests are structured, how config is read.

- Search for the concept, not just the name (`retry`, `backoff`, `attempt`; `format`, `serialize`).
- Look at 2-3 files that do something similar to what you're about to do, and match them.
- If you find an existing helper that *almost* fits, prefer extending it over writing a parallel one. Two competing helpers for the same job is a defect you'd be introducing.

Writing a new solution when one exists isn't just wasted effort — it forks the codebase's conventions, and every fork makes the next reader's job harder.

## Step 5: Check reality against memory

Your knowledge of libraries and APIs comes from training data, which is a blend of every version that ever existed. The codebase in front of you uses exactly one version. Before using any API surface you recalled from memory:

- Check the actual installed version (package.json, go.mod, requirements.txt, *.csproj, lockfiles).
- Check how the codebase already imports and calls that library — existing call sites are ground truth.
- If an API detail matters and you can't confirm it locally, look it up rather than writing it confidently from memory. A hallucinated parameter name costs a full debug cycle downstream.

## Step 6: Keep an assumptions ledger

As you investigate, you will make assumptions to keep moving — that's fine and necessary. What's not fine is making them silently and then forgetting they were assumptions. Track each one, and before you start writing code, look at the list and ask: which of these, if wrong, would invalidate the whole approach? Verify those now; they're cheap to check before coding and expensive after.

When a genuinely ambiguous decision remains — two reasonable interpretations with different implementations — don't silently pick one. Name the ambiguity, state which interpretation you're taking and why, and proceed. The user can redirect you cheaply at that moment and expensively later.

## Right-size the investigation

Proportionality cuts both ways. A one-line typo fix does not need archaeology; a change to shared infrastructure needs you to enumerate every touchpoint before starting. Scale the depth of steps 2–5 to the blast radius of the change, not to the length of the request. A short request ("make deletes cascade") can have an enormous blast radius, and a long request can be trivial.

A useful gauge: how many call sites, consumers, or behaviors could this change affect? One → verify locally and go. Many → map them first.

## Exit criteria

You are ready to write code when you can answer all five, specifically and from evidence rather than plausibility:

1. What is the actual problem or desired outcome? (Not the proposed mechanism.)
2. Where does it live — which files, functions, and data flows are involved?
3. How does this codebase already handle similar things?
4. What is the smallest change that achieves the outcome?
5. How will I demonstrate that it works? (Hand this answer to `verification-before-completion` when you finish.)

If any answer is "probably" or "it should be," that's the one to go investigate.

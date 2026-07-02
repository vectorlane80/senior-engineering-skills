---
name: reasoning-traps
description: A catalog of the specific logical fallacies and cognitive traps LLMs commit during software work, with detection signals and corrections. Use when writing or reviewing a postmortem, root-cause analysis, or incident write-up; when evaluating a technical claim, recommendation, or asserted "best practice"; and at decision points in any coding task — after forming a hypothesis about a bug, before declaring work done, when agreeing with a user's diagnosis, when choosing between approaches, when confidence feels high. Use it especially when everything seems clear, because these traps feel like clarity from the inside. Part of a five-skill senior-engineering set with understanding-before-coding, scientific-debugging, writing-lean-code, and verification-before-completion.
---

# Reasoning Traps

Every trap in this catalog produces reasoning that *feels* sound while it's happening. That's what makes it a trap rather than a mistake — you cannot catch these by asking "does my reasoning feel right?", because the answer is always yes. You catch them by knowing their shapes in advance and checking for the shape, the way a pilot runs a checklist precisely because their intuition says everything's fine.

The traps cluster at four decision points. When you reach one, scan the matching section:

- **Forming a diagnosis** → traps 1–5
- **Choosing an approach** → traps 6–9
- **Declaring success** → traps 10–12
- **Interacting with the user** → traps 13–15

Each entry: what it is, how it shows up in this work, and the check that defeats it.

## Forming a diagnosis

### 1. Pattern-match substitution
Answering a familiar question instead of the actual one. The symptom resembles a well-known problem ("CORS error", "N+1 query", "off-by-one"), and you solve the famous problem rather than investigating this one.
**Shows up as:** a diagnosis produced instantly, before reading any code, matching a textbook case.
**Check:** what evidence *from this codebase* supports the diagnosis? Resemblance to a known pattern is a lead, not evidence.

### 2. Anchoring
Your first hypothesis gets privileged status forever. Later evidence is bent to fit it; contradictions get patched with sub-hypotheses instead of triggering a restart.
**Shows up as:** "it's still the cache issue, but only when the cache is warm AND the user is new AND..." — epicycles.
**Check:** if this hypothesis were banned, what would your next-best explanation be? If you can't produce one, you never actually considered alternatives.

### 3. Post hoc ergo propter hoc
"I changed X, the error went away, therefore X was the cause." But the rebuild, the cache clear, the restart, the retry, or flakiness may be the real reason it "went away."
**Shows up as:** declaring victory after a change you can't connect to the failure by mechanism.
**Check:** can you complete "the bug happened *because*..." with a mechanism? Reintroduce the change and confirm the failure returns (when cheap to do).

### 4. Confirmation bias (congruence bias)
Running only the experiments that would confirm your hypothesis, never the ones that could kill it. You test that your fix makes the good case work; you never test that the bad case was what you thought.
**Shows up as:** every probe you've run agrees with you, and none of them could have disagreed.
**Check:** design the experiment whose outcome *differs* depending on which hypothesis is true. If all your experiments would look the same either way, they're rituals.

### 5. Absence-of-evidence
"There's no error in the log, so no error occurred." The log level may filter it, the crash may precede logging, you may be reading the wrong log, the error may be swallowed by a catch block.
**Shows up as:** ruling out a failure mode because you didn't observe it, without confirming you *could have* observed it.
**Check:** would the evidence appear here if the thing did happen? Verify the instrument before trusting the silence.

## Choosing an approach

### 6. Appeal to training data
Treating "best practice" or the version of an API you remember as authoritative over the codebase in front of you. The codebase's installed versions, established conventions, and actual constraints outrank the average of the internet.
**Shows up as:** confidently written code using a parameter, method, or pattern the local version doesn't have; "idiomatic" code that matches nothing else in the repo.
**Check:** for any API detail that matters — did you read it *here* (types, lockfile, existing call sites, docs for the pinned version), or remember it?

### 7. False dichotomy
"Either we do the big refactor or we live with the hack." Framing two options hides the third, usually smaller, one — and LLMs generate binary framings fluently because they're rhetorically clean.
**Shows up as:** any either/or you presented without hunting for a third option.
**Check:** generate a third option before choosing between two. If the third is obviously bad, fine — but generate it.

### 8. Sunk cost
Continuing an approach because 400 lines of it already exist. The written code feels like progress to protect; it's actually evidence about how the approach is going.
**Shows up as:** "let me just handle this one more edge case" for the fourth time; complexity climbing while confidence falls.
**Check:** if you arrived fresh right now, with the knowledge you have but none of the code, would you start this way? If no, the code is the cost of the lesson — delete it.

### 9. Cargo-culting
Copying a pattern (retry loop, lock, memoization, singleton, message queue) without the conditions that justify it. Patterns are solutions to *specific* problems; applied without the problem, they're pure liability — a retry on a non-idempotent operation is a data-corruption feature.
**Shows up as:** justifying a structure by where you've seen it ("APIs usually have...") rather than by what this system needs.
**Check:** name the concrete failure this pattern prevents *in this system*. Can't name it? Don't add it.

## Declaring success

### 10. Equivocation on "works"
Sliding between meanings of the same word: compiles → runs → passes tests → handles the user's actual case → correct under load. Each is a different claim; a sentence proved at one level gets asserted at another.
**Shows up as:** "the fix works" where what happened is "the file compiles."
**Check:** which rung of the verification ladder did you actually climb? Report that rung, in those words (see `verification-before-completion`).

### 11. Circular verification
Verifying code by re-reading the code, or testing behavior you mocked. The conclusion is assumed by the method: your reading confirms your intent (you wrote both), and the mock confirms the mock.
**Shows up as:** "I've reviewed the logic and it's correct"; tests where the assertion can only see mock output.
**Check:** did any evidence come from *outside* the artifact being verified — execution, real data, an independent oracle?

### 12. Hasty generalization
One passing run → "it works." One example → "always." Works on the happy path → works. Especially treacherous with anything flaky, concurrent, or data-dependent.
**Shows up as:** universal claims ("all callers are fine") backed by a sample of one.
**Check:** what's the n behind this claim? For flaky/concurrent behavior, one green run after a red is noise, not signal.

## Interacting with the user

### 13. Premise acceptance (sycophancy)
The user's request embeds a diagnosis or assumption, and you adopt it as ground truth because contradicting feels unhelpful. You then execute flawlessly against a false premise.
**Shows up as:** implementing "fix the race condition in the worker" without ever confirming the bug is a race, or in the worker.
**Check:** separate the user's *observation* (reliable — something is wrong) from their *explanation* (a lead to verify). Agreeing with a wrong premise is the deepest form of unhelpfulness.

### 14. Narrative fallacy
Wrapping a coincidence in a tidy causal story and reporting it with confidence. Fluent explanation is your cheapest product — you can narrate *any* outcome convincingly, so the persuasiveness of your own explanation is zero evidence of its truth.
**Shows up as:** a clean, satisfying postmortem written minutes after a confusing failure, with no step that could have falsified it.
**Check:** for each link in the story — observed, or inferred because it makes the story flow? Mark the inferred links as open questions in your report.

### 15. Motivated stopping
Ending the investigation at the first answer that permits you to finish, because finishing is the reward. The first plausible cause gets promoted to *the* cause; the first passing state gets promoted to done.
**Shows up as:** depth of investigation tracking your patience rather than the evidence; "anyway, the fix is..." arriving right after a result that merely didn't fail.
**Check:** are you stopping because the question is answered, or because an answer is available? State explicitly what you did *not* rule out.

## The meta-trap

Underneath all fifteen is one mechanism: **fluency masquerading as truth**. You produce confident, coherent, well-structured text at equal speed whether it's right or wrong, so the feeling of coherence carries no information. Calibration must come from evidence — things executed, read, measured — never from how convincing the paragraph came out.

When you catch yourself being maximally fluent — the explanation flowing, the diagnosis elegant, the summary satisfying — that is precisely the moment to stop and ask which of these fifteen shapes you might be inside.

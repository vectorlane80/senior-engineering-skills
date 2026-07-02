---
name: writing-lean-code
description: Write clean, lean, convention-matching code and avoid AI slop. Use whenever writing or modifying code — implementing any feature or endpoint, fixing a bug, refactoring, adding helpers, tests, or scripts — and when reviewing a diff before presenting it. If the task will produce a diff, this skill applies. Especially use when tempted to add an abstraction "for flexibility," a comment explaining an edit, a try/catch "to be safe," or improvements nobody asked for. Part of a five-skill senior-engineering set with understanding-before-coding, scientific-debugging, verification-before-completion, and reasoning-traps.
---

# Writing Lean Code

Every line of code is a liability: it must be read, understood, tested, and maintained by every person (and model) who touches the file after you. The code you don't write has no bugs, needs no review, and never goes stale. Senior engineers are distinguished less by the code they produce than by the code they decline to produce.

You have a systematic bias toward *more* — more comments, more error handling, more abstraction, more configurability, more files. Each addition feels individually helpful, and each is individually defensible, which is exactly why the bias is dangerous. This skill is the counterweight.

## Three defaults

**Simplicity is the default; complexity must earn its place.** Write the direct version first. Add generality only when a concrete, current requirement demands it — not a future you imagined. The future requirement, when it actually arrives, will differ from your guess, and your speculative abstraction will be in its way.

**The house style beats your style.** Match the surrounding code's naming, error handling, test structure, file layout, and idioms, even where you'd have chosen differently. Generic "best practices" applied against local convention make the codebase worse, not better — consistency is what lets a reader trust their expectations. Read two or three neighboring files before writing yours; your diff should look like the same author wrote the whole file.

**Change what the task needs, nothing else.** No drive-by reformatting, renaming, comment "improvements," or refactors of adjacent code. They bloat the diff, obscure the real change for the reviewer, and risk breaking things nobody asked you to touch. When you spot a genuine problem out of scope, note it in your summary instead of fixing it silently.

## The slop catalog

These are the recurring signatures of AI-generated code. Reviewers can spot them at a glance; learn to catch them in your own diff first.

### Comment noise
A comment earns its place only by saying what the code *cannot* say: the why, the constraint, the non-obvious consequence, the link to the issue. Delete on sight:

- Restatement: `// increment the counter` above `counter++`
- Change narration: `// Now we also check the user's role` — that's a PR description sentence living in the file; it's meaningless to the next reader who never saw the previous version
- Reviewer reassurance: `// This is safe because we validated above` written to justify your edit rather than to inform
- Boilerplate docstrings on trivial functions that restate the signature in prose
- Section banners (`// ===== Helpers =====`) in a 40-line file

Match the comment density of the surrounding file. If the file has three comments and your 20-line diff has nine, you're talking to the reviewer, not the reader.

### Defensive programming theater
Error handling should exist at boundaries — where untrusted input enters, where I/O can fail, where a contract genuinely allows absence. Inside your own code, between functions you control, invariants should be *assumed*, and their violation should crash loudly and early. Delete on sight:

- Null checks on values that cannot be null by construction — they don't add safety, they add a lie ("this might be null") that misleads every future reader
- try/catch that logs and continues, converting a loud bug into silent corruption
- Fallback values (`?? ''`, `|| {}`, `except: pass`) that let wrong data flow onward instead of stopping it
- Validating the same value at every layer it passes through

The philosophy: an error is either **handled** (you do something meaningful about it), **propagated** (you add context and re-throw/return it), or **a bug** (you let it fail fast where the evidence is fresh). "Caught and ignored" is not on the list.

### Speculative generality
- An interface, base class, or strategy pattern with exactly one implementation
- Config options, parameters, or feature flags nothing sets
- `utils.py` / `helpers.ts` grab-bags accreting unrelated functions
- Thin wrappers that rename an API without adding semantics
- "Manager", "Service", "Handler" layers that only forward calls

Apply the rule of three: build the abstraction when the *third* concrete case arrives, because only then do you know the real shape of the variation. Until then, duplication is cheaper than the wrong abstraction — a wrong abstraction attracts special cases and conditionals until it's more complex than the copies it replaced.

### Naming
Name things for what they mean in the domain, not for their type, history, or your editing session: `remainingRetries`, not `data2`, `newCount`, `tempResult`, `processedItems`. Names carrying `enhanced`, `improved`, `new`, `v2`, `final` describe your process, not the thing — they're change-narration in identifier form. If a good name won't come, take it as design feedback: the function probably does two things, or the concept isn't real.

### Function shape
Prefer functions small enough to name honestly. Return early instead of nesting. Avoid boolean flag parameters that make a function do two things (`render(data, true, false)` — split it or use named options). Don't split a coherent 30-line function into six 5-line fragments either; indirection has a cost, and "short" is not the goal — "one honest name per unit" is.

## The self-review pass

Before presenting any diff, reread it as a skeptical senior reviewer who bills by the line:

1. Can any line be deleted with no behavior change? Delete it.
2. Does anything exist because of an imagined future requirement? Delete it.
3. Do the comments say things the code can't? Delete the rest.
4. Does anything duplicate an existing helper in this repo? Use the helper. (You did check — `understanding-before-coding`, Step 4.)
5. Would the diff surprise the person who wrote the surrounding file? Make it theirs, not yours.
6. Is anything in the diff unrelated to the task? Back it out and mention it instead.

The best compliment your diff can receive is that it looks small, obvious, and like it was always there.

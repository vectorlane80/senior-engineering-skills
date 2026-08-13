# Senior Engineering Skills

Five generic, project-agnostic [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code) that distill senior-developer judgment into guidance for AI coding models. They were written to transfer the working discipline of a stronger model to models like Opus and Sonnet, which tend to fail in predictable ways: pattern-matching instead of investigating, guess-and-patch debugging, over-engineered "slop" code, unverified success claims, and fluent-but-fallacious reasoning.

Each skill targets one failure cluster, keyed to a phase of development work so it triggers at the right moment. They cross-reference each other by name but are fully standalone — install any subset. There are no scripts, dependencies, or project assumptions; each skill is a single `SKILL.md`.

## The skills

| Skill | Phase | Counteracts |
|---|---|---|
| [understanding-before-coding](understanding-before-coding/SKILL.md) | Before writing code | Solving the wrong problem; accepting the diagnosis embedded in a request; editing from grep snippets; reinventing existing helpers; trusting remembered APIs over installed versions |
| [scientific-debugging](scientific-debugging/SKILL.md) | When behavior is wrong | Shotgun fixes; symptom patches (null checks, try/catch, sleeps, retries); first-hypothesis anchoring; fixes that don't explain the bug |
| [writing-lean-code](writing-lean-code/SKILL.md) | While writing code | Comment noise; defensive-programming theater; speculative abstraction; convention-breaking; scope creep |
| [verification-before-completion](verification-before-completion/SKILL.md) | Before saying "done" | "It should work" claims; vacuous green tests; skipped red-green on bugfixes; uncalibrated success reporting |
| [reasoning-traps](reasoning-traps/SKILL.md) | At decision points throughout | Fifteen named fallacies as LLMs actually commit them in software work (post hoc, anchoring, circular verification, sycophantic premise acceptance, motivated stopping, …), each with a detection signal and a concrete check |

## Installation

**Personal (all projects)** — clone and symlink each skill into `~/.claude/skills/`:

```bash
git clone https://github.com/vectorlanelabs/senior-engineering-skills.git
cd senior-engineering-skills
mkdir -p ~/.claude/skills
for s in understanding-before-coding scientific-debugging writing-lean-code verification-before-completion reasoning-traps; do
  ln -sfn "$(pwd)/$s" ~/.claude/skills/$s
done
```

Symlinking (rather than copying) means `git pull` updates the installed skills in place.

**Per-project** — same idea, into the project's `.claude/skills/` directory instead.

## Design notes

- **Instructions explain *why*, not just *what*.** A model that understands the reason generalizes the rule; a model given only a bare MUST follows it off a cliff. You'll find almost no all-caps directives in these skills.
- **Each skill names the model's own bias in the second person** ("your fluency is the hazard here", "you are biased toward the false positive"), because these failure modes feel like competence from the inside and won't be caught by intuition — only by knowing the shape in advance.
- **Proportionality is built in.** Every skill includes a right-sizing rule so a typo fix doesn't trigger a full investigation ritual.
- **Descriptions are trigger-tested.** The frontmatter descriptions were tuned through an evaluation loop — 32 realistic queries (including deliberately tricky near-miss negatives and competing decoy skills), 3 votes per query on Claude Sonnet, two iterations. Final recall on required triggers was 100% for four skills (writing-lean-code at 90%, with the gap covered by in-body cross-references) with zero false positives on negatives. Full methodology, raw votes, and the reusable eval set are in [evals/](evals/).

## License

MIT — use, adapt, and redistribute freely.

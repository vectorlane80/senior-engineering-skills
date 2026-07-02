# Trigger-Optimization Report — Senior Engineering Set

**Date:** 2026-07-02
**Method:** The official `run_loop.py` requires an authenticated `claude` CLI (installed here, but not logged in), so the loop was run with an equivalent harness: Claude Sonnet subagents shown a realistic 9-skill available-skills list (the 5 set skills + 4 decoys: pdf, xlsx, dashboard-builder, deep-research), deciding per query which skills to load. 32 queries (20 positive, 12 tricky negatives), 3 votes per query per iteration. Sonnet was chosen deliberately — it is the model these skills target.

**Caveat:** This simulates the triggering decision rather than exercising the real Claude Code harness end to end. Directionally reliable, but worth spot-checking in real sessions.

## Scores (required-skill recall; false positives on negatives in parens)

| Skill | Iteration 1 | Iteration 2 |
|---|---|---|
| understanding-before-coding | 24/24 (0) | 24/24 (0) |
| scientific-debugging | 22/24 (0) | 21/24 (0) — see q12 note |
| writing-lean-code | 19/21 (0) | 19/21 (0) |
| verification-before-completion | 12/12 (0) | 12/12 (0) |
| reasoning-traps | 6/9 (0) | 9/9 (0) |

All 12 negatives (README writing, JSON→YAML, regex explanation, gift advice, etc.) stayed clean in both iterations, and the decoy skills correctly won the pdf/xlsx queries.

## Description changes applied after iteration 1

- **reasoning-traps** — the postmortem query (q12) missed 0/3. Postmortems/root-cause write-ups/claim evaluation moved to the front of the description. Result: 3/3.
- **scientific-debugging** — "customer says still broken after the fix" (q10) missed 2/3. Added an explicit failed-fix trigger clause. Result: 3/3.
- **writing-lean-code** — the feature-implementation query (q16) picked only 1/3. Added "implementing any feature or endpoint... If the task will produce a diff, this skill applies."

## Residuals (accepted, not worth a third iteration)

- **q12 trade-off:** with reasoning-traps now owning postmortems, scientific-debugging stopped co-triggering there (3/3 → 0/3). For a *write-up* task reasoning-traps is arguably the right primary skill, and its body covers the same post-hoc/narrative failure modes, so this was accepted rather than fought.
- **q16 (writing-lean-code at 1/3):** on "implement X and verify it" queries, Sonnet loads understanding-before-coding + verification-before-completion (both explicitly cued) and treats lean-code as implied. Mitigated in-body: understanding-before-coding's prior-art step and self-review cross-references hand off to writing-lean-code once work starts. Pushing the description harder risks over-triggering; declared converged.

## Files

- `trigger-eval.json` — the labeled query set (reusable for future iterations, including via the official `run_loop.py` once `claude` CLI is authenticated: `claude` → `/login`).
- `iteration-1/votes.json`, `iteration-2/votes.json` — raw votes.

---
name: review
description: Produce an evidence-backed local code-review verdict.
disable-model-invocation: true
---

# SDD — Review

*You have already been invoked; these instructions are now active context, not a pending action. Do not call the Skill tool to invoke this skill again.*

Review local code only and write one verdict at `docs/reviews/<slug>/review.md`, or return it inline with `--mode=inline`. Route remote PR URLs to `$prs-review`; this skill never fixes code or changes a remote.

## Ground and resolve

1. Read `docs/codebase/context.md`, `CLAUDE.md`, and `REVIEW.md` when present. If the map is absent, continue with `grounded: no` and state the limitation. Lock the prompt language for report prose and narration.
2. Resolve the target with `node scripts/review.js resolve <arg>`. Support diff, file/directory/glob, commit/range/tag, full audit, and pasted code. If both working changes and branch diff are plausible, ask which target to review. Declare the base, any risk/churn sampling, generated files, and deprioritized files; an empty target produces no findings.
3. Load a matching spec only when one exists; otherwise disable the spec lens. Load confirmed lessons as priors only.

## Falsify findings

1. The orchestrator delegates and synthesizes; it does not judge source, promote a hypothesis, or override a verifier. Decide which lenses to commission with `review.js lenses --manifest <json>`; commission **only** the lenses it returns as `on`, each a fresh blind subagent fed its `review.js slice`. Lenses return hypotheses, never verdicts. Read [review lenses](references/review-lenses.md) when creating these briefs.
   - The gate reads added lines, not paths, and **fails open**: no diff text, unknown language, or any ambiguous signal commissions the lens. `--lens <a,b>` forces one on. Every skipped lens is reported verbatim with its reason in the report's `Gates:` line — an undeclared skip is a blind spot, so it never ships silently.
   - **A lens never explores outside the diff.** Hypotheses are anchored to added lines; a lens has no `Explore` budget. Only the F3 verifier may spawn a focused `Explore` subagent, and only to confirm or refute a hypothesis already anchored to a `file:Lline` in the diff. A finding with no such anchor is discarded, never promoted by exploration.
   - When `review.js lenses` reports `research.on`, and only then, commission one research subagent for the regulated domain it names (fiscal/SEFAZ, payments/BCB, privacy, published standards). A research-derived finding may be a **blocker only when it cites an official-source URL** (SEFAZ portal, BCB, the standard's own spec); without that citation it is a question for the author. Model recall is not a source.
2. When the security lens is commissioned and `semgrep` is on PATH, run `semgrep --config auto --error --json` over the target's files first and hand its findings to the lens as a deterministic substrate: the lens's job becomes filtering and explaining real hits, not generating candidates from scratch. Ruleset selection by language is semgrep's own, which is what makes this work across every stack in the diff. Keep the substrate distinguishable from the lens's own hypotheses; `semgrep` absent or failing is recorded as `skipped`, never guessed, and never blocks the lens.
3. Run commands documented in `testing.md`, or `package.json` only when no convention exists: tests, typecheck, lint, deterministic invariants, and test-count comparison in parallel. A failing test/typecheck/lint or test-count drop where a base exists is a blocker; an unknown command is recorded as skipped, never guessed. Gates apply when a runnable repository exists; pasted code explicitly skips them.
4. Deduplicate findings and commission an adversarial verifier per file. No finding ships without its verified `file:Lline` and concrete impact; downgrade incomplete evidence to a warning with `confirmar:` and put intent-only uncertainty under questions for the author. Read [verification discipline](references/verification-discipline.md) for vote and confidence rules.
5. Run a proportional mutation sensor only for risk files with a documented scoped test command; otherwise record `sensor off`. It uses an isolated worktree, never the live tree; follow [the mutation-sensor reference](../implement/references/mutation-sensor.md). A surviving mutant is a blocker requiring a fix task and grounded lesson.

## Verdict and handoff

- Count severities with `review.js tally`; a confirmed verifier blocker or any failed required gate rejects. Warnings and nits approve with comments.
- On diff/range targets, report pre-existing untouched problems separately and non-blocking; on whole-target reviews, they are in scope.
- Re-run only for a new confirmed blocker, at most two rounds, suppressing new nits; re-run only lenses that found it, over the remaining slice, with the already-confirmed summary.
- Write the report using [the report template](templates/review-report.template.md), including gates, considered-and-cleared hypotheses, questions, and next-step routing. The `Gates:` line also carries the lens decisions from `review.js lenses` — every commissioned lens and every skipped one with its reason.
- `--mode=inline` writes no file: return the same report body in the response instead. Use it when a caller (a skill, a reviewer waiting on a draft) consumes the verdict directly; the default still writes `docs/reviews/<slug>/review.md`.

Report the terse verdict and file path (inline mode: the report body itself). Route runtime defects to `$sdd:debug`, specification gaps to `$sdd:spec` or `$sdd:plan`, and implementation work to the user; never auto-invoke them.

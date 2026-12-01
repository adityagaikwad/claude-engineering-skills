---
name: deep-execute
description: Implements a plan produced by deep-engineering:deep-planning, section by section, using TDD, per-section code review, and git commits. Use when the user asks to execute, implement, or build a plan produced by deep-planning, or wants section-by-section implementation with tests-first and review-per-section rather than one big diff.
---

# Deep Execute

## Input

A plan doc from `deep-engineering:deep-planning` (`planning/<slug>-plan.md`) containing one or more `## Section N: <title>` blocks (Files / Approach / Tests / Verification). If no plan doc is given, ask for one - this skill implements scope, it doesn't invent it. Don't accept a `deep-plan`-style `sections/` directory of separate files; that's not this plugin's format.

## Preflight

- Confirm a git repo (`git rev-parse --is-inside-work-tree`). If not, ask whether to proceed without commits (implement + test only) or stop.
- If on a protected branch (`main`, `master`, `release/*`), warn and ask: continue here, or stop so the user can create a feature branch.
- If the working tree is dirty, warn and ask: continue anyway, or stop so the user can commit/stash first - per this session's standing Git Safety Protocol, never stash or discard anything without asking first.
- Detect commit message style from `git log --oneline -20` (conventional vs. plain prose) and match it for section commits.
- Detect the test command from existing project convention (`package.json` scripts, `pytest`, etc.); ask if ambiguous.

## Loop (per section, in plan-doc order)

For each section not yet implemented (a section is "done" once its commit exists - check via the trailer described in step 6 before starting):

1. **Read** the section's Files / Approach / Tests / Verification from the plan doc.
2. **TDD:**
   - Create skeleton stubs for anything about to be imported, so the red phase fails on assertions, not `ImportError`.
   - Write tests from the section's Tests description first.
   - Run them - expect failures. An import error means a skeleton is missing, not that the feature works.
   - Write the implementation.
   - Run tests again - expect pass. Also run the section's Verification command.
   - On failure: diagnose and retry, up to 3 attempts. After 3, stop and ask the user: review together, skip this section (recorded, not silently dropped), or stop the run.
3. **Review the diff:** Inspect the changes for this section. Check for correctness issues, regressions, missing tests, and violations of repository conventions.
4. **Address findings and verify:**
   - **Ask the user** only on real tradeoffs or risk - security, data loss, correctness calls.
   - **Auto-fix** obvious, low-risk issues without asking.
   - **Let nitpicks go.**
5. **Update the plan doc:** amend the section's block with what was actually built - actual file paths if they diverged, any deviation from the planned approach and why, the final test list. Keeps the plan doc a record of what shipped, not just what was proposed.
6. **Commit when authorized.** Stage only the explicitly reviewed changes for this section and the plan update. Inspect the staged diff for unrelated changes before committing. With authorization to commit, create one commit per section and link it back to its spec with this trailer. Otherwise report the verified changes and stop before staging or committing.
   ```
   Implement section N: <title>

   - concise summary of what changed

   Plan: planning/<slug>-plan.md#section-N
   ```
7. Move to the next section.

Every couple of sections, if context feels heavy, suggest `/clear` and re-invoking on the same plan doc rather than pushing through degraded - completed sections are recognized by their commit trailers, so resuming just continues at the next one. This is a suggestion, not a hard gate.

## Finalization

After the last section: print a summary (sections implemented, commits made, any sections skipped and why, files touched) and suggest next steps (run the full test suite, open a PR). Don't generate a separate usage-guide file unless asked - the plan doc plus the code plus its tests already document the feature.

## Operating Rules

- Never mark a section complete without its tests and its Verification command both passing.
- Never skip a section silently - a skip is called out in the final summary, not buried in a commit nobody reads.
- Follow this session's standing Git Safety Protocol throughout: no `--force`, no `--no-verify`, no destructive resets, always create new commits rather than amending, keep execution local. Use the repository's approved workflow for publishing changes.
- If pre-commit hooks modify files, re-stage and retry once; if they report a real lint/type error, surface it to the user rather than working around it.

---
name: deep-planning
description: Run an iterative research-interview-plan-critique-checkpoint loop for complex features, multi-file changes, cross-cutting refactors, or work requiring several coordinated diffs. Use when the user asks for deep engineering, deep planning, convergence planning, implementation planning before code, plan critique, or a feature plan with explicit open-question resolution and tests. Produces a plan document meant to be handed to deep-execute, not code.
---

# Deep Planning

## Loop

Use this sequence until the plan converges.

```text
INITIALIZE -> RESEARCH -> INTERVIEW -> PLAN -> CRITIQUE -> CHECKPOINT
                  ^___________ repeat until converged ____________|
```

Converging stops here. Implementation is `deep-engineering:deep-execute`'s job, not this skill's - see Output below.

## Roles

1. **Spec Digester** (INITIALIZE): parse the request - inline prompt or a spec file if one was given - into requirements, constraints, risks, and initial open questions. Also pull out candidate research topics: unfamiliar tech, integration points, anything the spec assumes but doesn't explain.
2. **Researcher** (RESEARCH): Inspect relevant files and patterns in the current project when needed. Use the project's existing documentation and code as evidence.
3. **Interviewer** (INTERVIEW): structured clarifying-question phase, informed by the spec and any research findings. Read `references/interview-protocol.md` before running this step - technique, stop criteria, and good/bad question examples live there, not here.
4. **Strategy Architect + Diff Specifier** (PLAN): write the plan and split it into individually reviewable sections, each with purpose, implementation outline, files touched, test plan, and verification command. Read `references/plan-writing.md` before writing anything - it has the prose-only constraint and the exact section format `deep-execute` will consume.
5. **Plan Critic** (CRITIQUE): Review the plan in the current session. Express gaps as actionable questions.
6. **Checkpoint** (CHECKPOINT): decide whether convergence has been reached.

## Convergence Criteria

- Zero unresolved blocking questions.
- Each plan section has a clear purpose, implementation outline, test plan, and verification command.
- The critic found zero blockers.
- The plan is grounded in actual codebase evidence, not guesses.

## Output

One markdown file per planning session - not a directory of artifacts. Default path: `planning/<slug>-plan.md` next to the spec file if one was given, otherwise ask once where to save it.

Sections, in order: Spec Digest, Research Findings (if run), Interview Transcript, Plan (the sectioned diffs from `plan-writing.md`), Critique Notes, Convergence Status.

## Operating Rules

- Express issues as questions, not verdicts (see Plan Critic above).
- Use context summaries when many files are involved so downstream steps read one focused artifact instead of re-deriving it.
- Never fabricate a research or interview finding to fill a gap - an open question left open is better than a guessed answer written down as fact.
- Stop at CHECKPOINT once converged, or when the user explicitly asks to proceed early. Do not continue into implementation.

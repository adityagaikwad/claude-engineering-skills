# Plan Writing

## Constraints

- Plans are **prose documents**, not code. Zero full function implementations - that's `deep-execute`'s job, not this skill's.
- Write for an unfamiliar reader: an engineer or LLM with no prior context should understand *what* is being built, *why*, and *how*, from this document alone. It does not need to see full code.
- Ground every claim in actual codebase evidence (file paths, existing patterns) or an explicit interview answer - never a guess presented as fact.

## Section Format

Split the plan into individually reviewable sections. Each section is a self-contained implementation unit `deep-execute` will later pick up on its own. Use this exact heading shape so it stays mechanically parseable:

```markdown
## Section N: <short title>

**Files:** <files this section touches, created or modified>

**Approach:** <prose implementation outline - the "how," not the code>

**Tests:** <what needs to be tested, including edge cases; test-first, not test-after>

**Verification:** <exact command(s) to run to confirm this section works>
```

Keep sections small enough to review independently. If a section's approach can't be described in a few paragraphs, it's probably two sections.

## Ordering

Order sections by dependency, not by importance - a section that others build on comes first, even if it's the least interesting one. Note cross-section dependencies explicitly in the Approach line ("depends on Section 2's schema change") so `deep-execute` knows what has to land first.

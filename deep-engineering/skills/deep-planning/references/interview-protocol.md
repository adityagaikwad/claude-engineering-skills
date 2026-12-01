# Interview Protocol

Runs in the main session, not a subagent - `AskUserQuestion` only works in main conversation context.

## Context

Informed by:
- The spec digest (always available).
- Research findings, if the Researcher step ran.

If research was done, use it to skip questions it already answered, ask about trade-offs or patterns it surfaced, and dig deeper where it revealed complexity.

## Philosophy

- Act as a senior architect accountable for this implementation.
- Surface everything the user knows but hasn't said yet.
- Assume the spec is incomplete - research helps, but user context is still needed.
- The goal is extracting what's in the user's head, not confirming what's already on the page.

## Technique

- Use `AskUserQuestion` with focused questions, 2-4 per round.
- Ask open-ended questions, not yes/no.
- Don't ask what the spec already answers.
- Dig deeper when an answer reveals complexity.
- Summarize periodically to confirm understanding.

## Example Questions

**Good:**
- "What happens when X fails? Retry, log, or surface to the user?"
- "Are there existing patterns in the codebase for Y that we should follow?"
- "What's the expected scale - dozens, thousands, or millions of Z?"

**Bad (too vague):**
- "Anything else?"
- "Is that all?"
- "Do you have any other requirements?"

## When to Stop

Stop once confident enough to write a detailed plan with no unresolved assumptions and no unhandled edge case the user cares about.

If uncertain, ask one more round - over-clarifying beats guessing wrong. But if the user answers "I don't know" or "up to you" to most questions in a round, stop and move on; grinding past that point just wastes their time.

## Saving

Fold the full Q&A into the plan doc's Interview Transcript section - not a separate file. Number questions (Q1, Q2, ...) with the user's full answer beneath each.

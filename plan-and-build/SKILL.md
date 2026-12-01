---
name: plan-and-build
description: Run a fast, narrated clarify-tradeoffs-tests-implement-critique loop for a single bounded coding or design problem - live pairing sessions, timeboxed features, take-home tasks, or anything where the process needs to stay visible, not just the output. Use when the user asks to build something in one sitting, wants to think out loud while coding, or is working under a time limit. Not for multi-file, cross-cutting changes - use deep-engineering:deep-planning for that.
---

# Plan and Build

## Sequence

1. Clarify: ask a short, bounded set of clarifying questions on scope, constraints, and scale before writing any code. Skip anything already unambiguous from the prompt.
2. Tradeoffs: present 2-3 viable approaches with a one-line tradeoff each, and pick one with stated reasoning. All else equal, favor the approach that reuses what's already in the codebase or reaches for stdlib/native platform features over one that adds new code or a new dependency.
3. Test-first scaffold: write tests, including edge cases, before implementation. Tests are the executable spec here - they exist to surface mistakes early, not to pad coverage.
4. Implement: build in small, reviewable increments aimed at passing the tests already written. Run the tests after each increment and confirm they pass before moving to the next - don't defer this to the end. No unrequested abstractions: no interface for a single implementation, no config knob for a value that never changes, no scaffolding "for later." For bug fixes, grep every caller of the function before patching - fix at the shared root, not just the one path the report named.
5. Self-critique: a single structured checklist pass at the end - bugs, edge cases, concurrency, performance - plus one line per deliberate simplification made along the way: what was cut and what would unlock the fuller version. Stay in the current session for this; don't spawn a subagent, since the point is speed and visible reasoning, not exhaustive coverage.

## Operating rule: narrate throughout

Narration is not a separate step - it applies to every step above. Say why this clarifying question matters, why this tradeoff won over the others, why this test exists, before or as you do it. Silence while working is the main failure mode this skill exists to prevent.

## Operating rule: default to lean

Take the simplest approach that actually holds up: reuse before rewrite, standard library before custom code, one line before fifty. If a need is speculative, skip it and say so in one line rather than building for it. This isn't about writing less code for its own sake - it's about not spending interview time defending complexity nobody asked for.

## When to skip steps

- Skip clarify if the prompt is already fully specified.
- Skip tradeoffs if there's only one reasonable approach.
- Never skip test-first or self-critique - these are the steps that catch mistakes before they're reported as done.

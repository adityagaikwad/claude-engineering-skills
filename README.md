# Claude Code engineering skills

| Command | What it does |
| --- | --- |
| `/deep-engineering:deep-planning` | Researches the project, asks requirements questions, and captures decisions and reviewable diffs in `planning/<slug>-plan.md`. |
| `/deep-engineering:deep-execute` | Implements and verifies the plan one section at a time, reviews each diff, and updates the plan. Creates local commits when authorized. |
| `/code-reviewer` | Reviews the requested diff, or unstaged changes by default, and reports actionable findings with file and line references. |
| `/plan-and-build` | Clarifies scope, compares approaches, writes tests, and implements a small change in one session. |

## Install

Clone this repository. From the clone, install the two standalone skills.

```sh
mkdir -p "$HOME/.claude/skills"
cp -R code-reviewer plan-and-build "$HOME/.claude/skills/"
```

From your project directory, start Claude Code with the absolute path to the cloned plugin folder.

```sh
claude --plugin-dir "/path/to/claude-engineering-skills/deep-engineering"
```

## Examples

```text
/deep-engineering:deep-planning Plan an incremental migration for this module.
/deep-engineering:deep-execute planning/module-migration-plan.md
/code-reviewer Review my staged changes.
/plan-and-build Fix empty-input handling and verify it with a regression test.
```

The archive-ready files in this repository are Markdown instructions and the plugin's JSON manifest. The planning skill reads project files and can write a plan. The implementation skills can edit project files and run tests, subject to the session's permissions. Use your organization's approved setup when working in a company repository.

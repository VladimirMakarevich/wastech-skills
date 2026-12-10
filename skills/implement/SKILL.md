---
name: implement
description: Implement a task in the project end to end.
---

# implement

**Before writing any code, check the area the task touches for refactoring:** run the [assess-refactor](../assess-refactor/SKILL.md) skill and act on its verdict. If it calls for a refactor first, do that bounded, behavior-preserving refactor, then build the task on top of it — both land together as one finished task.

Implement the task.

## Project rules

Strictly follow the project's rules. Find them before writing code. Every path below is from the repository root, not from this skill's folder. Read whichever of these exist:

1. `CLAUDE.md` / `AGENTS.md`, and the rule files they point to.
2. The rules index `.rules/README.md`, and each rule file it lists as applying to this task: always, or when the task touches what the index names.
3. `CONTRIBUTING.md`, `.cursor/rules/`, `.github/copilot-instructions.md`, a `docs/` folder of guidelines.

Whatever the files are called, look for rules on architecture, coding style, refactoring, git workflow, security, and testing. When the task writes or changes text a user reads, the content rules apply as well: values and philosophy, tone of voice, marketing.

If none of these exist, follow the conventions the code around the change already follows, and say in your report that the project has no written rules. If the `init-rules` skill is installed, offer it once, at the end, to write down the conventions you followed.

**Once you’ve finished the implementation, invoke the `/code-review` skill using subagents.**

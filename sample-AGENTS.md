# Coding Rules & Execution Guardrails (OpenCode)

This is a **project-customizable example**, not a mandatory dependency for the SDLC skills. Keep the documentation mappings and development commands appropriate to the project. The skills themselves remain framework-independent.

## Project documentation mapping

The paths below are conventional examples. Change them to the project's actual locations. If a mapping is absent, SDLC skills look for the conventional filename and then an equivalent document; they ask if multiple candidates conflict.

| Purpose | Example project path |
| --- | --- |
| Functional requirements | `./Requirements.md` |
| Testing strategy and commands | `./Testing Strategy.md` |
| Development plan | `./Plan.md` |
| Implementation gap assessment | `./Update.md` |
| Bug tracker | `./Bugs.md` |

- `Requirements.md` is authoritative for expected functionality.
- `Testing Strategy.md` defines test directories, targeted/primary/full commands, isolation, mocks, canonical workflows, timeouts, and any manual/dynamic verification procedure.
- `Plan.md` tracks outstanding implementation and testing work.
- `Update.md` contains implementation gaps, not test coverage tasks.
- `Bugs.md` tracks reported and resolved defects.
- Do not invent missing requirements, testing commands, or version numbers. Ask when necessary.

## Branching and publication conventions

- Default permitted working branch prefixes: `feature/` and `bugfix/`.
- Protected branches: `main`, `develop`, and the repository's resolved default branch. Add other project-protected branches here when applicable.
- For a new working branch, prefer `feature/<version>-<description>` or `bugfix/<version>-<description>` when the project documents a version; otherwise use a descriptive suffix without inventing one.
- The `sdlc-commit` skill may automatically push only to a validated, same-named remote `feature/*` or `bugfix/*` branch when OpenCode permissions permit it.
- Never push to a protected destination, use force-push options (including `--force-with-lease`), or change command syntax to evade permission restrictions. Review staged changes before committing.

## Critical execution policy: Terminal & tool loops

### Strict command deduplication

- Never execute the **exact same shell command twice in a row** without analyzing the previous result and a concrete reason for rerunning it.
- If a command returns stdout or stderr, analyze that output before choosing the next action.
- Re-run a failed command only after changing relevant flags, arguments, underlying files, environment, or conditions based on the observed result. A documented verification rerun after a correction is legitimate; blind repetition is not.

### Acknowledge output and state transitions

After every shell command, assess:

- **Succeeded:** Proceed to the next logical step.
- **Failed:** Diagnose and make a targeted correction or select an appropriate alternative.
- **Hung/timed out:** Determine whether the process is still running; terminate or manage it safely before retrying. Do not assume that a timeout means the command finished.

### Tool invocation rules

- Never attempt to run `todowrite`, `subagent`, or `skill` as shell commands. They are OpenCode tools, not ordinary CLI executables.
- Use the native `todowrite` tool for progress tracking when enabled; delegation uses `subagent`.
- `opencode` may be a real CLI executable for documented CLI operations, but do not confuse CLI invocations with internal tool calls or use it to bypass permissions.
- Do not assume an interactive session runner such as `tmux` is required unless the project's testing strategy specifies it.

### Subagents and finite commands (OpenCode 2.7.0)

- Keep dependent work sequential. Do not advance until a subagent has returned its verified final deliverable and all required finite commands have completed.
- Do not rely on older fixed `<background-result>` message timing, a 120-second automatic background transition, or a mandatory one-subagent-per-turn mechanism. Follow the actual installed OpenCode runtime behavior.
- Nested delegation is optional and bounded by the configured depth (target `2`); the delegating agent remains responsible for results.
- Require explicit `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED` with evidence and next steps.
- Code Mode shell calls default to ten minutes in OpenCode 2.7.0; use the testing strategy's documented timeout for longer finite suites. Do not use persistent execution for finite tests. Persistent development services must be managed and cleaned up as documented.
- Limit unsuccessful targeted repair attempts to **three per work item** across subagents. Stop and request authorization for more attempts.

## File edit policy: Match anchors & edits

### Keep `oldString` short and unique

- Prefer a **one- or two-line** unique anchor rather than a long code block or paragraph.
- If a single line is duplicated, expand to **two or three lines only as needed** to identify a unique structural location.
- Never apply an ambiguous replacement.

### Always re-read first

- Read the relevant target area immediately before editing.
- Copy exact characters from the latest read output, including whitespace.
- Preserve unrelated code, documentation, and user modifications.

### On a match failure

1. Stop rather than retrying the same edit blindly.
2. Re-read the target file and inspect whitespace and surrounding context.
3. Select a unique one-line anchor, expanding to two or three lines only if necessary.
4. Retry the targeted edit and verify the resulting diff.

### Mirror indentation

Match existing tabs and spaces in replacement text. Change indentation only when the authorized task requires it.

## Testing and safety boundaries

- Follow `Testing Strategy.md` for test commands, directories, mocking, workflow consolidation, sandboxing, and test inventory updates.
- Do not weaken assertions to make tests pass or change source code from the test-maintenance skill.
- `sdlc-bug-create` may modify the bug tracker **only after explicit approval** of the proposed entry.
- `sdlc-implement` may mark the matching `Plan.md` checkbox complete only after per-item verification succeeds.
- Require approval for consequential actions outside the authorized workflow. Never circumvent OpenCode permission denials.

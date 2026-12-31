# sdlc-skills

A collection of reusable AI coding skills for orchestrating software development lifecycle (SDLC) workflows: project planning, implementation, bug tracking, testing, and Git commits.

## Overview

Each skill provides a focused, multi-phase workflow. The primary agent acts as an **orchestrator**: it coordinates tasks, delegates repository analysis and execution to subagents, tracks progress, and verifies completion before advancing. Skills are optimized for **OpenCode V2 (including 2.7.0)** while retaining a broadly portable instruction-based structure for other agentic coding tools.

Skills describe **how to work**, not which framework a project must use. Project-specific requirements, testing frameworks, commands, test locations, and safety procedures belong in the project's documentation, particularly `Requirements.md`, `Testing Strategy.md`, and applicable `AGENTS.md` instructions.

## Skills

| Skill | Responsibility |
| --- | --- |
| `sdlc-plan` | Reconcile requirements, code, and existing plan tasks; generate an actionable plan while pruning verified completed or obsolete work. |
| `sdlc-update` | Assess implementation gaps and drift against requirements and the plan; regenerate an implementation-only update artifact. |
| `sdlc-implement` | Implement outstanding work sequentially, verify each item, mark corresponding plan checkboxes, and run integrated checks. |
| `sdlc-update-tests` | Review coverage, consolidate tests, enforce project mocking rules, verify primary/full suites, and update test inventories. |
| `sdlc-bug-create` | Intake and investigate a defect, check duplicates, draft a report, obtain explicit approval, and record it. |
| `sdlc-bug-fix` | Select one tracked bug, repair source, verify behavior and regression checks, then mark the bug resolved. |
| `sdlc-commit` | Run project-defined pre-commit tests, validate/create a safe branch, stage relevant changes, commit, and publish a permitted branch. |

## OpenCode V2 requirements and conventions

### Installation and discovery

Copy each desired **skill directory** with its `SKILL.md` file intact:

- Global: `~/.config/opencode/skills/<skill-id>/SKILL.md`
- Project-local: `.opencode/skills/<skill-id>/SKILL.md`

A skill's ID is its directory name. Load by mentioning it (for example, `@sdlc-plan`) or by asking the agent to load `sdlc-plan` using the `skill` tool. Slash commands such as `/sdlc-plan` are not automatically created by skill installation; define a corresponding command file if that invocation style is desired.

### Orchestration and delegation

- The primary agent **does not directly perform technical inspection, edits, or shell execution** while running these skills. It delegates via `subagent`.
- `explore` is intended for read-only investigation; `general` performs authorized implementation, verification, and file updates.
- Optional **nested delegation** is supported where beneficial, subject to configured `experimental.subagent_depth` (recommended target: `2`). It is not required for ordinary tasks. Keep dependent work sequential and do not delegate redundantly.
- `todowrite` is a progress tracker, **not** a task dispatcher. The skills can track phases in conversation if it is unavailable. Enable it with `experimental.todo: true` when supported by the installed OpenCode version.
- A delegated task is not complete merely because it was dispatched or a child became idle. Wait for required finite commands and nested work, then verify the final deliverable. OpenCode 2.7.0 improved background-job synchronization; avoid older assumptions about fixed session-ID messages and mandatory turn endings.

### Completion and recovery

Delegated work returns one of:

- `STATUS: COMPLETE`: all required work and verification succeeded.
- `STATUS: BLOCKED`: required information, access, approval, or an external dependency prevents progress.
- `STATUS: FAILED`: work was attempted but could not meet its completion criteria.

Reports should identify files changed, commands and verification results, remaining issues, and the next action. A task may make **at most three unsuccessful targeted repair attempts** before stopping for explicit authorization; do not reset the count by spawning a new subagent.

### Documentation discovery

Each skill reads applicable `AGENTS.md` instructions first for document mappings and project conventions. When paths are not defined there, it looks for conventional filenames, then equivalent documentation:

| Purpose | Conventional fallback |
| --- | --- |
| Functional requirements | `Requirements.md` |
| Testing commands, directories, coverage, and safety | `Testing Strategy.md` |
| Development plan and completion checkboxes | `Plan.md` |
| Implementation gap assessment | `Update.md` |
| Bug tracker | `Bugs.md` |

If a required document cannot be identified confidently or conflicts with another authority, the skill asks for clarification instead of inventing details. `AGENTS.md` is **optional**. See [`sample-AGENTS.md`](sample-AGENTS.md) for example mappings and guardrails.

### Project independence

The skills do not prescribe PHP, Python, JavaScript, WordPress, PHPUnit, Playwright, or any other framework or runner. They discover relevant commands and test layers from the project's testing strategy. Manual/dynamic testing is performed when applicable under that strategy, not as a universal terminal-interaction requirement.

`sdlc-update` excludes testing gaps from its implementation-only artifact. `sdlc-update-tests` owns test-file updates and the testing-strategy inventory. `sdlc-implement` may update only the matching verified `Plan.md` checkbox among Markdown files. `sdlc-bug-create` requires explicit approval before recording a bug.

### Git safety

The `sdlc-commit` workflow:

1. Requires the project's designated pre-commit verification to pass.
2. Discovers the default branch and validates the active branch.
3. Creates a feature/bugfix branch when necessary and permitted.
4. Reviews staged and untracked changes; commits only relevant files.
5. Automatically publishes only validated `feature/*` and `bugfix/*` destinations when OpenCode permissions allow.
6. Never pushes to `main`, `develop`, the resolved default branch, or other project-protected branches; never force pushes or uses alternate syntax to evade restrictions.

OpenCode permission rules and Git hosting branch protection are additional safeguards. The skill itself must validate the destination. A successful local commit and failed remote push are reported separately.

## Usage

### Recommended feature workflow

1. `sdlc-plan`
2. `sdlc-update`
3. `sdlc-implement`
4. `sdlc-update-tests`
5. `sdlc-commit`

Use `sdlc-bug-create` to record new defects and `sdlc-bug-fix` to resolve selected tracked issues. A source-code defect discovered while updating tests is handed to the bug-report workflow; it is not fixed by weakening tests.

### With other platforms

Each `SKILL.md` is independently usable. Point a compatible agent at the file, preserve its phase order and approval gates, and map OpenCode-specific tools (`subagent`, `question`, `todowrite`, `skill`, `shell`) to the platform's equivalents. Where a platform lacks nested delegation or todo tracking, use sequential direct delegation and conversational progress tracking instead. Do not silently skip verification or safety gates.

## Contributing

1. Fork the repository and create a branch.
2. Add or modify a focused skill's `SKILL.md`.
3. Include valid YAML frontmatter with `name` and `description`.
4. Keep the skill technology-neutral; place project-specific rules in project documentation.
5. Validate structure and preservation of existing behavior, then open a pull request describing the changes.

## License

GPL-3.0. See [LICENSE](LICENSE) for the full text.

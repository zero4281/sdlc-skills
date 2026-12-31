---
name: sdlc-bug-fix
description: fix one selected tracked bug through scoped source changes, project-defined verification, regression testing, and verified bug-tracker resolution. Use when asked to resolve a reported defect.
---

# Skill Instructions

**Purpose:** Resolve one selected bug without modifying tests or unrelated files. Preserve four phases: (1) user selection, (2) source repair and static checks, (3) dynamic and automated verification, (4) bug-tracker finalization.

## Shared orchestration and safety contract

- **Orchestrator only:** The primary agent coordinates, asks for selection, tracks phases, delegates work, and verifies results. It does not directly inspect project files, edit files, or execute shell commands. Use `subagent` with `explore` for read-only investigation and `general` for authorized execution and edits. `todowrite` tracks progress only; if unavailable, maintain a conversational checklist. Keep at most one dependent top-level phase in progress.
- **Subagent context:** Supply each delegated prompt with the selected bug title/ID, resolved paths, prior findings, modification scope, required verification, safety gates, and expected deliverable. Subagents start with fresh context. Require `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED`, plus work performed, files changed, commands and exit codes, observed evidence, remaining issues, and next action. Do not advance on a dispatch acknowledgement, idle event, or unfinished finite command. Follow the actual OpenCode 2.7.0 completion mechanism rather than hardcoding session-ID messages or turn endings.
- **Sequential execution:** Work on exactly one selected bug at a time. Do not start the next dependent phase until the current one returns a verified final report. `general` may optionally delegate a bounded read-only investigation to `explore` when beneficial and permitted by the configured depth (target 2). Do not parallelize dependent source changes; the parent remains responsible for verification.
- **Documentation discovery:** Read applicable `AGENTS.md` instructions first for document mappings, testing conventions, and safety rules. Otherwise resolve `Bugs.md`, `Requirements.md`, `Plan.md`, and `Testing Strategy.md` by conventional names, then inspect equivalent documents. Confirm purposes and authority. Requirements govern expected behavior; the bug tracker defines the selected defect; the testing strategy governs test methods, directories, commands, isolation, and timeouts. If a required document or instruction is ambiguous or missing, return `BLOCKED` and ask rather than inventing it.
- **Modification scope:** During repair and verification, modify only targeted application source files necessary for the selected bug. Never modify tests, test configuration, unrelated configuration, or other Markdown documents. During finalization, modify only the resolved bug tracker to mark the verified selected bug complete. Preserve unrelated user changes. If regression tests need updating, report a handoff to `sdlc-update-tests` rather than editing them here.
- **Repair budget:** Permit no more than **three unsuccessful targeted repair attempts per selected bug/work item**, counting attempts across Phases 2-3 and across subagents. Each attempt identifies a failure, applies a plausible source-only correction, and reruns relevant checks. Do not reset the count after delegation or a phase transition. Stop earlier when blocked or progress stalls. After three unsuccessful attempts, return `FAILED` with diagnostics and request explicit authorization before further repairs. Initial verification without a corrective attempt does not consume the budget.
- **Execution safety:** Respect the testing strategy's special-case/destructive-operation gates, isolation, pre-test source synchronization, scratch artifact locations, and process cleanup. When sandboxing is required, copy fresh repository source into the sandbox before testing; fix source in the active repository rather than inside the sandbox, then resynchronize. Never copy generated binaries or runtime configurations back into the working repository. Use documented commands and suitable finite timeouts (OpenCode 2.7.0 defaults finite Code Mode shell calls to ten minutes); wait for full output and exit status. Only leave services persistent when explicitly required and managed by the testing strategy. Never weaken tests or bypass permissions to claim success.

## Phase 1: Select target bug

1. Mark parsing `in_progress` and delegate read-only analysis of the resolved bug tracker to `explore`.
2. Extract all pending, unresolved bug items, including title/identifier, severity or priority, affected files/modules, and dependencies where recorded. Do not invent missing fields.
3. Return the candidate list with `STATUS: COMPLETE` when accurately extracted, or `BLOCKED` if the tracker cannot be identified.
4. After verifying the result, present the available bugs through the `question` tool or equivalent user-selection mechanism. **Wait for the user to explicitly select one bug.** Do not start implementation based on a guessed selection.

**Phase gate:** No source changes until a specific bug is selected.

## Phase 2: Targeted repair and self-verification

1. Announce the selected bug title, mark Phase 2 `in_progress`, and delegate to `general` with the complete bug entry, expected behavior, and project safety constraints.
2. Re-read the selected bug's description, reproduction steps, and dependencies from the resolved tracker. Read the relevant requirements, plan, testing strategy, and source code.
3. Implement only the precise source changes necessary to fix the selected bug. Do not edit test files or bug-tracking documents during this phase.
4. Run language-appropriate syntax, lint, or basic static checks on modified files, using project-defined commands where available. Review `git diff` to confirm intended changes and identify unintended edits. Wait for complete finite command results.
5. If syntax errors, incomplete changes, or unexpected side effects are found, diagnose and apply targeted source-only corrections within the shared three-attempt budget; repeat the relevant checks. Return `BLOCKED` for missing authority or environment and `FAILED` for exhausted attempts.
6. Return `STATUS: COMPLETE` only when implementation and required self-checks pass, including the exact files modified, diff summary, verification output, and remaining repair budget.

**Phase gate:** Do not begin Phase 3 until Phase 2's source repair and self-verification are confirmed complete.

## Phase 3: Context re-ingestion, dynamic verification, and regression testing

1. Mark Phase 3 `in_progress` and delegate to `general`, passing the selected bug ID/title, Phase 2 change summary, resolved paths, and remaining repair budget.
2. Re-read the selected bug directly from the tracker, review the Phase 2 summary, and inspect `git diff` to identify all modified code paths. Do not rely only on an earlier subagent summary.
3. **Project-defined dynamic/manual verification:** Follow the testing strategy's applicable manual or dynamic procedure, including runner, environment, flags, inputs, and captures. If manual interaction is not applicable, perform its documented alternative and state why. Do not assume every project is an interactive terminal application.
4. **Isolation and state capture:** Enforce special-case gates before execution. Where required, prepare a sandbox and copy fresh edited source into it. Capture evidence only in authorized temporary locations, avoid modifying tests or Git history, and clean up application instances or interactive sessions after verification.
5. **Early short-circuit:** If required dynamic verification fails, crashes, or demonstrates incorrect behavior, stop before the dependent automated suite, record exact observations, and enter the bounded repair loop.
6. **Primary automated verification:** After applicable prerequisite checks pass, run the exact **primary test suite** designated by the testing strategy, not an unrelated release-only or exhaustive suite. Use a project-appropriate finite timeout, wait for complete output and exit code, and record any regression failures.
7. **Bounded error handling:** For a demonstrated source defect, repair only targeted source files in the active repository, resynchronize any sandbox, and rerun relevant dynamic and automated checks. Count each unsuccessful corrective attempt against the same three-attempt budget from Phase 2. Do not change test files, test configuration, or scripts to hide a defect. If the problem is outside authorized source scope or cannot be resolved within the budget, return `BLOCKED` or `FAILED` with diagnostics.
8. Return `STATUS: COMPLETE` only after all applicable project-required verification passes, with commands, exit codes, observed behavior, modified files, and cleanup status. Do not claim completion for a still-running test, a logged blocker, or a partial verification.

**Phase gate:** Do not finalize the bug tracker unless Phase 3 has a verified `STATUS: COMPLETE` confirming all required checks passed.

## Phase 4: Finalize bug tracking

1. Mark finalization `in_progress` and delegate to `general`, supplying the exact selected bug identifier and verified resolution summary.
2. Re-read the resolved bug tracker and confirm the selected entry still exists and matches the completed work. If it changed or cannot be identified uniquely, return `BLOCKED` instead of modifying another entry.
3. Update **only** that bug entry to its tracker-defined resolved/completed status and append a concise summary of the source changes and verification performed. Update the tracker's status summary when required by its conventions. Preserve unrelated entries and formatting.
4. Re-read the saved tracker and verify the selected bug was marked resolved exactly once, with an accurate summary. Return the bug ID/title, tracker path, verified changes, and `STATUS: COMPLETE` only after successful write.
5. Mark Phase 4 complete and report the resolution to the user only after the tracker update is verified. If the write fails, report the actual partial state without claiming the bug is resolved.

## Example

A user selects a tracked bug about an incorrect response value. The execution agent changes only the affected source files, runs the project's documented static checks, reproduces the corrected behavior using its testing strategy, and runs the primary regression suite. If the third targeted correction still fails, stop and leave the bug unresolved. Only after all required checks pass should the tracker entry be marked resolved.

---
name: sdlc-update-tests
description: review and update a project's existing tests after code changes, consolidate redundant coverage, verify required suites, and synchronize its testing strategy inventory. Use when asked to update or maintain tests following implementation.
---

# Skill Instructions

**Purpose:** Maintain accurate, efficient, project-defined test coverage after code changes. Preserve four phases: (1) three sequential analyses, (2) per-file/workflow test changes, (3) primary and comprehensive verification, and (4) testing-strategy inventory updates.

## Shared orchestration and safety contract

- **Orchestrator boundary:** The primary agent coordinates only. Delegate file inspection, analysis, edits, and test execution using `subagent` (`explore` for read-only investigation; `general` for authorized test execution or edits). `todowrite` tracks progress but does not dispatch tasks. If unavailable, maintain a conversational checklist. Keep at most one dependent top-level item `in_progress`.
- **Subagent context:** Supply each child with the selected work item, resolved document paths, findings from earlier steps, allowed paths, testing commands, safety rules, and deliverable. Require `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED`, plus evidence, tests/files changed, commands and exit codes, remaining issues, and next action. Wait for finite commands and nested work to finish; never treat dispatch or an idle notification as completion. Follow the actual OpenCode 2.7.0 lifecycle rather than fixed session-ID or turn-boundary assumptions.
- **Sequential work:** Phase 1's three analyses must occur in order, each incorporating earlier findings. In Phase 2 handle one target test-file/workflow group at a time; in Phase 3 repair one failing test file at a time. Do not overlap dependent edits. Optional bounded read-only delegation to `explore` is permitted when useful and within configured depth (target 2); the parent retains responsibility.
- **Documentation discovery:** First read applicable `AGENTS.md` instructions for document mappings and project rules. Otherwise resolve `Requirements.md`, `Plan.md`, and `Testing Strategy.md` by conventional names, then inspect equivalent documents. Confirm purposes and authority. Requirements define behavior; the plan's **Testing & Verification Status** section identifies current testing tasks; the testing strategy defines test directories, canonical workflows, commands, isolation, mocks, consolidation, inventories, and timeouts. If a required document/command is ambiguous or missing, return `BLOCKED`; do not invent a framework or runner.
- **Modification scope:** Never modify core application source. During Phases 1-3, only edit files within test directories authorized by the resolved testing strategy, and only in Phase 2 or authorized Phase 3 repair steps. Phase 1 is read-only. In Phase 4, modify **only the resolved testing-strategy document**. Do not modify requirements, plan, other Markdown, application configuration, or unrelated user changes.
- **Testing commands:** Use the testing strategy's designated targeted/single-file, primary, and full/comprehensive commands. Do not substitute ad hoc inline code such as `python -c` for documented test commands. Run finite verification with an appropriate timeout (OpenCode 2.7.0 defaults Code Mode shell calls to ten minutes; honor longer project-defined runtimes, including slow E2E suites). Wait for full output and exit status. Do not mark a background test as passed. Use project-defined sandbox and cleanup rules.
- **Repair budget:** At most **three unsuccessful targeted correction attempts per work item or failing test file**, across subagents and phases. Diagnose the observed failure, make a targeted change, and re-run relevant verification. Do not reset the counter when delegating or rerunning the suite. Stop early when the failure is in core source or further attempts are unproductive. After three failed attempts return `FAILED` with diagnostics and request authorization before continuing. Do not weaken assertions or delete meaningful coverage to obtain a pass.
- **Bug handoff:** When a failure is caused by core source that this skill cannot modify, return `BLOCKED` with expected/actual behavior, reproduction steps, source locations, and test output. The orchestrator may invoke `sdlc-bug-create` and must honor that skill's explicit user approval before writing a bug. Never silently file an issue, change application source, or call the bug logged until its tracker write is verified. A logged blocker is **not** a passing test.

## Phase 1: Analyze (three sequential items)

All three items are read-only. Before each, read the testing strategy for designated test folders, canonical workflows, consolidation/anti-redundancy rules, mock/interception rules, and targeted/primary/full test commands. Read requirements and specifically **Section 3: Testing & Verification Status** of the plan; do not treat unrelated implementation tasks as testing requirements. Pass earlier summaries into subsequent prompts.

### Item 1: Coverage gaps and workflow mapping

1. Delegate a comparison of requirements, plan testing tasks, strategy coverage expectations, and existing test files.
2. For each missing behavior, prefer **extending an existing canonical workflow test** in its matching file when that test already exercises the relevant screen, request, or lifecycle. Specify the existing test and exact additional assertions.
3. Propose a new workflow test only for a genuinely distinct workflow or isolated edge case that cannot be merged without harming determinism. Prefer existing test files; create a new file only when the strategy explicitly requires or permits it.
4. Where the project strategy specifies settings-to-frontend persistence testing, verify a **custom saved value** in the target UI, not merely default values on a homepage. Do not impose settings-page conventions on unrelated projects.
5. Return a gap-to-target-file/workflow mapping and any necessary canonical test-list updates, ending `STATUS: COMPLETE` when evidence is sufficient.

### Item 2: Stale, redundant, and slow tests

1. Pass Item 1's proposed extensions into this analysis to avoid conflicting recommendations.
2. Identify stale selectors, methods, return values, removed behavior, and obsolete expectations using requirements and current implementation evidence.
3. Identify redundant micro-tests, repeated setup/login/navigation/request flows, overlapping suites, and excessive runtime, especially where the project's E2E/UI strategy favors consolidation.
4. Recommend merging single-property checks into deterministic multi-step workflows **only when coverage and failure diagnosis remain adequate**. Do not remove distinct edge-case coverage merely to reduce test count.
5. Where applicable, flag default-only configuration tests, client-side overrides that conceal actual persistence, and duplicate coverage.
6. Return proposed consolidation/removal groups, target files, expected coverage retained, and runtime rationale with `STATUS: COMPLETE`.

### Item 3: Mocking and interception compliance

1. Pass the combined target-file changes from Items 1 and 2 into this analysis.
2. Read the strategy's mocking, route interception, and configuration override rules.
3. If the strategy specifies a mock-verification script and it exists, run it with the documented interpreter/command and an appropriate finite timeout. Otherwise inspect test files manually for violations; do not invent a script.
4. Report specific violations and affected files, with evidence and proposed corrections. Return `STATUS: COMPLETE` when the review finishes.

**Phase gate:** Begin Phase 2 only after all three analyses have verified final reports. Group their findings by target test file and workflow.

## Phase 2: Fix, consolidate, and verify

For each target file/workflow group, sequentially:

1. Mark the group `in_progress` and delegate to `general` with the combined coverage, consolidation, and mocking findings.
2. Modify only the authorized test files. Extend matching workflows, consolidate redundant tests, repair stale expectations, and fix strategy-defined mocking/interception violations. Preserve distinct coverage and deterministic behavior.
3. Apply the strategy's configuration-testing rule when relevant: save a custom setting and verify the actual resulting behavior instead of relying on defaults or test-only overrides.
4. Use the strategy's targeted single-file runner for the affected suite, or its primary command when no targeted command is defined. Do not use ad hoc inline execution. Wait for full output and exit code.
5. Diagnose failures and repair only within the test scope, subject to the three-attempt budget. If core source is defective, stop modifying the test and return `STATUS: BLOCKED` with a structured bug summary for the `sdlc-bug-create` handoff.
6. Return changed test files, tests extended/created/merged/removed, assertions and coverage retained, targeted command and result, and `STATUS: COMPLETE` only when applicable targeted verification passes. The orchestrator must not start the next group before verifying this result.

**Blocked groups:** A source-code blocker must be tracked accurately. If the user approves filing it through `sdlc-bug-create`, preserve the blocked test and its evidence. Do not count a filed blocker as a pass or advance to final success while required tests remain failing.

## Phase 3: Verify and retest

### Step 1: Primary suite

1. Delegate execution of the exact **primary** suite command from the testing strategy. Use the documented environment, isolation, and appropriate finite timeout.
2. Wait for the complete output and exit code. Return suite/test counts when the runner provides them, names and locations of every failure, and `STATUS: COMPLETE` **only if the suite passed**. Return `FAILED` for test failures and `BLOCKED` for unavailable prerequisites. Never use `COMPLETE` to mean merely that a failing command finished.

### Step 2: Iterative targeted repairs

1. For each failing test file, one at a time, delegate diagnosis, a targeted test-only correction, and the strategy's single-file verification command.
2. Do not change application source or weaken legitimate expectations. A source defect triggers the bug handoff and `BLOCKED` status.
3. Enforce three unsuccessful repair attempts per failing file across reruns and agents. Report exhausted or unresolved failures without claiming success.
4. After eligible failing files have been repaired, rerun the **primary** suite as a separate dependent verification step. Do not proceed to the comprehensive suite until it passes completely.

### Step 3: Full/comprehensive suite

1. After the primary suite passes, run the strategy's **full/comprehensive** suite command. If no separate command is defined, use the primary command as the documented fallback and report that fact.
2. Use a finite timeout appropriate to the documented suite runtime; long-running browser/E2E suites may require more than ten minutes. Wait for all results.
3. If a test fails, return to Step 2 for targeted repairs within the remaining attempt budget, then rerun the necessary primary and full suites. Never silently skip failing tests or treat logged blockers as passed.
4. Return `STATUS: COMPLETE` only when both required primary and comprehensive validation gates pass with no unresolved required failures. Otherwise return `BLOCKED` or `FAILED` with diagnostics.

## Phase 4: Update the testing strategy

Only after Phase 3's required suites pass:

1. Delegate to `general` with the exact resolved testing-strategy path and the complete verified test-change inventory. **Only modify that strategy document.**
2. Obtain exact test counts per file and suite using the enumeration commands defined in the strategy or the test runner's supported listing flags. Never guess counts or estimate them from filenames.
3. Update canonical workflow test descriptions and inventory tables for added, renamed, merged, or removed tests. Synchronize per-file and total counts with actual enumeration results.
4. Remove or mark resolved coverage-gap entries that are now addressed. Preserve unrelated testing guidance, safety rules, and still-open gaps.
5. Re-read the updated strategy and compare its inventory/counts with the verified test suite. Return the file changed, enumerated counts, updated sections, and `STATUS: COMPLETE` only after successful write and verification.

**Final report:** Summarize tests added/modified/merged/removed, commands executed, primary and full suite results, verified inventory counts, unresolved handoffs, and any remaining blockers. Do not report the workflow complete if Phase 4 was not verified.

## Example

If a project's testing strategy defines a browser workflow that already saves settings, extend that test to verify another persisted value instead of adding a separate login-and-save test. Run its documented targeted command, then the primary and comprehensive suites. Enumerate actual test counts and update the strategy only after both suites pass. If the test exposes a source defect, return `BLOCKED` and initiate an approved bug-report handoff rather than changing source code here.

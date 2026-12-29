---
name: sdlc-bug-create
description: triage and investigate a reported software defect, check for duplicates, document reproduction evidence, obtain user approval, and record the approved bug in the project tracker. Use when asked to create or log a bug report.
---

# Skill Instructions

**Purpose:** Create an accurate, approved bug-tracker entry without modifying application code. Preserve the four-phase lifecycle: (1) intake, (2) investigation and draft, (3) user approval, (4) tracker finalization.

## Shared orchestration and safety contract

- **Orchestrator only:** The primary agent coordinates intake, delegation, progress, and approval. It does not directly inspect code, edit files, or execute shell commands. Delegate investigation to `explore` when read-only; use `general` when project-defined reproduction requires execution or when updating the tracker. `todowrite` tracks phases, not delegation. If unavailable, maintain a conversational checklist. Keep at most one dependent top-level phase `in_progress`.
- **Subagent context and completion:** Each delegated prompt must include the reported issue, resolved paths, prior findings, constraints, evidence requirements, and exact deliverable. Require `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED`, plus observations, commands/results, files examined/changed, uncertainty, and next action. Wait for the final verified result and any finite background work before advancing. Do not rely on obsolete session-ID, idle-notification, or turn-boundary assumptions; use the actual OpenCode 2.7.0 completion mechanism.
- **Optional nested delegation:** A `general` subagent may delegate a bounded read-only investigation to `explore` when useful and permitted by the configured depth (target 2). The parent owns the final evidence and report. Do not parallelize dependent phases or repeat work without a reason.
- **Documentation discovery:** Read applicable `AGENTS.md` instructions for mapped project documents and safety conventions first. Otherwise resolve `Requirements.md`, `Plan.md`, `Testing Strategy.md`, and `Bugs.md` by conventional filenames, then inspect equivalent documents. Validate the selected documents' purposes. If necessary requirements, testing instructions, or tracker location are ambiguous, return `BLOCKED` and ask rather than inventing them. Requirements define expected behavior; the testing strategy defines applicable reproduction methods, commands, isolation, and cleanup.
- **Modification boundary:** This is a documentation-only workflow. Never change application source, tests, configuration, requirements, or plans. Only the resolved bug tracker may be modified, **after explicit user approval of the exact proposed entry**. Temporary reproduction artifacts may be created only in project-authorized scratch locations and must not be committed. Respect existing tracker content and unrelated user changes.
- **Verification and safety:** Reproduce using the method defined by the project's testing strategy where practical. Manual terminal interaction is not universally required. Do not run unsafe or destructive reproduction without documented isolation and required approval. Follow special-case gates, sandbox synchronization, scratch capture, and process cleanup. Use finite, project-appropriate timeouts; do not treat a running process as completed. If a correctable investigation or tracker-write failure occurs, diagnose it and allow at most three unsuccessful targeted repair attempts for that work item across subagents; stop earlier when blocked, and request authorization for further attempts.
- **Evidence discipline:** Clearly distinguish observed facts, user-reported behavior, suspected causes, and unverified assumptions. Do not claim reproduction when it was not demonstrated. Never silently convert a possible duplicate into a new issue.

## Phase 1: Information gathering and intake

1. Record intake in progress and use the `question` tool, or equivalent user-facing question mechanism, to request a clear description of the defect. Provide a short heading such as **Bug report** and a free-form answer option.
2. Ask for additional details only when needed: expected versus actual behavior, steps to reproduce, affected environment/version, severity, frequency, logs, and known dependencies. User-provided severity is an estimate until corroborated.
3. Preserve the user's wording and relevant evidence. Do not require the user to know a root cause or to provide every optional field.
4. Advance when enough information exists for a focused investigation; otherwise ask a targeted follow-up.

## Phase 2: Technical investigation, reproduction, and draft

1. Record investigation in progress and delegate to `general` when execution is needed, otherwise `explore`. Supply the exact bug report, resolved documents, and safety restrictions. Await a verified final report.
2. Read the requirements, plan, testing strategy, and existing bug tracker. Identify the expected behavior, affected modules, dependencies, and current implementation context. Check the tracker's **Current Bug Reports** or equivalent active-issues section for duplicates and related issues. If a likely duplicate exists, report its identifier and differences to the orchestrator; ask the user whether to update or link it instead of blindly appending a duplicate.
3. Determine the applicable reproduction method from the testing strategy. When it defines a **Manual Dynamic Testing** procedure, use that procedure and its documented runner, startup configuration, inputs, and captures. When another method is specified, follow it instead. Do not invent an interactive terminal runner.
4. Before execution, enforce any **Special Case** or destructive-workflow safety gates. Where required, prepare an isolated sandbox, copy relevant current source from the working repository into it, and perform mandatory validations. Never copy generated binaries or runtime configurations back into the working repository. Keep captures and logs in authorized temporary locations, not test directories or Git history. Terminate temporary sessions/processes when finished.
5. Record one of four reproduction outcomes:
   - **Reproduced:** the reported behavior was observed with supporting steps and output.
   - **Partially reproduced:** some but not all behavior was observed; identify the gap.
   - **Attempted, not reproduced:** execution completed but did not demonstrate the reported defect.
   - **Unavailable:** reproduction could not be attempted safely or with the available environment; state why.
6. Determine whether later automated regression coverage is warranted under the testing strategy. Record this as a recommendation for the testing workflow; do **not** add or modify tests here.
7. Draft an entry using the existing tracker format where possible, including:
   - Clear title and proposed identifier (only if the tracker convention supports one).
   - Reported behavior and expected versus actual results.
   - Severity/priority with supporting rationale and any uncertainty.
   - Affected modules, dependencies, and requirement references.
   - Reproduction status, environment, exact verified steps, and evidence; if unverified, describe attempted steps without presenting them as verified.
   - Suspected cause clearly labeled as a hypothesis, if applicable.
   - Suggested regression-test follow-up and current status.
8. Return the **complete proposed entry** to the orchestrator with `STATUS: COMPLETE` if evidence and limitations are accurately recorded. Use `BLOCKED` for an unresolved safety/authority issue, or `FAILED` with diagnostics for an unsuccessful technical investigation that prevents drafting.

**Phase gate:** No tracker write is permitted during intake or investigation. Proceed to Phase 3 only with a complete, reviewable draft.

## Phase 3: User verification and approval

1. Present the entire proposed bug entry to the user, including reproduction status and uncertainty, through `question` or the available user-approval mechanism.
2. Offer clear choices such as **Approve** and **Request changes**, with free-form feedback supported.
3. **Wait for explicit approval of the exact entry.** Silence, tool success, or earlier permission to investigate does not constitute approval to append it.
4. If changes are requested, revise the draft through the appropriate delegated investigation or drafting step, then present the updated entry again for approval. Do not reuse approval for a materially changed entry.
5. If the user declines or approval is unavailable, stop without modifying the tracker.

## Phase 4: Finalize the approved tracker entry

1. Record finalization in progress. Delegate to `general`, embedding the **exact approved entry** and the resolved tracker path in its prompt.
2. Re-read the tracker immediately before editing to detect new duplicates, changed identifiers, or concurrent edits. If the approved entry would conflict with current tracker state, return `BLOCKED` for user review rather than silently changing its meaning.
3. Append the approved entry to **Current Bug Reports** or the project's equivalent active-issues section. Update the tracker’s **Project Roadmap** or status summary when such a section exists and is part of its conventions. Do not alter unrelated entries or files.
4. Re-read the updated tracker and verify the exact approved content appears once, in the correct location, with consistent identifier/status and any required summary update.
5. Return the tracker path, recorded bug title/ID, write verification, and `STATUS: COMPLETE`. Otherwise return `BLOCKED` or `FAILED` with the precise reason, without claiming the bug was saved.
6. Only after verified completion, mark the final `todowrite` item complete and inform the user that the issue is tracked and available for the `sdlc-bug-fix` workflow.

## Example

A user reports an intermittent failure after saving a setting. If the project testing strategy requires browser-based reproduction but the necessary environment is unavailable, draft the report with **Reproduction: Unavailable**, the user's steps labeled as reported, the missing environment documented, and a suggested regression test. Ask for approval before adding it to the tracker. Do not claim that the failure was reproduced.

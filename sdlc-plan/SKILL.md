---
name: sdlc-plan
description: reconcile project requirements, revision history, existing plan tasks, source implementation, and testing strategy to generate a current actionable development plan. Use when asked to create or refresh an SDLC implementation plan.
---

# Skill Instructions

**Purpose:** Produce a clean, actionable plan for outstanding work, including workflow-aligned testing. Preserve the two-phase process: (1) revision and gap analysis, (2) regenerate the plan using verified findings. Prune completed and obsolete tasks while retaining still-relevant decisions and unresolved work.

## Shared orchestration and safety contract

- **Orchestrator only:** The primary agent coordinates, tracks progress, asks necessary questions, and reviews results. It must not directly inspect project files, edit files, or execute shell commands. Delegate read-only analysis to `explore` and authorized document writing to `general` using `subagent`. `todowrite` tracks phases, not delegation; if unavailable, maintain a conversational checklist. Keep at most one dependent top-level phase in progress.
- **Subagent prompt:** Provide the task objective, resolved paths, prior findings, modification scope, project constraints, expected output, and completion criteria. Subagents do not inherit the entire conversation. Require `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED`, with evidence, files examined/modified, verification, unresolved questions, and next action. Do not advance on dispatch acknowledgements, idle events, or unfinished background work. Follow the actual OpenCode 2.7.0 subagent lifecycle, not fixed session-ID or turn-boundary assumptions.
- **Optional nested delegation:** A delegated agent may use a bounded read-only `explore` investigation when useful and permitted by the configured depth (target 2). Do not parallelize dependent phases or delegate the same analysis redundantly. The parent remains accountable for its results.
- **Documentation discovery:** Read applicable `AGENTS.md` instructions first for explicit paths and conventions. Otherwise find `Requirements.md`, `Plan.md`, and `Testing Strategy.md` by conventional names, then inspect equivalent documents. Confirm the document's actual purpose. Requirements are the functional authority; the testing strategy governs test layers, locations, canonical workflows, commands, and consolidation rules. If required documents conflict or cannot be identified confidently, return `BLOCKED` and request clarification. Do not invent version numbers or testing methods.
- **Modification scope:** Only create or update the resolved plan document. Never modify source, configuration, requirements, testing strategy, or test files in this skill. Read-only inspection of test files is allowed when needed to assess coverage and consolidation. Preserve unrelated user changes.
- **Execution safety:** Respect project-defined isolation and permission gates. A successful tool dispatch does not establish task completion. If a correctable document-generation or validation failure occurs, diagnose and retry with a targeted change; stop after three unsuccessful repair attempts per work item, including across delegated agents, unless the user explicitly authorizes more. Stop earlier on an unproductive blocker.

## Phase 1: Revision, codebase, testing strategy, and existing plan analysis

1. Mark analysis `in_progress`, delegate to `explore`, and wait for a verified final report.
2. Resolve and read the requirements and testing strategy, and the existing plan if present. Extract the current target version from the requirements' revision history **when available**. If the revision history is absent, use an explicitly documented version elsewhere or mark the version unspecified; never fabricate one.
3. Compare the baseline version in the existing plan with the target version. Identify skipped/intermediate revisions and compile their cumulative functional, structural, and architectural changes when the history supports it. Flag ambiguous or missing revision evidence instead of guessing.
4. Review the current source implementation against the cumulative requirements. Exclude designated test directories from implementation-gap assessment, but inspect relevant existing tests separately for planning test work. Cite concrete file paths and relevant lines where available.
5. Reconcile **every existing plan action item, checklist task, and bug reference** against the code and current requirements. Classify each as:
   - **Resolved:** confirmed implemented and verified to the degree supported by evidence; remove from the active task list.
   - **Obsolete:** superseded or explicitly removed from authoritative requirements; remove from active tasks with a reason.
   - **Outstanding:** still missing, incomplete, unverified, or newly required; retain as actionable work.
   - **Uncertain:** insufficient evidence or contradictory requirements; flag for clarification, not silent deletion.
6. Preserve relevant engineering decisions, dependencies, constraints, and unresolved questions needed for current work; do not carry forward historical drift notes or completed checkboxes merely as active tasks.
7. Plan testing from the project's testing strategy. Prefer extending existing canonical workflow tests when its consolidation/anti-redundancy guidance supports that approach; identify fragmented, overlapping, or default-only tests that need consolidation. Propose new tests when behavior represents a distinct workflow or isolated edge case requiring separate coverage. Do not hardcode a framework or test command.
8. If the strategy specifies settings-to-frontend verification, plan tests that set and save a **custom value** and verify the value in the target UI rather than merely checking defaults. Treat settings pages, browser workflows, and configuration persistence as project-specific patterns, not universal requirements.
9. Return a structured report: target version or unspecified status, revision jumps, resolved/obsolete items to prune with evidence, outstanding/new work, uncertain decisions, relevant engineering constraints, and workflow-aligned testing/consolidation tasks. End with `STATUS: COMPLETE` only when the findings are coherent and supported.

**Phase gate:** Do not begin writing until Phase 1's analysis has returned and unresolved material contradictions are addressed. Pass the full verified analysis into the Phase 2 prompt.

## Phase 2: Generate or reconcile the plan artifact

1. Mark Phase 2 `in_progress` and delegate to `general`, supplying the complete Phase 1 report, resolved plan path, and explicit restriction to modify **only** that plan.
2. If the plan does not exist, create it. If it exists, read it in full before regeneration. Regenerate a clean **current-work** plan, intentionally pruning verified resolved and obsolete active tasks while preserving relevant unresolved items, decisions, dependencies, and project-specific sections. Do not overwrite uncertain work without clarification.
3. Use the established plan layout where applicable, with these sections:
   - **Header:** `Version [Target Version]` when a target version is established; otherwise label the version as unspecified without inventing one.
   - **Revision Jump Context:** list intermediate versions and primary changes when applicable.
   - **Section 1: Current State Assessment:** requirements-to-code verification table, outstanding functional/structural drift, and evidence.
   - **Section 2: Core Engineering Decisions or Filename Consistency:** applicable architectural and naming decisions; retain established relevant decisions.
   - **Section 3: Testing & Verification Status:** unchecked `- [ ]` tasks for outstanding/new work, grouped by the test layers and workflows actually defined by the testing strategy (for example unit, integration, E2E, and manual only when applicable).
   - **Section 4: Exit Codes:** include when relevant to the project; otherwise mark not applicable or follow the established plan convention.
   - **Section 5: Security:** relevant security work and constraints.
   - **Section 6: Dependencies:** blockers and ordering constraints.
   - **Section 7: Non-Functional Requirements:** applicable performance, accessibility, reliability, or other project-defined requirements.
4. **Existing workflows first:** When the testing strategy defines canonical workflow tests, frame Section 3 tasks as extensions or consolidations of those tests where appropriate. Add a separate test only for a genuinely distinct workflow or isolated edge case. Include testing-strategy inventory/count synchronization tasks when changes would affect its canonical test list, but do **not** modify that strategy here.
5. **Settings verification when applicable:** For projects with configurable settings and a documented settings-to-frontend testing rule, specify saving a nondefault custom setting and verifying it in the target frontend behavior. Do not impose this workflow on projects without such settings.
6. **Inventory and consolidation:** Include unchecked tasks to consolidate redundant or single-property tests in affected files and update canonical test descriptions/counts when required by the testing strategy. Do not guess exact counts.
7. Review the complete generated plan against Phase 1 findings. Confirm every outstanding requirement is represented, resolved/obsolete active tasks were pruned with justification, existing relevant decisions remain, uncertain items are identified, and no non-plan files changed.
8. Return the plan path, version context, summary of retained/pruned/new work, testing tasks, verification performed, and `STATUS: COMPLETE` only after the file is written and checked. Otherwise return `BLOCKED` or `FAILED` with specifics.

**Final gate:** Mark Phase 2 complete and report success only after the saved plan has been verified. Do not claim completion for a draft that was not written.

## Example

If a plan for version `1.1.0` has two tasks already implemented and requirements now specify `1.1.2` with an intermediate `1.1.1` change, identify the cumulative revision delta, prune the two verified completed tasks, retain unresolved decisions, and create only outstanding implementation and project-defined verification checkboxes in the refreshed plan.

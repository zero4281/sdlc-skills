---
name: sdlc-update
description: compare project requirements, revision history, implementation plan, and source code to identify outstanding implementation gaps and regenerate the project update artifact. Use when asked to assess implementation drift or refresh an SDLC gap report.
---

# Skill Instructions

**Purpose:** Produce a precise implementation-only gap assessment that drives `sdlc-implement`. Preserve the original two phases: (1) technical assessment of cumulative requirements, plan, and code, and (2) regeneration of the update artifact. Exclude test coverage and test-file work from this artifact.

## Shared orchestration and safety contract

- **Orchestrator only:** The primary agent coordinates, tracks phases, and reviews results. It must not directly inspect project files, modify files, or execute shell commands. Delegate read-only investigation to `explore`, and authorized artifact writing to `general`, using `subagent`. Use `todowrite` only for progress tracking, never to dispatch work. If unavailable, maintain a conversational checklist. Keep at most one dependent top-level phase `in_progress`.
- **Subagent context and results:** Supply each child a self-contained prompt with resolved paths, objectives, prior findings, constraints, and expected output. Require `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED`, with evidence, paths/line references, files changed, verification, and remaining uncertainties. Wait for a verified final result, including any finite background work, before advancing. Follow the actual OpenCode 2.7.0 subagent lifecycle rather than hardcoding session-ID, idle-notification, or turn-boundary assumptions.
- **Optional nested delegation:** A subagent may delegate a bounded read-only investigation to `explore` when beneficial and permitted by the configured depth (target 2). Do not duplicate analysis or parallelize dependent phases. The parent owns evidence quality and completion.
- **Documentation discovery:** Read applicable `AGENTS.md` instructions first for document mappings and project conventions. Otherwise locate `Requirements.md`, `Plan.md`, `Update.md`, and `Testing Strategy.md` by conventional filenames, then inspect equivalent documents. Validate their purposes and report ambiguous mappings as `BLOCKED`. Requirements are authoritative for expected functionality; the plan describes intended implementation; the codebase is evidence of actual behavior; the testing strategy identifies test directories to exclude from implementation analysis. Do not invent missing requirements, revisions, or file locations.
- **Modification boundary:** This is a documentation-only workflow. Only create or update the resolved update/gap-assessment artifact. Never modify source, configuration, tests, requirements, plan, or testing strategy. Exclude all project-designated test directories from implementation-gap scanning. Do not include test coverage gaps, test-file changes, or testing work items in the generated update artifact; those belong to `sdlc-update-tests` and the testing plan.
- **Failure and safety:** Respect project and OpenCode permissions. Preserve unrelated user changes. Diagnose any failed read/write/validation before retrying; allow no more than three unsuccessful targeted correction attempts per work item across subagents, then return `FAILED` and request explicit authorization. Stop early on missing authority or ambiguous requirements. Never report a generated artifact as saved until its contents have been verified on disk.

## Phase 1: Technical gap assessment

1. Record assessment `in_progress`, delegate to `explore`, and await a verified final report.
2. Resolve and read the authoritative requirements, active plan, and testing strategy. Read the current update artifact if it exists to identify relevant unresolved context, except when it contains a known stale marker.
3. **Stale markers:** If the update artifact contains `Update.md is stale — re-run /sdlc-update.` or `Update.md is stale — re-run the sdlc-update skill.`, treat the old assessment as stale and do not use it as evidence of implementation status. Apply the equivalent rule if the project uses a mapped filename and explicitly documents a stale marker.
4. **Revision history:** Inspect the requirements' revision history when present. Determine the implementation baseline and target version from documented evidence. Identify skipped or intermediate revisions and compile their cumulative functional, structural, and architectural changes. If revision history or version information is missing, assess current authoritative requirements against code and plan without inventing intermediate versions; flag material ambiguity.
5. **Plan reconciliation:** Read the active plan as the development baseline, but exclude **Section 3: Testing & Verification Status** (or its equivalent testing section) from implementation-gap work. When requirements and plan conflict, requirements govern expected behavior; report the contradiction explicitly rather than silently treating plan assertions as facts.
6. **Code inspection:** Review relevant local source files, excluding all test directories identified by the testing strategy. Compare the implementation against the cumulative requirements and non-testing plan items. Inspect actual code and relevant call paths, not merely task completion claims.
7. Classify findings into:
   - **Missing or incomplete:** required functionality absent, partial, or unverified against the specified behavior.
   - **Implementation drift:** plan claims completion but code contradicts the requirements, or architecture/behavior differs materially.
   - **Explicitly prohibited or obsolete:** code violating an explicit requirement, deprecation, or confirmed removal decision.
   - **Undocumented or uncertain:** implemented behavior not described in requirements, but not explicitly prohibited. Do **not** automatically recommend deletion; flag for clarification.
8. For each actionable finding, record requirement/revision reference, expected behavior, observed implementation, exact file path and relevant line range where available, supporting evidence, dependency, and recommended source-code action. Distinguish confirmed facts from hypotheses. Do not invent line numbers.
9. Return a structured assessment of additions, modifications, confirmed removals, drift, and uncertain items. Explicitly summarize multi-revision jumps when applicable. End with `STATUS: COMPLETE` only when the findings are sufficiently grounded; otherwise return `BLOCKED` or `FAILED` with missing evidence.

**Phase gate:** Do not begin writing until Phase 1's verified assessment is complete. Carry the entire relevant finding set into Phase 2's self-contained delegation prompt.

## Phase 2: Generate or replace the update artifact

1. Mark Phase 2 `in_progress`. Delegate to `general`, embedding the verified Phase 1 assessment and the resolved update artifact path. Authorize modification of **only that artifact**.
2. If the artifact does not exist, create it. If it exists, read it in full before regeneration. The update artifact is a current-state gap report and may be regenerated in full; reconcile still-relevant unresolved findings from the prior non-stale report, but do not preserve obsolete assertions or stale markers as current facts.
3. Write the following structure, adapting headings only to established project conventions:
   - **Summary:** current requirements target or unspecified version, implementation baseline, key gaps, and any documented skipped/intermediate revisions.
   - **Missing or Incomplete Requirements:** actionable source additions or modifications with requirement references, evidence, file targets, and relevant line ranges.
   - **Implemented but Non-Required: Features to Remove:** only explicitly prohibited or confirmed obsolete functionality, with exact targets, rationale, and authority. Put merely undocumented features in an **Uncertain / Requires Decision** subsection, not in the removal list.
   - **Compliance Table:** map authoritative requirements and non-testing plan items to observed source status, evidence, and necessary action.
   - **Dependencies and Decisions:** blockers, ordering constraints, and contradictions requiring clarification.
   - **Immediate Next Steps:** ordered, discrete implementation work items suitable for `sdlc-implement`, including source targets and expected outcomes.
4. **No testing work:** Exclude test coverage gaps, test additions/removals, test runner changes, and test-file modifications. If testing concerns are discovered incidentally, mention them only in the final conversational handoff to the appropriate testing workflow, not as implementation tasks in the artifact.
5. Verify the saved document against Phase 1 findings. Confirm every actionable implementation gap is represented, removals have explicit authority, uncertainty is labeled, current evidence is accurate, and no non-artifact files changed.
6. Return the artifact path, summary of actionable items and uncertain decisions, verification performed, and `STATUS: COMPLETE` only after the write is confirmed. Otherwise return `BLOCKED` or `FAILED` with diagnostics.

**Final gate:** Mark Phase 2 complete only after the artifact is saved and verified. Do not start implementation automatically; report that the gap assessment is ready for the `sdlc-implement` workflow.

## Example

If requirements version `1.1.2` includes a change introduced in `1.1.1`, and the plan claims the feature is complete but source inspection shows the old behavior, record the cumulative revision context, expected versus actual behavior, and exact source target in the compliance table. If another existing feature is merely absent from the requirements, flag it as uncertain rather than instructing `sdlc-implement` to remove it.

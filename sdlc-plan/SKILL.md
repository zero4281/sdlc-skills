---
name: sdlc-plan
description: Use this skill to perform a gap analysis between Requirements.md, the current codebase, and existing Plan.md tasks, then generate a clean Plan.md.
---

# Skill Instructions

**Constraint:** Do not modify any source code files, configuration files, or files inside designated test directories defined in `./Testing Strategy.md`. Only modify `./Plan.md`. Use the `todowrite` tool (requires `experimental.todo: true`) to track the planning lifecycle.

⚠️ **STRICT AGENT BOUNDARY & ORCHESTRATION RULES:**
- You are acting SOLELY as an **orchestrator**. You must NOT perform direct work (file edits, code analysis, or terminal execution) in the main interface.
- All technical inspection, file updates, and shell executions MUST be delegated via the `subagent` tool.
- Call `subagent` with `agent` (`general`, or `explore` for read-only analysis), a short `description`, and a complete, self-contained `prompt`. Subagents start with fresh context, so restate every path, selection, prior finding, and constraint.
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish—it returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, advance to Phase 2, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE GUARD:** Every subagent prompt MUST require ending its final report with `STATUS: COMPLETE`. When `<background-result kind="subagent">` arrives, verify that the complete deliverable and `STATUS: COMPLETE` are present before advancing; if work is still running in the background, end your turn again and wait for the follow-up `<background-result kind="subagent">`.
- V2 subagents cannot launch their own subagents (`experimental.subagent_depth` defaults to 1). All delegation happens from this orchestrator; a subagent that hits a blocker returns and you decide the next step.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn; mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** Perform steps strictly in sequence across separate turns. Dispatch Phase 1, end your turn immediately, and do not dispatch Phase 2 until Phase 1's `<background-result kind="subagent">` has returned with `STATUS: COMPLETE`.

---

## Phase 1 — Revision & Gap Analysis

Record the analysis step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: explore` (read-only analysis) and the following prompt, and **immediately end your turn**.

> Read `./Requirements.md` as the authoritative functional baseline, and read `./Testing Strategy.md` to understand the project's designated test directories, testing layers, canonical workflow tests, and test consolidation/anti-redundancy rules.
> 
> **REVISION HISTORY ANALYSIS:**
> Parse the **Revision History** table/section at the end of `./Requirements.md`. 
> 1. Identify the current target version from the latest entry in the Revision History.
> 2. Read the current version heading and active tasks in `./Plan.md` (if it exists). 
> 3. Identify any intermediate or skipped revisions between the baseline version in `Plan.md` and the target version in `Requirements.md` (e.g., jumping from `1.1.0` directly to `1.1.2`, skipping `1.1.1`).
> 4. Compile a cumulative list of all functional, structural, and architectural changes across all intermediate revisions leading up to the target version.
> 
> **CODEBASE, TESTING STRATEGY & EXISTING PLAN RECONCILIATION:**
> Review all source code files (excluding designated test directories defined in `./Testing Strategy.md`) to compare current codebase state against both `./Requirements.md` AND existing items in `./Plan.md`.
> - Check every action item, checklist task, and bug noted in the old `./Plan.md` directly against current source files.
> - **Flag for Exclusion:** Flag any task, bug, or requirement that has already been implemented/resolved in the code, or removed from `./Requirements.md`, so it is excluded during file generation.
> - **Flag for Retention:** Retain ONLY genuinely outstanding gaps, unverified code, structural drift, or new requirements from `Requirements.md`.
> - **Workflow-Aligned Test Planning:** When assessing testing and verification requirements for the target version (for Section 3 of `./Plan.md`), map new or changed behaviors onto the **existing workflow tests** documented in `./Testing Strategy.md` wherever possible, and identify any redundant, fragmented, or default-only tests in affected test files that should be consolidated per `./Testing Strategy.md`.
> 
> Return a clear summary of findings:
> 1. List of items from old `Plan.md` confirmed RESOLVED or OBSOLETE (to be pruned).
> 2. List of remaining/new work strictly required for target version.
> 3. Workflow-aligned testing and consolidation tasks for Section 3 of `Plan.md`.
> 4. Explicit notes on any multi-revision jump context.
> 
> Conclude your summary with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 2 until Phase 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE` and the full analysis summary.

---

## Phase 2 — Generate/Replace Plan Artifact

Once Phase 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, mark Phase 1 `completed` and Phase 2 `in_progress` in `todowrite`. Call the `subagent` tool with `agent: general`, **embedding the verified Phase 1 findings directly into the prompt** (subagents start with fresh context), and **immediately end your turn**.

> Verified Phase 1 Revision & Gap Analysis Findings:
> "[Insert Full Phase 1 Summary Here]"
> 
> Only modify `./Plan.md` (do not modify source, config, or test files). Create `./Plan.md` if it does not exist. If it exists, completely overwrite and replace its contents.
> 
> ⚠️ **PRUNING & REPLACEMENT RULE:** The file generation step prunes completed and obsolete items by completely replacing `Plan.md` with a fresh build containing ONLY active, outstanding tasks and current state assessments. Do NOT carry forward resolved tasks or historical drift notes.
> 
> Structure `./Plan.md` as follows:
> - **Header Tag:** `**Version [Target Version]**`
> - **Revision Jump Context (If applicable):** If intermediate revisions were jumped (e.g., `1.1.0` → `1.1.2`), include a sub-section explicitly listing all intermediate versions processed during this planning cycle and their primary changes.
> - **Section 1: Current State Assessment** (Verification table and remaining structural/functional drift breakdown).
> - **Section 2: Core Engineering Decisions or Filename Consistency** (Architectural alignment for all target changes).
> - **Section 3: Testing & Verification Status** (Unit, Integration, E2E, and Manual Checklists for remaining/new work using `- [ ]` checkboxes).
>   - **Extend Existing Workflows First:** Frame test tasks around extending the existing workflow tests defined in `./Testing Strategy.md` rather than creating a separate standalone test per requirement bullet. Propose a new test only when a feature introduces a genuinely distinct workflow or isolated edge case.
>   - **Settings → Frontend Verification:** For any new or modified configurable setting, specify testing it by setting a custom value on the settings page and verifying that value on the frontend — never by checking default values on the homepage.
>   - **Consolidation & Inventory Sync:** Include `- [ ]` tasks to merge any redundant or single-property tests in the affected test files and to update the canonical test list and enumerated counts in `./Testing Strategy.md`.
> - **Section 4: Exit Codes**
> - **Section 5: Security**
> - **Section 6: Dependencies**
> - **Section 7: Non-Functional Requirements**
> 
> Confirm `./Plan.md` has been written and verified, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Only after Phase 2's `<background-result kind="subagent">` returns `STATUS: COMPLETE` confirming `./Plan.md` has been written should you mark Phase 2 `completed` in `todowrite` and report completion to the user.

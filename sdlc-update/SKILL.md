---
name: sdlc-update
description: Use this skill to perform a gap assessment between Requirements.md, Plan.md, and the source code, generating or replacing Update.md.
---

# Skill Instructions

**Constraint:** Do not modify any source code files, configuration files, or files inside `./Tests/` (or designated test directories defined in `./Testing Strategy.md`). Only modify `./Update.md`. Do not include test coverage gaps or test file changes in this artifact. Use the `todowrite` tool (requires `experimental.todo: true`) to track the gap analysis lifecycle.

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

## Phase 1 — Technical Gap Assessment

Record the assessment step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: explore` (read-only analysis) and the following prompt, and **immediately end your turn**.

> Read `./Requirements.md` to establish the absolute, authoritative functional baseline and ultimate source of truth for the project.
> **IMPORTANT:** Parse the **Revision History** table at the end of `./Requirements.md`. Identify all revisions spanning from the current implementation baseline up to the target version (including any skipped or intermediate versions like `1.1.1` $\rightarrow$ `1.1.2`). Build a cumulative list of all required changes across these revisions.
> 
> Read `./Plan.md` to establish the active development baseline, explicitly ignoring Section 3 (Testing & Verification Status). Treat Requirements.md as a strict override if any contradictions exist between the Plan and the Requirements.
> Check if `./Update.md` currently contains either stale placeholder text: "Update.md is stale — re-run /sdlc-update." (V1 form) or "Update.md is stale — re-run the sdlc-update skill." (V2 form). If either is present, ignore the current content of Update.md completely.
> Review all local source code files, explicitly ignoring any files inside designated test directories defined in `./Testing Strategy.md`.
> 
> Perform a comprehensive multi-way gap assessment across the cumulative Requirements delta, the Plan, and the active codebase to identify:
> 1. Required features from all target/intermediate revision specifications or plan that are missing, incomplete, or partially implemented in the source code.
> 2. Implemented features currently in the source code that violate constraints or are explicitly omitted by Requirements.md (features to prune).
> 3. Any functional discrepancies or "drift" where Plan.md claims a requirement is complete, but the actual code implementation falls short of the Requirements.md specification.
> 
> Return a clear structural breakdown of required updates and code to prune, including exact file paths and relevant line ranges, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 2 until Phase 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE` and the full technical gap summary.

---

## Phase 2 — Generate/Replace Update Artifact

Once Phase 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, mark Phase 1 `completed` and Phase 2 `in_progress` in `todowrite`. Call the `subagent` tool with `agent: general`, **embedding the verified Phase 1 gap assessment findings directly into the prompt** (subagents start with fresh context), and **immediately end your turn**.

> Verified Phase 1 Gap Assessment Findings:
> "[Insert Full Phase 1 Gap Assessment Summary Here]"
> 
> Only modify `./Update.md` (do not modify source, config, or test files). Create `./Update.md` if it does not exist. If it does exist, completely overwrite and replace its entire contents.
> Write the gap assessment results into the file using the following layout:
> - A high-level Summary of the required alignment, explicitly calling out any multi-revision jumps processed (e.g., Target `1.1.2` including skipped `1.1.1` deltas).
> - An explicit section detailing "Implemented but Non-Required: Features to Remove" (specifying file targets, line ranges, and rationale based on Requirements.md).
> - A structured compliance table mapping out the codebase status against core functional specifications in Requirements.md and non-testing sections of Plan.md.
> - A clear set of immediate Next Steps for implementation.
> 
> CRITICAL: Ensure no test-related work items or test suite gaps are written to this file. Confirm `./Update.md` has been written and verified, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Only after Phase 2's `<background-result kind="subagent">` returns `STATUS: COMPLETE` confirming `./Update.md` has been written should you mark Phase 2 `completed` in `todowrite` and report completion to the user.

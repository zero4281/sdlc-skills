---
name: sdlc-bug-fix
description: Use this skill to select, implement, verify via manual dynamic testing then automated testing, and document fixes for items in the Bugs.md file.
---

# Skill Instructions

**Constraint:** Do not modify any files inside designated test directories or configuration metrics during this initial execution loop. Only modify the targeted source code files requiring the fix and update `./Bugs.md`. Use the `todowrite` tool (requires `experimental.todo: true`) to track the lifecycle of this fix.

⚠️ **STRICT AGENT BOUNDARY & ORCHESTRATION RULES:**
- You are acting SOLELY as an **orchestrator**. You must NOT perform direct work (file edits, code analysis, or terminal execution) in the main interface.
- All technical inspection, file updates, interactive session setups, and shell executions MUST be delegated via the `subagent` tool.
- Call `subagent` with `agent` (`general`, or `explore` for read-only analysis), a short `description`, and a complete, self-contained `prompt`. Subagents start with fresh context, so restate every path, selection, prior finding, and constraint.
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish—it returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, invoke `question` for a subsequent step, advance phases, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE / BACKGROUND-SHELL GUARD:** OpenCode V2 sends `<background-result kind="subagent">` *each time* a child session goes idle—including if a long `shell` command exceeded the 120s default timeout and moved to the background while still running. Every subagent prompt MUST require ending its final report with `STATUS: COMPLETE` (or `STATUS: FAILED`). When `<background-result kind="subagent">` arrives, inspect it: while a command is confirmed still running, **do NOT advance or spawn another `subagent`**—end your turn and wait for that command's completion result. If the child has finished all commands but its final deliverable or `STATUS:` marker is missing, treat the result as `STATUS: FAILED` and use the applicable recovery path rather than waiting for another command-completion result. If outstanding work cannot be determined, halt and report that uncertainty instead of advancing or assuming a follow-up will arrive.
- V2 subagents cannot launch their own subagents (`experimental.subagent_depth` defaults to 1). All delegation happens from this orchestrator; a subagent that hits a blocker returns and you decide the next step.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn; mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** Run repairs sequentially on exactly one bug at a time, one `subagent` dispatch per turn. Do not initiate an implementation subagent until Phase 1's `<background-result kind="subagent">` has returned and the user has explicitly selected an item via `question`.

---

## Phase 1 — Select Target Bug

Record an initial parsing item as `in_progress` with `todowrite`, call the `subagent` tool with `agent: explore` (read-only parsing of `./Bugs.md`), and **immediately end your turn**.

> Read `./Bugs.md`.
> Parse `./Bugs.md` to compile a clean list of all pending, uncompleted bug items (including titles, priorities, affected files/modules if noted, and dependencies). Return this list to the orchestrator and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Only once Phase 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE` should you mark Phase 1 `completed` in `todowrite`, present the returned list to the user via the `question` tool (one choice per pending bug item), and wait for them to explicitly select which bug item to resolve.

---

## Phase 2 — Targeted Delegation, Fix & Self-Verification

Once the user selects a bug item, print the message: "Starting work on [Selected Bug Title]." Record the Phase 2 implementation item as `in_progress` with `todowrite`, dispatch **one** `subagent` (`agent: general`), and **immediately end your turn**.

> 1. **Context & Safety Review:** 
>    
>    - Ingest the full bug description, reproduction steps, and dependencies from `./Bugs.md` for: **[Selected Bug Title]**.
>    - Read the **Manual Dynamic Testing** section of `./Testing Strategy.md` to identify all setup requirements, safety gates, environment rules, session tools, or special isolation protocols required when working on or verifying this functional area.
>    - Review the relevant source code files in the codebase.
>    
> 2. **Implementation:** Implement the precise source code modification required to resolve the bug, adhering to expected outcomes and behaviors defined in `./Requirements.md` and `./Plan.md`. Do not touch markdown tracking documents or test files.
>    
> 3. **Static & Syntax Self-Verification:** Perform a mandatory self-check on all edited files:
>    
>    - Run language-appropriate syntax, linting, or basic static checks via `shell` in the foreground (`timeout: 600000`, never `background: true`) on modified files to verify no syntax or parse errors were introduced.
>    - Run `git diff` to carefully review all edits against the expected outcomes in `./Requirements.md` and `./Plan.md` to confirm the fix is complete, correct, and free of unintended modifications.
>    
> 4. **Phase 2 Repair Loop:** If syntax errors, incomplete edits, or unintended side effects are discovered during self-verification, **immediately fix them** and repeat the self-verification steps. 
>    
> Once syntax checks pass cleanly and `git diff` confirms accurate edits, return a summary detailing the changes made and the files modified, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 3 until Phase 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`.

---

## Phase 3 — Context Re-Ingestion, Verification & Regression Testing

Once Phase 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, mark Phase 2 `completed` and Phase 3 `in_progress` in `todowrite`. Call `subagent` (`agent: general`) **carrying forward `[Selected Bug Title]` and Phase 2's change summary**, then **immediately end your turn**.

> **Context Synchronization:** Before beginning verification:
> 
> 1. Re-read the target bug entry for **[Selected Bug Title]** directly from `./Bugs.md` to refresh the full bug description, reproduction steps, and criteria.
> 2. Review the Phase 2 change summary ("[Insert Phase 2 Summary Here]") and run `git diff` to identify the exact code paths and surface areas modified in Phase 2.
> 
> ---
> 
> 1. **Manual Dynamic Testing:** Read and execute the **Manual Dynamic Testing** procedure outlined in `./Testing Strategy.md` for all verifications without exception. Extract session runner protocols, environment flags, and interactive navigation steps directly from `./Testing Strategy.md`.
> 
> **Session Interaction & Capture Rules:** Enforce the following execution rules strictly during the interactive verification:
> 
> - *MANDATORY — Environment Isolation & Safety Gates:* Parse `./Testing Strategy.md` for any "Special Case" testing requirements or destructive workflows. If triggered, set up the specified isolation environment (such as a temporary sandbox directory) and execute mandatory validation gates before launching the execution session. Do not run destructive operations directly within the active working repository.
> - *STATE SYNCHRONIZATION POLICY:* 
>   1. **Pre-Test Sync:** Copy fresh, edited source files from the active working repository into the sandbox environment.
>   2. **Post-Failure Sync:** If verification fails, apply code fixes directly to the **active working repository**, *not* inline inside the sandbox. Repeat Pre-Test Sync before the next verification attempt.
> - *Scratch Artifacts:* State captures, execution logs, and output dumps must be written strictly to scratch/temporary locations (e.g., `/tmp/`). Never write scratch artifacts to automated test directories or git history.
> - *Session Cleanup:* Terminate and clean up application instances or interactive test sessions once states are captured.
> - **EARLY SHORT-CIRCUIT:** If manual dynamic testing reveals failures, unexpected crashes, or incorrect behavior during execution, **STOP IMMEDIATELY**. Do not proceed to Step 2 (Automated Testing). Log failures and enter the error handling loop.
> 
> 2. **Automated Testing:** ONLY if Manual Dynamic Testing passes completely, proceed to automated testing. Read `./Testing Strategy.md` to extract the **primary test suite execution command** designated by the document. Execute that command via `shell` in the foreground: NEVER set `background: true`, and pass `timeout: 600000` (10 minutes, or higher if `./Testing Strategy.md` specifies a longer runtime) so OpenCode V2 does not auto-background the test run at 2 minutes. Wait for the complete test output and exit code to verify no regressions were introduced. Do not substitute a longer or release-only full suite for it.
> 
> **ERROR HANDLING LOOP:** If manual dynamic captures reveal defects, OR if the automated test suite fails, apply the necessary source code fix directly to the active working repository source files (never modify test files) and repeat the verification loop until both manual dynamic captures and automated tests pass cleanly. You cannot launch subagents (`subagent_depth` defaults to 1); apply the fix in place and conclude with `STATUS: COMPLETE`, or return full failure diagnostics ending with `STATUS: FAILED`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 4 until Phase 3's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE` confirming both manual dynamic testing and the primary automated test suite passed cleanly (if `STATUS: FAILED` is returned, dispatch a follow-up `general` subagent repair/re-verification pass one turn at a time until `STATUS: COMPLETE` is achieved).

---

## Phase 4 — Finalize Tracking

Once Phase 3's `<background-result kind="subagent">` confirms `STATUS: COMPLETE`, mark Phase 3 `completed` and Phase 4 `in_progress` in `todowrite`. Call `subagent` (`agent: general`) **passing `[Selected Bug Title]` and the verified resolution summary**, and **immediately end your turn**.

> Target Bug Resolved: **[Selected Bug Title]**
> Verified Resolution Summary: "[Insert Resolution Summary Here]"
> 
> Update `./Bugs.md` to officially mark the selected bug item as complete. Include a brief, high-level summary of the resolution changes under its entry or tracking log, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Only after Phase 4's `<background-result kind="subagent">` returns `STATUS: COMPLETE` should you mark Phase 4 `completed` in `todowrite` and report final completion to the user.

---
name: sdlc-implement
description: Use this skill to orchestrate and execute source code updates based on the gaps identified in Update.md, verifying work item by item and conducting full suite validation.
---

# Skill Instructions

**Constraint:** Do not modify any markdown documentation files (`.md`), **with the sole exception of updating `./Plan.md` to mark completed items (`- [ ]` to `- [x]`)**. Do not modify, add, or delete any files inside designated test directories as defined in `./Testing Strategy.md`. Use the `todowrite` tool (requires `experimental.todo: true`) to manage high-level implementation tracking.

⚠️ **STRICT AGENT BOUNDARY & ORCHESTRATION RULES:**
- You are acting SOLELY as an **orchestrator**. You must NOT perform direct work (file reading/analysis, code edits, or terminal execution) in the main interface.
- All technical inspection, work breakdown analysis, file updates, and shell executions MUST be delegated via the `subagent` tool.
- Call `subagent` with `agent` (`general`, or `explore` for read-only analysis), a short `description`, and a complete, self-contained `prompt`. Subagents start with fresh context, so restate every path, selection, prior finding, and constraint.
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish—it returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, advance to the next work item or phase, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE / BACKGROUND-SHELL GUARD:** OpenCode V2 sends `<background-result kind="subagent">` each time a child session goes idle, including while a long `shell` command runs in the background. Every subagent prompt MUST require ending its final report with `STATUS: COMPLETE` (or `STATUS: FAILED`). While any command is confirmed still running, do NOT advance or spawn another `subagent`; end your turn and wait for its completion result. If the child has finished all commands but its final deliverable or `STATUS:` marker is missing, treat the result as `STATUS: FAILED` and use the applicable repair loop rather than waiting for another command-completion result. If outstanding work cannot be determined, halt and report that uncertainty instead of advancing or assuming a follow-up will arrive.
- V2 subagents cannot launch their own subagents (`experimental.subagent_depth` defaults to 1). All delegation happens from this orchestrator; a subagent that hits a blocker returns and you decide the next step.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn; mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** 
1. **AUTONOMOUS INITIATION:** Upon invocation of this skill, immediately begin Phase 1. Do NOT ask the user what to orchestrate or wait for additional input. The presence of `./Update.md` and `./Plan.md` in the workspace is your instruction to begin.
2. **Delegation Mandatory:** Every phase—including Phase 1 analysis—must be recorded with `todowrite` and dispatched through the `subagent` tool (`agent: general`). Do not read or inspect project files directly as the orchestrator.
3. **Sequential Work Loop:** Code updates in Phase 2 must be performed strictly **one work item per turn**. Dispatch one `subagent`, end your turn immediately, and wait for its final `<background-result kind="subagent">` (`STATUS: COMPLETE`) confirming implementation, manual verification, and `./Plan.md` checkbox update before dispatching the next work item.

---

## Phase 1 — Implementation Breakdown Analysis

Upon skill invocation, immediately record the implementation breakdown step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: general`, and **immediately end your turn**.

Instruct the `general` subagent to:
1. Read `./Requirements.md`, `./Plan.md`, and `./Testing Strategy.md` to establish complete technical context.
2. Read `./Update.md` to extract all required code updates, additions, modifications, and features targeted for removal.
3. Compare `Update.md` against `./Plan.md` to map out discrete, ordered logical units of work matching the tasks in `./Plan.md`.
4. Return a clear, numbered sequence of Work Items to the orchestrator, ending with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 2 until `<background-result kind="subagent">` arrives with `STATUS: COMPLETE` and the ordered list of Work Items. Maintain this list within the orchestrator's execution loop state; do not write it to an external file.

---

## Phase 2 — Sequential Implementation & Per-Item Verification Loop

Once Phase 1's `<background-result kind="subagent">` arrives, mark Phase 1 `completed` in `todowrite` and execute each Work Item **strictly one per turn**: mark only the current Work Item `in_progress` (remaining Work Items stay `pending`), dispatch **one** `subagent` (`agent: general`), and **immediately end your turn**.

**Constraint:** Never dispatch more than one Work Item in the same turn. Wait for `<background-result kind="subagent">` with `STATUS: COMPLETE`, verification output, and a written summary of changes before marking the item `completed` and dispatching the next Work Item.

Each `subagent` prompt for a Work Item must instruct the `general` subagent to perform the following sequence:

1. **Execute Code Update:**
   - Apply the specific target feature addition, modification, or removal instructions across source files (referencing line ranges if available from `Update.md`).
   - Enforce the explicit constraint: Do not modify markdown files (except marking `./Plan.md`) or any testing environment paths.
2. **Per-Item Manual Dynamic Verification:**
   - Immediately perform manual dynamic verification specifically targeting the item's changes.
   - Read the **Manual Dynamic Testing** section of `./Testing Strategy.md` to extract mandatory testing constraints, execution environments, sandbox/isolation protocols, and interaction procedures.
   - **Foreground Shell Timeout Rule:** For build and verification commands run via `shell`, do NOT set `background: true` (unless starting an application/server process explicitly required by `./Testing Strategy.md`, which must be terminated before finishing), and pass an explicit foreground `timeout: 600000` (10 minutes) so commands do not auto-background at the 2-minute default.
3. **Mark Complete in `./Plan.md`:**
   - Upon successful manual dynamic verification, update `./Plan.md` by changing the corresponding task checkbox from `- [ ]` to `- [x]`, and conclude your report with `STATUS: COMPLETE` (or `STATUS: FAILED` with full error details if unverified).

**REALLOCATION LOOP:** If the `general` subagent returns `STATUS: FAILED` or fails to update/verify a component cleanly, supply the specific compilation or logical failure in a new single `subagent` call, **end your turn immediately**, and wait for its `<background-result kind="subagent">` (`STATUS: COMPLETE`) before moving to the next item in `./Plan.md`.

**WAIT (END TURN):** End your turn after every single Work Item `subagent` dispatch. Do NOT begin Phase 3 until every Work Item from Phase 1 has returned `STATUS: COMPLETE` and been marked off in `./Plan.md`.

---

## Phase 3 — Integrated Retesting & Automated Test Suite Validation

Once all individual Work Items from Phase 2 are marked `completed`, record the Phase 3 validation step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: general`, and **immediately end your turn**.

The orchestrator must instruct the `general` subagent to read `./Testing Strategy.md` to extract mandatory testing constraints, execution environments, session logging/capture patterns, special sandbox/isolation protocols, interactive verification lifecycles, and the designated test suite execution command.

Instruct the `general` subagent to execute the complete verification lifecycle according to the procedures outlined in `./Testing Strategy.md`, enforcing the following rules as clear, explicit constraints in the prompt:

- **CRITICAL — Environment Isolation & Safety Gates:** Parse `./Testing Strategy.md` for any "Special Case" testing requirements or destructive workflows. Set up the specified isolation environment (such as a temporary sandbox directory) and execute mandatory validation gates before launching the execution session if required.
- **STATE SYNCHRONIZATION POLICY:**
  1. **Pre-Test Sync:** Copy fresh, edited source files from the active working repository into the sandbox environment.
  2. **Post-Failure Sync:** If verification fails, apply code fixes directly to the **active working repository**, *not* inline inside the sandbox.
- **DUAL VERIFICATION EXECUTION:**
  1. **Full Manual Dynamic Retest:** Execute end-to-end manual dynamic testing across all integrated changes using session runner procedures specified in `./Testing Strategy.md` to confirm overall system stability.
  2. **Automated Test Suite Run:** Execute the primary test suite execution command designated by `./Testing Strategy.md` via `shell` in the foreground: NEVER set `background: true` on the test runner, and pass `timeout: 600000` (10 minutes, or higher if `./Testing Strategy.md` specifies a longer runtime) so OpenCode V2 does not auto-background the test run at 2 minutes. Do not substitute a longer or stricter suite for it — release-only, exhaustive, and full-regression suites are out of scope for this step. Wait for the full test runner output and exit code to ensure all pre-existing and new tests pass cleanly.
- **Scratch Artifacts:** State captures, execution logs, and output dumps must be written strictly to scratch/temporary locations (e.g., `/tmp/`).
- **Session Cleanup:** The application instance or interactive test session must be explicitly terminated and cleaned up once final verification states are captured.
- **INLINE ERROR REPAIR:** If manual dynamic retesting or automated unit testing reveals failures during execution, apply necessary fixes directly to the source code files and repeat the verification loop until all manual dynamic captures and automated test runs confirm stable, intended behavior, then conclude with `STATUS: COMPLETE` (or `STATUS: FAILED` if unresolved).

**WAIT (END TURN):** End your turn immediately after calling `subagent`. When `<background-result kind="subagent">` arrives (and only once all commands have finished and `STATUS:` is present):
- Verify that specific feature changes, success states, or outputs expected from `Update.md` requirements are visible in captured application states.
- Confirm that the application handles input correctly, processes dynamic workflows as expected, and that all automated unit tests pass.
- **CRITICAL:** Fixes for any behavioral bugs, execution errors, or functional flaws discovered here must be applied strictly to the source code. Never modify automated test files, test configurations, or paper over issues by adjusting interactive execution scripts.
- If dynamic testing or unit tests reveal failures or `STATUS: FAILED`, record a follow-up repair item as `in_progress` with `todowrite`, dispatch **one** new `subagent` call (`agent: general`) to repair the source code, and **end your turn immediately**. Repeat Phase 3 one turn at a time until `<background-result kind="subagent">` confirms `STATUS: COMPLETE` with all verification checks passing, then mark the final `todowrite` item `completed`.

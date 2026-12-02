---
name: sdlc-bug-create
description: Use this skill to triage, analyze, reproduce via manual terminal verification, and document new issues in the Bugs.md file.
---

# Skill Instructions

**Constraint:** Do not modify any source code files, test files, or configuration files. This is a documentation-only workflow. Only modify `./Bugs.md`. Use the `todowrite` tool (requires `experimental.todo: true`) to manage this triage iteration.

⚠️ **STRICT AGENT BOUNDARY & ORCHESTRATION RULES:**
- You are acting SOLELY as an **orchestrator**. You must NOT perform direct work (file edits, code analysis, or terminal execution) in the main interface.
- All technical inspection, file updates, and shell executions MUST be delegated via the `subagent` tool.
- Call `subagent` with `agent` (`general`, or `explore` for read-only analysis), a short `description`, and a complete, self-contained `prompt`. Subagents start with fresh context, so restate every path, selection, prior finding, and constraint.
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish—it returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, invoke `question` for the next phase, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE / BACKGROUND-SHELL GUARD:** OpenCode V2 sends `<background-result kind="subagent">` *each time* a child session goes idle—including if a long `shell` command exceeded the 120s default timeout and moved to the background while still running. Every subagent prompt MUST require ending its final report with `STATUS: COMPLETE`. When `<background-result kind="subagent">` arrives, inspect it: while a command is confirmed still running, **do NOT advance**—end your turn and wait for that command's completion result. If the child has finished all commands but its final deliverable or `STATUS: COMPLETE` marker is missing, treat the result as `STATUS: FAILED` and use the applicable recovery path rather than waiting for another command-completion result. If outstanding work cannot be determined, halt and report that uncertainty instead of advancing or assuming a follow-up will arrive.
- V2 subagents cannot launch their own subagents (`experimental.subagent_depth` defaults to 1). All delegation happens from this orchestrator; a subagent that hits a blocker returns and you decide the next step.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn; mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** Perform steps strictly in sequence across separate turns. Never spawn concurrent subagents. Pause and wait for explicit user approval via the `question` tool before finalizing and appending any bug entry to the filesystem.

---

## Phase 1 — Information Gathering & Intake

Use the `question` tool to prompt the user for a clear, concise description of the issue. Provide a short header such as `Bug report` and at least one choice (for example, `Describe the issue`); a free-form answer is always available.
*Optional:* Request the user to estimate severity, provide specific reproduction steps, or mention known environmental details if available.

---

## Phase 2 — Technical Analysis, Manual Verification & Drafting

Once intake details are received, record the combined analysis and manual verification step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: general` (interactive shell reproduction is required), and **immediately end your turn**.

> Read `./Requirements.md`, `./Plan.md`, `./Testing Strategy.md`, and the existing `./Bugs.md`.
> Parse the user's provided bug report:
> "[Insert User Bug Report Here]"
> 
> Execute manual dynamic verification to confirm and analyze the bug behavior before drafting the entry:
> 
> 1. **Dynamic Reproduction Session:** Read the 'Manual Dynamic Testing' section of `./Testing Strategy.md`. Formulate the appropriate application startup command, runtime configuration, and specific sequence of interactive user inputs needed to exercise and expose the reported bug.
> 2. **Run and Capture:** Launch the interactive execution session using the session management tool or runner specified in `./Testing Strategy.md`, send the keypresses/inputs to navigate to the faulty behavior, and capture the terminal state. Enforce the following execution rules strictly during reproduction:
>    - *CRITICAL — Environment Isolation & Safety Gates:* Parse `./Testing Strategy.md` for any "Special Case" testing requirements or destructive workflows. If triggered, set up the specified isolation environment (such as a temporary sandbox directory) and execute mandatory validation gates before launching the session.
>    - *STATE SYNCHRONIZATION POLICY:* Copy relevant application files from the active working repository into the sandbox environment before testing. Do not copy runtime configs or generated binaries back into the working repository.
>    - *Foreground Shell Timeout Rule:* Pass an explicit foreground `timeout: 600000` (10 minutes) on reproduction/verification `shell` commands so OpenCode V2 does not auto-background commands at the 2-minute default.
>    - *Scratch Artifact Pattern:* Write state captures or text dumps strictly to temporary locations (e.g., `/tmp/`). Never write to automated test directories or git history.
>    - *Session Cleanup:* Terminate and clean up the interactive session or background process once states are captured—no child processes may remain running when you conclude.
> 3. **Duplicate & Dependency Checks:** Check the 'Current Bug Reports' section of `./Bugs.md` to ensure the bug is not a duplicate. Cross-reference `./Requirements.md` and `./Plan.md` to identify dependencies and affected modules.
> 4. **Test Suitability:** Reference `./Testing Strategy.md` to determine if a new automated test case is required later to prevent this bug from reoccurring.
> 
> **CRITICAL:** Perform NO code changes, refactoring, or active bug fixes. Draft a structured entry for `./Bugs.md` containing: Clear Title, Severity/Priority, Dependencies, and the verified, precise workflow required to reproduce the bug based on your manual dynamic testing results. Return this draft to the orchestrator and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT invoke `question` for Phase 3 until Phase 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE` and the written draft.

---

## Phase 3 — User Verification

Once Phase 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, mark Phase 2 `completed` in `todowrite` and review the entry drafted by the `general` subagent. Use the `question` tool to present the draft directly to the user for structural review and validation (offer choices such as `Approve` and `Request changes`). 

**WAIT:** Do not proceed to Phase 4 until the user provides explicit approval. If the user requests alterations, re-run Phase 2 with their feedback (ending your turn and waiting for the updated `<background-result kind="subagent">`).

---

## Phase 4 — Document Finalization

Once approved by the user, record the write step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: general` (**embedding the exact approved bug entry in the prompt**), and **immediately end your turn**.

> Approved Bug Entry to Record:
> "[Insert Full Approved Bug Entry Here]"
> 
> Only modify `./Bugs.md` (do not modify source, test, or config files).
> Append the approved bug entry to the 'Current Bug Reports' section of `./Bugs.md`.
> Update the 'Project Roadmap' or status summary section within `./Bugs.md` to reflect the new tracked item.
> 
> Return a confirmation when `./Bugs.md` has been saved, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Only after Phase 4's `<background-result kind="subagent">` returns `STATUS: COMPLETE` should you mark Phase 4 `completed` in `todowrite` and inform the user that the bug has been tracked and is ready for the `sdlc-bug-fix` pipeline.

---
name: sdlc-commit
description: Use this skill to verify test health, manage git branching conventions, and commit code changes safely.
---

# Skill Instructions

**Constraint:** Do not bypass failing tests. Use the `todowrite` tool (requires `experimental.todo: true`) to manage commit lifecycle tracking.

⚠️ **STRICT AGENT BOUNDARY & ORCHESTRATION RULES:**
- You are acting SOLELY as an **orchestrator**. You must NOT perform direct work (file edits, code analysis, or terminal execution) in the main interface.
- All technical inspection, file updates, and shell executions MUST be delegated via the `subagent` tool.
- Call `subagent` with `agent` (`general`, or `explore` for read-only analysis), a short `description`, and a complete, self-contained `prompt`. Subagents start with fresh context, so restate every path, selection, prior finding, and constraint.
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish—it returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, advance to branch creation/staging, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE / BACKGROUND-SHELL GUARD:** OpenCode V2 sends `<background-result kind="subagent">` *each time* a child session goes idle—including if a long `shell` command exceeded the 120s default timeout and moved to the background while still running. Every subagent prompt MUST require ending its final report with an explicit `STATUS:` line. When `<background-result kind="subagent">` arrives, inspect it: while a command is confirmed still running, **do NOT advance or spawn another `subagent`**—end your turn and wait for that command's completion result. If the child has finished all commands but its final deliverable or `STATUS:` line is missing, treat the result as `STATUS: FAILED` and use the applicable recovery path rather than waiting for another command-completion result. If outstanding work cannot be determined, halt and report that uncertainty instead of advancing or assuming a follow-up will arrive.
- V2 subagents cannot launch their own subagents (`experimental.subagent_depth` defaults to 1). All delegation happens from this orchestrator; a subagent that hits a blocker returns and you decide the next step.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn; mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** Perform lifecycle steps strictly in sequence across separate turns—one `subagent` call per turn. If a preceding phase fails (e.g., test regressions or dirty validation issues), halt the pipeline immediately. Do not execute any subsequent git mutations or pushes.

---

## Phase 1 — Pre-Commit Testing Verification

Before attempting any version control actions, record the test verification step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: general`, and **immediately end your turn**.

> Read `./Testing Strategy.md` to extract the primary test suite execution command the document designates.
> Execute exactly that command via `shell` in the foreground: NEVER set `background: true`, and pass `timeout: 600000` (10 minutes, or higher if `./Testing Strategy.md` specifies a longer runtime) so OpenCode V2 does not auto-background the test run at the 2-minute default.
> Do not substitute a longer or stricter suite for it. If the document also defines release-only, exhaustive, or full-regression commands, they are out of scope for this step; do not run them.
> Wait for the complete test runner output and exit code before responding.
> 
> **CRITICAL:** If all tests pass cleanly, return the test summary ending with `STATUS: COMPLETE — ALL TESTS PASSED`. If any tests fail, report the failures immediately and end with `STATUS: FAILED — ABORT` (do not perform any git actions).

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 2 until Phase 1's `<background-result kind="subagent">` arrives and explicitly contains `STATUS: COMPLETE — ALL TESTS PASSED`. If it returns `STATUS: FAILED — ABORT`, halt the skill immediately and report the failing tests to the user.

---

## Phase 2 — Branch Management Analysis

Once Phase 1's `<background-result kind="subagent">` confirms `STATUS: COMPLETE — ALL TESTS PASSED`, mark Phase 1 `completed` and Phase 2 `in_progress` in `todowrite`. Call the `subagent` tool with `agent: general` and **immediately end your turn**.

> Read the current version number from `./Plan.md`.
> Inspect the current local repository git state.
> 1. Resolve the repository's default branch name with git. Never assume it is `main`:
>    - Prefer `git symbolic-ref --short refs/remotes/origin/HEAD` and strip the leading `origin/`.
>    - If unset, use `git ls-remote --symref origin HEAD` and parse the `ref: refs/heads/<name>` line. This requires network access, so tolerate failure.
>    - If git cannot resolve it (no remote configured, detached state, offline, etc.), fall back to `main` and state explicitly in your summary that the fallback was used.
>    - Record the resolved name as `<default-branch>` and use it in the steps below.
> 2. Identify the current active branch name.
> 3. If the current branch is the default branch (`<default-branch>`):
>    - Execute `git diff HEAD -- Bugs.md` (or check uncommitted/staged diffs for `Bugs.md`).
>    - Determine the branch type prefix: select `bugfix/` if `Bugs.md` has been modified and any bug entry was marked as completed (e.g., status updated to `RESOLVED`). Otherwise, select `feature/`.
>    - Construct a new branch using the exact format: `[feature/bugfix]/[Extracted-Version]-[short-description]` (e.g., `bugfix/v1.0.7-fix-install-titles` or `feature/v1.0.7-user-confirmation-flows`).
>    - Create and switch to this new branch.
> 4. If the repository is already checked out to a feature or bugfix branch (any branch other than `<default-branch>`), continue using that active branch without creating a new one.
> 
> Return the final confirmed branch name and the resolved `<default-branch>` back to the orchestrator, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 3 until Phase 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, the confirmed active branch name, and `<default-branch>`.

---

## Phase 3 — Stage, Document, and Commit

Once Phase 2's `<background-result kind="subagent">` confirms `STATUS: COMPLETE`, mark Phase 2 `completed` and Phase 3 `in_progress` in `todowrite`. Call the `subagent` tool with `agent: general` (**passing the confirmed active branch name and `<default-branch>`**), and **immediately end your turn**.

> Confirmed Active Branch: `[Insert Active Branch Name]` (Resolved default branch: `[Insert <default-branch>]`)
> 
> 1. Verify `git branch --show-current` matches the confirmed active branch (and is not `<default-branch>`), check `git status`, and scan for untracked artifacts using `git ls-files --others --exclude-standard` to ensure all relevant files are captured.
> 2. Ingest the modifications made to the codebase and auto-generate a git commit message.
> 
> **COMMIT MESSAGE CONSTRAINT:** The commit subject (first line) must be concise (maximum 72 characters) suitable for use as a Pull Request title. Optionally, include a brief body description below a blank line for necessary context. Avoid long lists or multi-paragraph blocks.
> 
> 3. Stage the files, execute the git commit, and push the active branch to the remote repository (`git push -u origin <active-branch>`).
>    **Note:** V2 may return an `ask` permission prompt for `git push`. Surface it to the user and wait rather than retrying or working around it.
> 
> Return a final success confirmation including the commit message and targeted push URL, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Only after Phase 3's `<background-result kind="subagent">` returns `STATUS: COMPLETE` should you mark Phase 3 `completed` in `todowrite` and report the commit and push details to the user.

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
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish. It returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, advance to branch creation/staging, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE / BACKGROUND-SHELL GUARD:** OpenCode V2 sends `<background-result kind="subagent">` *each time* a child session goes idle, including if a long `shell` command exceeded the 120s default timeout and moved to the background while still running. Every subagent prompt MUST require ending its final report with an explicit `STATUS:` line. When `<background-result kind="subagent">` arrives, inspect it: while a command is confirmed still running, **do NOT advance or spawn another `subagent`**. End your turn and wait for that command's completion result. If the child has finished all commands but its final deliverable or `STATUS:` line is missing, treat the result as `STATUS: FAILED` and use the applicable recovery path rather than waiting for another command-completion result. If outstanding work cannot be determined, halt and report that uncertainty instead of advancing or assuming a follow-up will arrive.
- **SUBAGENT DELEGATION:** All delegation for this skill must originate from the orchestrator, regardless of the configured `experimental.subagent_depth`. Subagents must not spawn additional subagents while executing this skill. If a subagent encounters a blocker, it must return the blocker to the orchestrator for resolution.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn; mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** Perform lifecycle steps strictly in sequence across separate turns, with one `subagent` call per turn. If a preceding phase fails (e.g., test regressions or dirty validation issues), halt the pipeline immediately. Do not execute any subsequent git mutations or pushes.

**GIT PUSH POLICY:**
- Only branches beginning with `feature/` or `bugfix/` are eligible for automatic pushing.
- Always specify the remote and exact branch name when pushing.
- Never push directly to the repository's default branch.
- Never use force-push options.
- Never use alternative Git syntax to bypass OpenCode permission restrictions.
- If a push is denied or unexpectedly requires approval, stop and report the issue. Do not retry using a different command format.
- OpenCode permissions are an additional safeguard, not a replacement for the branch validation required by this skill.

---

## Phase 1 — Pre-Commit Testing Verification

Before attempting any version control actions, record the test verification step as `in_progress` with `todowrite`, call the `subagent` tool with `agent: general`, and **immediately end your turn**.

> Read `./Testing Strategy.md` to extract the primary test suite execution command the document designates.
>
> Execute exactly that command via `shell` in the foreground: NEVER set `background: true`, and pass `timeout: 600000` (10 minutes, or higher if `./Testing Strategy.md` specifies a longer runtime) so OpenCode V2 does not auto-background the test run at the 2-minute default.
>
> Do not substitute a longer or stricter suite for it. If the document also defines release-only, exhaustive, or full-regression commands, they are out of scope for this step; do not run them.
>
> Wait for the complete test runner output and exit code before responding.
>
> **CRITICAL:** If all tests pass cleanly, return the test summary ending with `STATUS: COMPLETE — ALL TESTS PASSED`. If any tests fail, report the failures immediately and end with `STATUS: FAILED — ABORT` (do not perform any git actions).

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 2 until Phase 1's `<background-result kind="subagent">` arrives and explicitly contains `STATUS: COMPLETE — ALL TESTS PASSED`. If it returns `STATUS: FAILED — ABORT`, halt the skill immediately and report the failing tests to the user.

---

## Phase 2 — Branch Management Analysis

Once Phase 1's `<background-result kind="subagent">` confirms `STATUS: COMPLETE — ALL TESTS PASSED`, mark Phase 1 `completed` and Phase 2 `in_progress` in `todowrite`. Call the `subagent` tool with `agent: general` and **immediately end your turn**.

> Read the current version number from `./Plan.md`.
>
> Inspect the current local repository git state.
>
> ### 1. Resolve the default branch
>
> Resolve the repository's default branch name with Git. Never assume it is `main`:
>
> - Prefer `git symbolic-ref --short refs/remotes/origin/HEAD` and strip the leading `origin/`.
> - If unset, use `git ls-remote --symref origin HEAD` and parse the `ref: refs/heads/<name>` line. This requires network access, so tolerate failure.
> - If Git cannot resolve it (no remote configured, detached state, offline, etc.), fall back to `main` and state explicitly in your summary that the fallback was used.
> - Record the resolved name as `<default-branch>` and use it in the steps below.
>
> ### 2. Identify the active branch
>
> Identify the current active branch using `git branch --show-current`.
>
> If the repository is in a detached HEAD state, return `STATUS: FAILED — ABORT`.
>
> ### 3. Create a branch when necessary
>
> If the current branch is the default branch (`<default-branch>`):
>
> - Execute `git diff HEAD -- Bugs.md` (or check uncommitted/staged diffs for `Bugs.md`).
> - Determine the branch type prefix:
>   - Select `bugfix/` if `Bugs.md` has been modified and any bug entry was marked as completed (e.g., status updated to `RESOLVED`).
>   - Otherwise, select `feature/`.
> - Construct a new branch using the exact format:
>   `[feature/bugfix]/[Extracted-Version]-[short-description]`
>
> Examples:
>
> - `bugfix/v1.0.7-fix-install-titles`
> - `feature/v1.0.7-user-confirmation-flows`
>
> Create and switch to this new branch.
>
> If the repository is already checked out to a non-default branch, continue using that active branch without creating a new one, subject to the validation below.
>
> ### 4. Validate the branch
>
> Before reporting success:
>
> - Confirm the active branch is not `<default-branch>`.
> - Confirm the active branch begins with exactly `feature/` or `bugfix/`.
> - Confirm the branch name contains a nonempty suffix after the prefix.
> - Confirm the repository is not in a detached HEAD state.
>
> If any validation fails, do not proceed to staging, committing, or pushing.
>
> Do not automatically rename an existing branch that fails validation. Report the issue to the orchestrator and return `STATUS: FAILED — ABORT`.
>
> ### 5. Return the result
>
> Return:
>
> - The resolved `<default-branch>`.
> - The confirmed active branch name.
> - Whether the branch was newly created or already existed.
> - Confirmation that the branch passed the `feature/` or `bugfix/` validation.
>
> Conclude with `STATUS: COMPLETE` only when all required checks pass.

**WAIT (END TURN):** End your response immediately after calling `subagent`. Do NOT proceed to Phase 3 until Phase 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, the confirmed active branch name, and `<default-branch>`.

If Phase 2 returns `STATUS: FAILED — ABORT`, halt the skill and report the reason to the user.

---

## Phase 3 — Stage, Document, Commit, and Push

Once Phase 2's `<background-result kind="subagent">` confirms `STATUS: COMPLETE`, mark Phase 2 `completed` and Phase 3 `in_progress` in `todowrite`.

Call the `subagent` tool with `agent: general`, passing the confirmed active branch name and `<default-branch>`, and **immediately end your turn**.

> Confirmed Active Branch: `[Insert Active Branch Name]`
>
> Resolved Default Branch: `[Insert Default Branch Name]`
>
> ### 1. Verify repository state
>
> Execute `git branch --show-current`.
>
> Confirm:
>
> - The current branch matches the confirmed active branch from Phase 2.
> - The current branch is not `<default-branch>`.
> - The current branch begins with `feature/` or `bugfix/`.
> - The branch has a nonempty suffix after its prefix.
>
> If any condition fails, stop immediately and return `STATUS: FAILED — ABORT`.
>
> Check `git status`.
>
> Scan for untracked artifacts using:
>
> `git ls-files --others --exclude-standard`
>
> Review the changes and ensure all relevant files are captured.
>
> Do not stage unrelated files, generated artifacts, secrets, or credentials.
>
> ### 2. Generate the commit message
>
> Ingest the modifications made to the codebase and generate an appropriate Git commit message.
>
> **COMMIT MESSAGE CONSTRAINT:**
>
> - The commit subject must be concise, with a maximum of 72 characters.
> - The subject should be suitable for use as a Pull Request title.
> - Optionally include a brief body below a blank line when additional context is necessary.
> - Avoid long lists or multi-paragraph commit messages.
>
> ### 3. Stage and commit
>
> Stage the relevant files and execute the Git commit.
>
> If staging or committing fails, stop immediately and return `STATUS: FAILED — ABORT`.
>
> Do not attempt a push until the commit succeeds.
>
> ### 4. Push the confirmed branch
>
> Immediately before pushing, execute `git branch --show-current` again.
>
> Verify that the active branch still matches the branch confirmed in Phase 2.
>
> Verify that the branch still begins with `feature/` or `bugfix/` and is not `<default-branch>`.
>
> Push using the explicit command:
>
> `git push origin <active-branch>`
>
> Replace `<active-branch>` with the exact, previously validated branch name.
>
> Examples:
>
> - `git push origin feature/v1.0.7-user-confirmation-flows`
> - `git push origin bugfix/v1.0.7-fix-install-titles`
>
> **PUSH RESTRICTIONS:**
>
> - Do not use a plain `git push`.
> - Do not use `git push -u` or `git push --set-upstream` as the default command.
> - Do not push to `main`, `develop`, or `<default-branch>`.
> - Do not use `--force`, `--force-with-lease`, `-f`, or any other force-push mechanism.
> - Do not use alternative refspecs, aliases, or command arrangements to bypass permission restrictions.
> - Do not retry with a different push syntax if OpenCode denies the operation.
>
> The explicit command is required because the OpenCode permission configuration automatically allows:
>
> - `git push origin feature/*`
> - `git push origin bugfix/*`
>
> Other push commands may require approval.
>
> **PERMISSION HANDLING:**
>
> If OpenCode unexpectedly requests approval, surface the request to the user and wait for their decision.
>
> Do not automatically retry, modify permissions, or use a different command to avoid the approval prompt.
>
> If approval is denied, stop and return `STATUS: FAILED — ABORT`.
>
> If the push fails for any reason, report the actual failure. Do not claim the branch was pushed successfully.
>
> ### 5. Return the final result
>
> Return:
>
> - The confirmed branch name.
> - The commit message.
> - The commit hash.
> - The push destination.
> - The push result.
> - The targeted push URL, if available.
>
> Conclude with `STATUS: COMPLETE` only after the push succeeds.
>
> If the commit succeeded but the push failed, explicitly distinguish the successful local commit from the failed push and return `STATUS: FAILED — ABORT`.

**WAIT (END TURN):** End your response immediately after calling `subagent`.

Only after Phase 3's `<background-result kind="subagent">` returns `STATUS: COMPLETE` should you mark Phase 3 `completed` in `todowrite` and report the commit and push details to the user.

If Phase 3 fails, leave it incomplete and report the failure without attempting further Git operations.

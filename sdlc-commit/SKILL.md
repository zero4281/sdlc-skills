---
name: sdlc-commit
description: verify project-defined pre-commit tests, safely select a feature or bugfix branch, stage relevant changes, commit, and publish the validated branch. Use when asked to commit and push completed project work.
---

# Skill Instructions

**Purpose:** Commit and publish verified changes without bypassing tests, protected branches, user changes, or OpenCode permissions. Preserve the existing three-phase lifecycle: (1) pre-commit testing, (2) branch management, (3) stage, commit, and push.

## Shared orchestration and safety contract

- **Orchestrator boundary:** The primary agent coordinates only. Delegate repository inspection, test execution, and Git operations through `subagent` (`explore` for read-only investigation; `general` for authorized execution). Use `todowrite` for tracking, never for dispatch. If `todowrite` is unavailable, track progress in the conversation. Keep at most one dependent top-level phase in progress.
- **Subagent results:** Provide each child a self-contained prompt with resolved paths, prior findings, permitted actions, restrictions, and expected outputs. Require `STATUS: COMPLETE`, `STATUS: BLOCKED`, or `STATUS: FAILED` with command outcomes, evidence, current branch, files affected, and remaining issues. Do not advance on a dispatch acknowledgement, idle event, incomplete output, or running command. Follow the actual OpenCode 2.7.0 completion mechanism rather than hardcoding session-ID or turn-boundary assumptions.
- **Optional nested delegation:** A `general` subagent may delegate bounded read-only investigation to `explore` if useful and permitted by the configured depth (target 2). Do not nest Git mutations or parallelize dependent phases. The parent remains responsible for verifying all child results and enforcing restrictions.
- **Documentation resolution:** Read applicable `AGENTS.md` instructions first for document paths, branching conventions, protected branches, and approval rules. Otherwise look for `Testing Strategy.md` and `Plan.md` using conventional names, then inspect equivalent documents. Validate that each selected file serves the intended purpose. If a required command, branch convention, or authority is missing or contradictory, return `STATUS: BLOCKED` rather than inventing it. Use project-defined test commands, environments, and timeouts; never hardcode a framework.
- **Permissions:** The skill's checks supplement, not replace, OpenCode permission enforcement and server-side Git hosting protections. Never change permissions, rewrite commands, use aliases, or switch refspecs to evade a denial. If approval is requested, wait for the user's decision. Do not silently retry a denied action.
- **Failure discipline:** If a prerequisite fails, stop before subsequent Git mutations. Diagnose outputs before any retry; do not repeat the identical failed command blindly. For repairable failures, allow at most three unsuccessful targeted correction attempts per work item across subagents, then stop and ask for explicit authorization. Never repair failing application tests by weakening tests or altering unrelated source code within this commit skill.
- **No direct protected publication:** Never push to `main`, `develop`, the resolved default branch, or any additional project-protected branch. Never use force push, `--force-with-lease`, `-f`, mirror, deletion, or alternative refspec syntax to circumvent the restriction. Only ordinary `feature/*` and `bugfix/*` branches qualify for automatic publication; all other destinations require approval and may still be prohibited by project policy.

## Phase 1: Pre-commit verification

1. Record the verification phase as `in_progress`. Delegate to `general` and await its verified result.
2. Resolve the project's testing strategy and extract the **primary pre-commit test suite command** and required environment/safety gates. Do not substitute a release-only, exhaustive, or full-regression suite unless explicitly required by the project strategy.
3. Run the designated command with an appropriate finite timeout (OpenCode 2.7.0 defaults Code Mode shell calls to ten minutes; use a documented longer timeout if necessary). Wait for full output and exit status; do not treat a background job as passed.
4. Return the exact command, exit status, and concise pass/fail summary. If tests fail, return `STATUS: FAILED` and abort before branch creation, staging, committing, or pushing. If the testing strategy is missing or ambiguous, return `STATUS: BLOCKED`.
5. Advance only when required pre-commit verification is confirmed passing.

## Phase 2: Branch management and validation

1. Mark Phase 1 complete and Phase 2 in progress. Delegate branch assessment and any authorized branch creation to `general`; await its verified result.
2. Determine the repository's default branch without assuming `main`:
   - Prefer `git symbolic-ref --short refs/remotes/origin/HEAD`, removing `origin/`.
   - If unavailable, try `git ls-remote --symref origin HEAD` and parse `ref: refs/heads/<name>`; tolerate network failure.
   - If still unavailable, use `main` only as an explicitly disclosed fallback. Regardless of discovery, always protect both `main` and `develop`.
3. Determine the current branch using `git branch --show-current`. A detached HEAD is a blocker; do not create a commit in that state.
4. Read project branch conventions from `AGENTS.md` if present. When none are defined, use the existing fallback `feature/<version>-<short-description>` or `bugfix/<version>-<short-description>`; derive the version from the resolved plan only if available. If no version is available, use a descriptive suffix without inventing a version.
5. If currently on the default or another protected branch, **create and switch to a permitted feature/bugfix branch before committing**. Inspect staged and unstaged changes to the resolved bug tracker: choose `bugfix/` when a bug was marked resolved; otherwise use `feature/`, unless the project explicitly specifies a different classification. Preserve all existing worktree changes. If branch creation would violate a project convention or needs approval, stop for clarification.
6. If already on a permitted `feature/*` or `bugfix/*` branch, keep it. Do not automatically rename an existing invalid branch.
7. Validate the final branch: nonempty suffix; not detached; not `main`, `develop`, resolved default, or another protected branch; consistent with project conventions. Return the branch, default branch, whether it was newly created, and `STATUS: COMPLETE`. Otherwise return `BLOCKED` or `FAILED` and do not advance.

## Phase 3: Stage, commit, and push

Delegate to `general` with the exact Phase 2 branch and default-branch findings. Require the following ordered actions and a verified final report.

### 3.1 Revalidate state and scope

1. Run `git branch --show-current` again and verify it matches the Phase 2 branch and remains permitted.
2. Inspect `git status`, staged/unstaged diffs, and `git ls-files --others --exclude-standard`.
3. Select only task-related changes. Do not stage unrelated files, generated artifacts, secrets, credentials, or environment files. Respect pre-existing staged changes: do not silently include, unstage, or overwrite unrelated user work. Return `STATUS: BLOCKED` if the intended scope cannot be distinguished safely.
4. Stage explicit selected paths rather than indiscriminately staging the entire repository. Review the resulting staged diff and verify that it contains only authorized changes.

### 3.2 Commit

1. Derive a commit message from the actual staged changes. The subject must be at most **72 characters** and suitable for a pull-request title. Add a short body only if useful.
2. Create the local commit only after Phase 1 passed and the staged diff was reviewed.
3. If staging or committing fails, stop. Report the exact error and do not push.
4. Capture the commit hash and message. A successful local commit must be reported separately from remote publication.

### 3.3 Validate publication destination

1. Recheck the current branch immediately before publication.
2. Verify `origin` is the intended remote and the destination is **exactly the same named branch** under `refs/heads/feature/*` or `refs/heads/bugfix/*`. Reject refspecs with `:`, leading `+`, wildcard mappings, tags, mirror, deletion, or force options. Check project-specific protected branches too.
3. Inspect configured push behavior (including `remote.origin.push` and `remote.pushDefault` when relevant). Do not rely on implicit refspecs or `push.default` for publication.
4. Push with the explicit, validated command `git push -u origin <validated-branch>`. Never use plain `git push`, a different destination, or an alternative command form to bypass permission restrictions.
5. If OpenCode asks for approval, wait. If denied, stop. If the push fails, report the failure without retrying via alternate syntax. If approved and successful, capture the destination and push result.

### 3.4 Final report

Return:
- Validated branch and resolved default branch (including fallback, if used).
- Verification command and result.
- Files committed, commit subject, and commit hash.
- Exact remote destination and push result.
- Push URL if reliably available; do not invent one.
- `STATUS: COMPLETE` only when both commit and push succeed.
- `STATUS: FAILED` or `STATUS: BLOCKED` with diagnostics if publication did not complete, explicitly stating whether the local commit succeeded.

**Final gate:** Mark Phase 3 complete only after the final report verifies successful publication. Otherwise leave the phase incomplete and report the partial outcome. Do not perform additional Git mutations without a new authorized step.

## Example

For a repository on `main` with a resolved bug and version `v1.0.7`, after the documented primary tests pass, create `bugfix/v1.0.7-fix-install-titles`, stage only the relevant files, commit, and push that exact branch to `origin`. A push to `main` or `develop`, including via a feature-to-main refspec, must be rejected.

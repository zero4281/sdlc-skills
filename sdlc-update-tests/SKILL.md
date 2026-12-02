---
name: sdlc-update-tests
description: Use this skill to review and update the test suite after code changes.
---

# Skill Instructions

**Constraint:** Do not modify any core source files. Only modify files located within the test directories defined in `./Testing Strategy.md` (and `./Testing Strategy.md` itself in Phase 4). Use the `todowrite` tool (requires `experimental.todo: true`) to track all execution items.

⚠️ **STRICT AGENT BOUNDARY & ORCHESTRATION RULES:**
- You are acting SOLELY as an **orchestrator**. You must NOT perform direct work (file edits, code analysis, or terminal execution) in the main interface.
- All technical inspection, file updates, and shell executions MUST be delegated via the `subagent` tool.
- Call `subagent` with `agent` (`general`, or `explore` for read-only analysis), a short `description`, and a complete, self-contained `prompt`. Subagents start with fresh context, so restate every path, selection, prior finding, and constraint.
- **HOW `subagent` WORKS IN OPENCODE V2 (NON-BLOCKING):** Calling `subagent` does **not** wait for the child to finish—it returns immediately with only a `sessionID`. The child's actual output arrives **only after you end your response turn**, delivered as a `<background-result kind="subagent">` message in a later turn.
- **HARD ONE-`subagent`-PER-TURN RULE (OVERRIDES PARALLEL TOOL CALLING):** Invoke `subagent` **at most ONCE per assistant turn**. Immediately after calling `subagent`, **STOP and END YOUR RESPONSE TURN** (output at most a brief one-line status note and make zero additional tool calls). Do **NOT** call another `subagent`, advance to the next item or phase, load another skill, or mark the item `completed` until the `<background-result kind="subagent">` message arrives.
- **PREMATURE-IDLE / BACKGROUND-SHELL GUARD:** OpenCode V2 sends `<background-result kind="subagent">` *each time* a child session goes idle—including if a long `shell` command exceeded the 120s default timeout and moved to the background while still running. Every subagent prompt MUST require ending its final report with `STATUS: COMPLETE` (or `STATUS: BLOCKED`). When `<background-result kind="subagent">` arrives, inspect it: while a command is confirmed still running, **do NOT advance or spawn another `subagent`**—end your turn and wait for that command's completion result. If the child has finished all commands but its final deliverable or `STATUS:` marker is missing, treat the result as `STATUS: FAILED` and use the applicable recovery path rather than waiting for another command-completion result. If outstanding work cannot be determined, halt and report that uncertainty instead of advancing or assuming a follow-up will arrive.
- V2 subagents cannot launch their own subagents (`experimental.subagent_depth` defaults to 1). All delegation happens from this orchestrator; a subagent that hits a blocker returns and you decide the next step.
- **`todowrite` TURN DISCIPLINE:** `todowrite` is progress tracking only (requires `experimental.todo: true`); it does not dispatch work. Keep at most **one** item `in_progress` at any time. Never mark the newly dispatched item `completed` in its dispatch turn (receiving a `sessionID` only means work started); mark it `completed` only after its verified final `<background-result kind="subagent">` arrives. You may complete a verified predecessor before dispatching the next item in the same result-handling turn.

**EXECUTION POLICY:** Perform workflow steps strictly in sequence—one `subagent` dispatch per turn, followed immediately by ending your turn to await `<background-result kind="subagent">`. Never spawn concurrent subagents.

---

## Phase 1 — Analyze

**Constraint:** Execute Items 1, 2, and 3 across **three separate, sequential turns**. Do NOT dispatch more than one `subagent` in the same turn. Each subsequent item depends on the prior item's returned summary and must incorporate it into its delegation prompt. You must NOT read project files yourself—delegate every step via `subagent`.

Include the following shared context and execution rules in every Phase 1 delegation prompt:

- Read `./Testing Strategy.md` to locate the designated testing folders, testing principles, consolidation/workflow rules, and execution commands.
- Extract the **primary test suite execution command**, the **full/comprehensive test suite execution command** (if defined), and any **targeted single-file runner commands** defined near the top of `./Testing Strategy.md` (or in its validation commands section). ALWAYS run tests using these designated commands. **DO NOT run tests or execute code using ad-hoc inline snippets (such as `python -c '[code]'`).**
- **Foreground Shell Timeout Rule:** If executing any verification script via `shell`, NEVER set `background: true`, and always pass an explicit foreground `timeout: 600000` (10 minutes) so OpenCode V2 does not auto-background the command at the 2-minute default. Wait for full command output before finishing.
- Do not modify any files during Phase 1 analysis.
- Read `./Requirements.md` and **specifically Section 3 (Testing & Verification Status) of `./Plan.md`** before starting. Do not review core implementation tasks outside of this section.
- Return a written summary of findings, including a list of specific fixes and consolidations needed, and conclude your final message with `STATUS: COMPLETE`.

### Item 1 — Coverage Gaps & Workflow Mapping

Record Item 1 as `in_progress` with `todowrite` (Items 2 and 3 may be listed as `pending`, with **only** Item 1 `in_progress`), dispatch **only** Item 1 via `subagent` (`agent: general`), and **immediately end your turn**:

> Read `./Testing Strategy.md`. Locate the designated testing folders and the canonical workflow descriptions. Compare behaviors specified in `./Requirements.md`, Section 3 of `./Plan.md`, and the behavioral/coverage sections of `./Testing Strategy.md` against the existing test files.
> 
> For each specified behavior with missing coverage, classify how it should be addressed while maintaining the anti-redundancy and workflow-consolidation guidelines in `./Testing Strategy.md`:
> 1. **Extend Existing Workflow Test (Preferred Default):** Identify the specific existing test in the matching test file whose workflow already exercises the relevant screen, lifecycle, or request flow, and specify the exact assertions to fold into that test.
> 2. **Create New Workflow Test (Only When Distinct):** Propose a new test method/block *only* when the behavior represents a genuinely distinct workflow or isolated edge case that cannot be combined into an existing test without breaking determinism. Note how the new test should be recorded in the canonical test list in `./Testing Strategy.md`.
> 
> **Configuration Testing Rule:** Configurable settings must never be tested by checking default values on the homepage/frontend alone; they must be tested in a workflow that sets custom values on the settings page, saves, and verifies those values on the target page (per `./Testing Strategy.md`).
> 
> New or extended tests must stay within the existing file that matches their coverage area — do not create new test files unless explicitly required by `./Testing Strategy.md`. Return a written summary listing each gap, the target file and existing test to extend (or new workflow test to add), and any updates needed for the test list in `./Testing Strategy.md`. Conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent` for Item 1. Do NOT dispatch Item 2 until Item 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`.

### Item 2 — Stale, Redundant & Excess Tests (Test Count & Execution Time Optimization)

Once Item 1's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, update `todowrite` to mark Item 1 `completed` and Item 2 `in_progress`. Dispatch **only** Item 2 via `subagent` (`agent: general`), **embedding Item 1's coverage/extension summary into the prompt** so Item 2's consolidation and removal proposals align with (and never conflict with) the tests Item 1 plans to extend, then **immediately end your turn**:

> Review the Item 1 coverage and workflow-extension plan provided below so your consolidation/removal proposals align with it without conflict:
> "[Insert Item 1 Summary Here]"
> 
> Scan the existing tests within the designated test directories with a strict focus on **aggressively reducing test count and execution time** (especially for End-to-End [E2E] / UI / browser test suites where setup, navigation, and teardown overhead is high) against `./Requirements.md`, current source code, and the consolidation guidelines in `./Testing Strategy.md`:
> 1. **Stale Tests:** Identify tests that no longer match the current source code or requirements (e.g., outdated selectors, return values, removed methods, changed geometry, or superseded behavior).
> 2. **Redundant, Fragmented & Slow Tests:** Identify tests that violate the consolidation guidelines or bloat execution time in `./Testing Strategy.md`, including:
>    - Separate single-property, single-field, or granular micro-tests that repeat the same setup, login, form save, or HTTP request and should be merged into unified multi-step workflow tests.
>    - Overlapping test cases across suites that verify the same functional behaviors.
>    - Tests that check hard-coded default values on the homepage/frontend when they should be setting custom values in the settings page and testing for those values.
>    - Tests that misuse client-side config overrides as a substitute for real settings persistence, or duplicate coverage already provided by another test in the suite.
> 
> Return a written summary listing each stale, redundant, or fragmented test group, proposed test consolidations or removals to shrink the test suite and execution time, and the specific update needed. Conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent` for Item 2. Do NOT dispatch Item 3 until Item 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`.

### Item 3 — Mocking Compliance

Once Item 2's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`, update `todowrite` to mark Item 2 `completed` and Item 3 `in_progress`. Dispatch **only** Item 3 via `subagent` (`agent: general`), **passing the planned target-file changes from Items 1 and 2**, then **immediately end your turn**:

> Context from Items 1 and 2 (planned workflow extensions, consolidations, and target test files):
> "[Insert Combined Target Files & Planned Changes Summary Here]"
> 
> Read `./Testing Strategy.md` to check if a mock verification script path is defined in the configuration parameters. If a verification script is specified and exists on disk, run it via `shell` using the environment's appropriate interpreter (foreground only — NEVER set `background: true`, and pass `timeout: 600000`). Otherwise, manually scan the test directory files to ensure mocking, route-interception, and config-override patterns match the compliance and intercept rules defined in `./Testing Strategy.md`, paying special attention to the files targeted in Items 1 and 2. Note any violations. Return a written summary listing any violations found, and conclude with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your response immediately after calling `subagent` for Item 3. Do NOT begin Phase 2 or create Phase 2 work items until Item 3's `<background-result kind="subagent">` arrives with `STATUS: COMPLETE`.

---

## Phase 2 — Fix, Consolidate & Verify

Once all three Phase 1 `<background-result kind="subagent">` summaries have returned with `STATUS: COMPLETE` (and Item 3 is marked `completed` in `todowrite`), group the combined findings **by target test file / workflow** so related additions, updates, consolidations, and mock-compliance fixes in the same file are executed together cleanly.

**Constraint:** Execute **strictly one target test-file/workflow group per turn**. Mark only the current group `in_progress` in `todowrite` (remaining groups stay `pending`), dispatch **one** `subagent` (`agent: general`), and **immediately end your turn**. Wait for its verified `<background-result kind="subagent">` before moving to the next group.

Each delegation prompt must include:

- The specific test file and the exact workflow test(s) to extend, consolidate, modify, or remove (from the Phase 1 analysis summaries), prioritizing aggressive consolidation of micro-tests into unified multi-step workflows to reduce overall test count and test suite execution time.
- The constraint: only modify files inside the project's designated test directories, and adhere strictly to the workflow-consolidation and settings-to-frontend rules in `./Testing Strategy.md`.
- **Test Command Rule:** Read the targeted single-file test runner command matching the modified test file's suite/directory (or the primary test runner command if no single-file runner is specified) in `./Testing Strategy.md` and run it against the modified test file to verify the change. **DO NOT use ad-hoc inline snippets (such as `python -c`).**
- **Foreground Shell Timeout Rule (CRITICAL):** When running the test file via `shell`, NEVER pass `background: true`. Always pass an explicit foreground `timeout: 600000` (10 minutes, or `timeout: 1200000` [20 minutes] for slow E2E/browser suites) so OpenCode V2 does not auto-background the test run after 2 minutes. Do not conclude your work while any test command is still running.
- **Iterative Verification:** After applying the changes, run the relevant test file command to verify that the consolidated/updated workflow passes cleanly. Continue adjusting the test until it passes, then conclude your summary with `STATUS: COMPLETE`.
- **Unresolvable Blockers & Bug Filing:** If a test fails due to a bug or limitation in core source code (which cannot be modified per constraints):
  1. Stop attempting to modify the test file.
  2. Gather the exact core code failure details, including steps to reproduce, expected vs. actual behavior, and affected source files.
  3. Formulate a structured bug summary and conclude with `STATUS: BLOCKED` so the orchestrator can load the `sdlc-bug-create` skill to log the issue into `./Bugs.md`. Do not attempt to load the skill or launch agents yourself (`subagent_depth` defaults to 1).

If a Phase 2 `subagent` returns `STATUS: BLOCKED`, load and complete the `sdlc-bug-create` workflow sequentially (one turn/step at a time) before dispatching the next Phase 2 group.

**WAIT (END TURN):** End your turn after every single Phase 2 `subagent` dispatch. Do NOT begin Phase 3 until every Phase 2 group has returned a final `<background-result kind="subagent">` with `STATUS: COMPLETE` (or `STATUS: BLOCKED` with its bug report filed in `./Bugs.md`).

---

## Phase 3 — Verify & Retest

**Constraint:** The orchestrator must not run test execution commands directly. Dispatch one `general` subagent per turn and end your turn immediately after each call to await its final `<background-result kind="subagent">`.

1. **Initial Verification Run:**
   Record the primary verification item as `in_progress` with `todowrite`, dispatch **one** `subagent` (`agent: general`), and **immediately end your turn**:
   
   > Read `./Testing Strategy.md` to extract the primary test suite execution command (e.g., from §1.1 or §10.0). Execute that exact command in the terminal via `shell` in the foreground: NEVER set `background: true`, and pass `timeout: 600000` (10 minutes, or higher if `./Testing Strategy.md` specifies a longer runtime) so the runner does not auto-background at 2 minutes. **Do not use ad-hoc inline snippets (such as `python -c`).** Wait for the full test runner output and exit code before responding. If all tests pass, return a summary confirming 100% pass rate and end with `STATUS: COMPLETE`. If any tests fail, list every failing test name, the specific assertion failure/error output, and the file location, and end with `STATUS: COMPLETE`.

   **WAIT (END TURN):** End your turn immediately. Do NOT proceed until the `<background-result kind="subagent">` arrives with complete test runner results and `STATUS: COMPLETE` (if the runner auto-backgrounded and is still running, end your turn again and wait for the follow-up `<background-result kind="subagent">`).
   
2. **Iterative Repair Loop:**
   If the primary test suite reported failing tests:
   
   - Execute **strictly one failing test file per turn**: mark that file's repair item `in_progress` with `todowrite`, dispatch **one** `subagent` (`agent: general`), and **immediately end your turn** until its `<background-result kind="subagent">` returns.
   - Instruct the `general` subagent to analyze the specific test failure, inspect the test file, apply the required fix within the test directory, and re-run the specific test file in the foreground (`timeout: 600000`, never `background: true`, **no `python -c` snippets**) to confirm the fix passes before returning `STATUS: COMPLETE`.
   - If a test cannot pass because of a defect in core source implementation code, instruct the `general` subagent to gather the details and return a structured blocker report ending with `STATUS: BLOCKED`; the orchestrator then loads the `sdlc-bug-create` skill and completes filing the bug report in `./Bugs.md` sequentially before proceeding.
   - Once all individual failing test files have been repaired (or logged as blocked), re-run Step 1 (Initial Verification Run) in its own dedicated `subagent` turn and wait for its `<background-result kind="subagent">` before moving to Step 3.
   
   **WAIT (END TURN):** Do not proceed to Step 3 until the primary test suite re-run returns `<background-result kind="subagent">` confirming all non-blocked tests pass cleanly.
   
3. **Final Full-Suite Validation:**
   Once the primary test suite passes cleanly, record the final full-suite validation item as `in_progress` with `todowrite`, dispatch **one** `subagent` (`agent: general`), and **immediately end your turn**:
   
   > Read `./Testing Strategy.md` to extract the **full/comprehensive test suite execution command** (if `./Testing Strategy.md` does not define a separate full/comprehensive suite command, extract the **primary test suite execution command**). Execute that exact command via `shell` in the foreground: NEVER set `background: true`, and pass `timeout: 1200000` (20 minutes, or higher if `./Testing Strategy.md` documents a longer full-suite runtime) so the suite never hits the 2-minute default timeout and auto-backgrounds. **Do not use ad-hoc inline snippets (such as `python -c`).** Wait for the entire suite to finish and analyze the full output. Confirm every suite result and end your report with `STATUS: COMPLETE`.

   If any tests fail during this run, repeat Step 2 (Iterative Repair Loop) one failing test file per turn using its targeted single-file runner command, then re-run this full/comprehensive test suite execution command in a fresh `subagent` turn as the final validation gate.
   
**WAIT (END TURN):** End your turn after dispatching Step 3 and repeat this verification loop as needed until `<background-result kind="subagent">` explicitly returns `STATUS: COMPLETE` confirming that both the **primary test suite** and the **full/comprehensive test suite** completed and passed with zero unlogged failures. Do NOT dispatch Phase 4 while any test run is still executing.

---

## Phase 4 — Update Testing Strategy

Only after Phase 3's final `<background-result kind="subagent">` confirms `STATUS: COMPLETE` (and Phase 3 is marked `completed` in `todowrite`), record the Phase 4 documentation item as `in_progress` with `todowrite`, call `subagent` (`agent: general`), and **immediately end your turn**:

> Update `./Testing Strategy.md` only:
> 
> 1. **Re-enumerate test counts:** Run the test enumeration commands specified in `./Testing Strategy.md` (or the test runner's `--list` / `--list-tests` flags) via `shell` in the foreground (`timeout: 600000`, never `background: true`) to obtain the exact current test counts per file and suite. Never guess or hand-estimate counts.
> 2. **Sync the canonical list of workflow tests & inventory tables:**
>    - If any new workflow test was added, or if existing tests were merged/renamed during Phase 2, update the corresponding workflow test descriptions and inventory tables in `./Testing Strategy.md` so the documented test list matches the test files on disk while preserving the guidelines that prevent redundancy.
>    - Update the per-file and total test count metrics in `./Testing Strategy.md` from the enumerated output.
> 3. **Clean up resolved coverage gaps:** Remove any entries from the coverage gaps section that are now addressed.
> 4. Do not change unrelated sections unless source code or requirement changes have made them factually incorrect.
> 5. Conclude your summary with `STATUS: COMPLETE`.

**WAIT (END TURN):** End your turn immediately after calling `subagent`. Only after Phase 4's `<background-result kind="subagent">` returns `STATUS: COMPLETE` should you mark the final `todowrite` item `completed` and present the final summary to the user.

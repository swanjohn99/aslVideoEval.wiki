# ClipResponse Wiki

- **[[How to Use Guide|How-to-Use-Guide]]** — Comprehensive teacher and student user manual (7 chapters with screenshots).
- **[[Browser Tests|Browser-Tests]]** — Local, staging, and prototype browser test suites and visual review workflows.
- **[[Line Ending Policy|Notes]]** — Cross-platform LF/CRLF repository policy.

---

# ClipResponse engineering notes
<html>
<body>
<!--StartFragment--><h1><span>Prototype Development and Main Integration Workflow</span></h1><p><strong><span>Project:</span></strong><span> ClipResponse (aslVideoEval)</span><br><strong><span>Last updated:</span></strong><span> December 23, 2026</span></p><h2><span>1. Purpose</span></h2><p><span>The prototype branch exists to accelerate application development, experimentation, UI improvements and feature validation without incurring the full overhead of main-branch development during every iteration.</span></p><p><span>The development strategy separates two objectives:</span></p><ul><li><p><strong><span>Prototype:</span></strong><span> Rapid development, experimentation and owner validation.</span></p></li><li><p><strong><span>Main:</span></strong><span> Production-quality implementation, deterministic testing, regression prevention and controlled deployment.</span></p></li></ul><p><span>The prototype branch is not an alternative production branch. It is a development workspace whose accepted changes are eventually integrated into main.</span></p><p><span>The objective is to write application code once, validate it, and integrate it efficiently without unnecessarily repeating development work.</span></p><h2><span>2. Development Lifecycle</span></h2><p><span>The intended development lifecycle is:</span></p><ol start="1"><li><p><span>Synchronize prototype with the latest main at the beginning of a new development cycle.</span></p></li><li><p><span>Implement features and fixes on prototype.</span></p></li><li><p><span>Perform lightweight development checks.</span></p></li><li><p><span>Deploy prototype for owner evaluation.</span></p></li><li><p><span>Iterate on feedback.</span></p></li><li><p><span>Freeze the accepted prototype revision.</span></p></li><li><p><span>Run the full Prototype Quality Audit.</span></p></li><li><p><span>Resolve application regressions and approved test incompatibilities.</span></p></li><li><p><span>Obtain owner acceptance.</span></p></li><li><p><span>Integrate accepted changes into main through controlled PRs.</span></p></li><li><p><span>Pass the main PR acceptance gate.</span></p></li><li><p><span>Merge and deploy to staging.</span></p></li><li><p><span>Refresh prototype from main after the accepted changes have been integrated.</span></p></li></ol><p><span>Multiple features may be developed within a single prototype cycle.</span></p><h2><span>3. Branch Responsibilities</span></h2>
Responsibility | Prototype | Main
-- | -- | --
Rapid experimentation | Yes | No
UI experimentation | Yes | Controlled
Incremental owner feedback | Yes | Yes
Lightweight development testing | Yes | Yes
Full regression testing | At validation milestones | Required for acceptance
Strict RED–GREEN development | Relaxed during experimentation | Required unless an approved integration policy applies
Production-quality acceptance | Before integration | Mandatory
Production deployment source | No | Yes
Owner approval of test changes | Required | Required

<p><span>The final main acceptance gate must remain mandatory.</span></p><p><span>The objective is not to eliminate testing. It is to eliminate unnecessary repetition of development, test creation and approval work that has already been completed against an identifiable accepted revision.</span></p><h2><span>4. Validated Prototype Integration (VPI)</span></h2><p><span>Use this path when porting an accepted, SHA-frozen <code>prototype</code> revision that has passed <strong>Prototype Quality Audit</strong> into a fresh <code>main</code>-based integration branch (never a direct <code>prototype</code>-to-<code>main</code> PR). The 30-file <code>ORIGINAL-TEST-EXCEPTION</code> cap in <code>scripts/original-test-exceptions.mjs</code> remains unchanged.</span></p>

Requirement | Normal development PR | Validated prototype integration PR
-- | -- | --
RED–GREEN | Mandatory | Reuse verified prototype evidence where available
Implementation | New development | Direct transfer of validated code
Tests | Write and approve | Transfer validated tests
Existing test modifications | Owner approval | Consolidated, scope-bound owner approval
Coverage requirements | Unchanged | Unchanged
Code quality requirements | Unchanged | Unchanged
Main PR acceptance gate | Mandatory | Mandatory
Additional development | As required | Only for demonstrable integration gaps

<ul><li><p><span>Sync the latest <code>main</code> into <code>prototype</code> right before the final <code>Prototype Quality Audit</code> so new lint rules, test doubles, and shared UI behavior are reconciled once.</span></p></li><li><p><span>Transfer validated runtime code and tests directly from the accepted <code>prototype</code> SHA instead of re-implementing features piecemeal.</span></p></li><li><p><span>Obtain one consolidated, scope-bound owner approval listing all modified existing test files (within the 30-file cap) and post the exact <code>ORIGINAL-TEST-EXCEPTION { ... }</code> comment (space, no colon) with live <code>base</code>, <code>head</code>, sorted <code>paths</code>, and <code>reason</code>.</span></p></li><li><p><span>Restrict additional edits to demonstrable integration gaps against newer <code>main</code> commits; all <code>main</code> coverage, code quality, red-green, and <code>PR acceptance</code> gates remain mandatory and unchanged.</span></p></li><li><p><span>After merge, reset <code>prototype</code> through <strong>Actions → Owner prototype cycle</strong> (currently <code>freeze</code> → <code>docs/prototype-integration.json</code> → <code>refresh</code>). See <a href="https://github.com/swanjohn99/aslVideoEval/blob/main/docs/prototype-workflow.md#validated-prototype-integration-vpi">docs/prototype-workflow.md</a> and <a href="https://github.com/swanjohn99/aslVideoEval/issues/579">Issue #579</a> for planned tooling simplifications.</span></p></li></ul><h2><span>23. Practices Agents Must Avoid</span></h2><p><span>Agents must not:</span></p><ul><li><p><span>Reset prototype during an active development cycle without authorization.</span></p></li><li><p><span>Overwrite accepted prototype work.</span></p></li><li><p><span>Independently rewrite previously approved functionality.</span></p></li><li><p><span>Duplicate existing business logic unnecessarily.</span></p></li><li><p><span>Run expensive browser suites during ordinary prototype iteration.</span></p></li><li><p><span>Add tests to deployment scripts.</span></p></li><li><p><span>Modify protected tests without authorization.</span></p></li><li><p><span>Change test expectations solely to obtain passing results.</span></p></li><li><p><span>Introduce unrelated refactoring during integration.</span></p></li><li><p><span>Fragment coherent features unnecessarily.</span></p></li><li><p><span>Treat successful local testing as automatic main acceptance.</span></p></li><li><p><span>Bypass required CI checks.</span></p></li><li><p><span>Deploy destructive database changes without authorization.</span></p></li><li><p><span>Expose credentials or authentication secrets.</span></p></li><li><p><span>Refresh prototype before accepted work has been safely integrated.</span></p></li></ul><h2><span>24. Sources of Truth</span></h2><p><span>This Wiki describes the development strategy and intended operating process.</span></p><p><span>The authoritative executable requirements remain in:</span></p><ul><li><p><span>AGENTS.md and applicable nested agent instructions.</span></p></li><li><p><span>package.json scripts.</span></p></li><li><p><span>GitHub Actions workflows.</span></p></li><li><p><span>Repository policy and integrity checks.</span></p></li><li><p><span>Business rules documentation.</span></p></li><li><p><span>Functional coverage documentation.</span></p></li><li><p><span>Owner-approved issues and decisions.</span></p></li><li><p><span>Protected branch requirements.</span></p></li></ul><p><span>If this Wiki conflicts with an executable repository policy, agents must follow the applicable enforced policy and report the discrepancy.</span></p><p><span>The Wiki should be updated whenever a significant development-process decision is implemented.</span></p><h2><span>25. Guiding Principle</span></h2><p><strong><span>Develop rapidly in prototype. Validate thoroughly before integration. Preserve accepted implementations. Integrate efficiently. Enforce production quality on main.</span></strong></p><p><span>The development process should minimize unnecessary agent work, repeated testing, token consumption and CI execution without sacrificing application correctness, data integrity or owner control.</span></p><p><span>The desired outcome is one continuous development lifecycle, rather than two independent development efforts for the same functionality.</span></p><!--EndFragment-->
</body>
</html>
## Two-agent TDD pilot

**Status — Proposed experiment for three medium-sized feature PRs targeting main.** The existing [project instructions](https://github.com/swanjohn99/aslVideoEval/blob/main/AGENTS.md) and [testing strategy](https://github.com/swanjohn99/aslVideoEval/blob/main/docs/testing-strategy.md) still apply. Routine fixes and prototype work stay with one agent.

The question is whether separating test authorship from implementation catches more mistakes than it costs in time and tokens. Use one feature branch and one PR. Work sequentially in separate sessions so the test author can define success independently of the implementation.

### How to run one PR

1. **Agent A writes RED.** Agree on scenarios and expected outcomes with the owner. Write behavioral tests first and run them against the unchanged application. Confirm the expected assertion fails. A timeout or setup error does not count. Commit the tests and record the SHA, test command and failure in the PR.
2. **Agent B implements GREEN and refactors.** Start a fresh session with the issue, agreed scenarios and RED commit. Read the tests and implement the feature on the same branch. Keep the tests unchanged. If an expectation is wrong, explain why and obtain the required owner approval before correcting it. Record a fresh RED result after any approved correction.
3. **Agent A reviews the result.** Check the original requirements, permissions, failure paths and any gaps the tests missed. Compare the tests with the recorded SHA. Run the existing preflight and PR acceptance checks. The SHA is a review reference. Recording it alone does not prevent edits.

### Example from [issue #555](https://github.com/swanjohn99/aslVideoEval/issues/555)

For a duplicate-assignment action, Agent A scopes the control to the intended assignment using a stable DOM identifier. Reuse an existing ID or functional data attribute, or use Playwright’s `getByTestId()` when needed. Agent B supplies the matching control. The test verifies that the correct assignment was copied and the original stayed unchanged. Changing the button wording should pass. Copying the wrong assignment should fail.

### Decide after three PRs

Compare each PR with similar single-agent work. Record elapsed time, token usage where available, failed acceptance runs, defects caught during review and regressions found after merge. Use the results to decide where the extra handoff is worthwhile. Keep the current CI and test infrastructure throughout the pilot.

### Related examples

- [GitHub Awesome Copilot testing automation](https://github.com/github/awesome-copilot/blob/main/plugins/testing-automation/README.md) lists separate RED, GREEN and refactoring roles.
- [Claude TDD](https://github.com/kbluck/claude-tdd) explores role-specific subagents and tool restrictions.
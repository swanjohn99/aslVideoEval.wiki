# ClipResponse engineering notes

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
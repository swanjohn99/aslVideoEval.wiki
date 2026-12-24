# Browser Testing Guide

## 1. Overview

ClipResponse provides a centralized browser test runner for functional, regression, accessibility, media, offline recovery and user-interface testing.

There are 18 registered test suites: 16 local, one staging and one prototype.

| Target | Purpose |
|---|---|
| `local` | Isolated local application testing |
| `staging` | Deployed staging environment smoke testing |
| `prototype` | Deployed prototype environment smoke testing |

Local testing is the default environment.

## 2. Initial Setup

Node.js 22 or later is required.

From the repository root:

```bash
npm ci
npx playwright install chromium
```

## 3. Browser Test Options

| Option | Description |
|---|---|
| `--headed` | Display the browser during testing |
| `--head` | Alias for `--headed` |
| `--headless` | Run without displaying the browser |
| `--slow-mo 500` | Slow browser operations by 500 milliseconds |
| `--verbose` | Display detailed test execution progress |
| `--debug` | Enable Playwright Inspector |
| `--list` | List available test suites without executing them |
| `--suite` | Select one or more test suites |
| `--target` | Select local, staging or prototype |

The headed, slow-motion and verbose options are independent of one another.

**Note:** The correct slow-motion option is `--slow-mo`, not `--slowmo`.

## 4. Common Commands

### List all local browser test suites

```bash
npm run test:browser -- --list
```

### Run all local browser tests

```bash
npm run test:browser
```

### Run all local browser tests with visible browser

```bash
npm run test:browser -- --headed --slow-mo 500 --verbose --continue-on-failure
```

### Run multiple selected suites

```bash
npm run test:browser -- --suite classroom,sync,media --headed --slow-mo 500 --verbose
```

### Run headless with detailed terminal output

```bash
npm run test:browser -- --headless --verbose
```

### Run with Playwright Inspector

```bash
npm run test:browser -- --suite classroom --debug --verbose
```

---

## 5. Complete List of Local Browser Test Suites

All commands below enable a visible browser, slow-motion execution and verbose terminal reporting.

### 5.1 Classroom

Tests classroom lifecycle and functional Studio workflows, including student submissions, teacher evaluations, feedback publication and session isolation.

```bash
npm run test:browser -- --suite classroom --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/classroom-lifecycle-browser.test.js`
- `tests/classroom-functional-browser.test.js`

### 5.2 Accessibility

Runs automated axe-core accessibility checks against application interfaces.

```bash
npm run test:browser -- --suite accessibility --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/quality-accessibility.test.js`

Passing these tests does not establish complete WCAG compliance.

### 5.3 Shared Instructional Libraries

Tests shared instructional Library managers and picker interactions.

```bash
npm run test:browser -- --suite library-shared --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/shared-library-browser.test.js`

### 5.4 Teacher Response Library

Tests browser interactions within the Teacher Response Library.

```bash
npm run test:browser -- --suite library-teaching --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/teaching-library-browser.test.js`

### 5.5 Studio Tab Ownership

Tests Studio single-tab ownership and handoff coordination between browser tabs.

```bash
npm run test:browser -- --suite studio-tab --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/studio-tab-browser.test.js`

### 5.6 Studio Lesson and Assignment Tabs

Tests Studio Lesson and Assignment tabs and sidebar layout.

```bash
npm run test:browser -- --suite studio-tabs --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/studio-tabs-browser.test.js`

### 5.7 Instructional Workspace

Tests multi-tab ownership of Classes and Library workspaces.

```bash
npm run test:browser -- --suite instructional-workspace --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/instructional-workspace-browser.test.js`

### 5.8 Offline Recovery and Synchronization

Tests offline IndexedDB recovery and synchronization retry behavior.

```bash
npm run test:browser -- --suite sync --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/functional-sync/browser/*.test.js`

### 5.9 Media Lifecycle

Tests synthetic media recording, decoding and cleanup.

```bash
npm run test:browser -- --suite media --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/media-functional/*.test.js`

This suite uses synthetic media scenarios. It is not a substitute for manual testing with a physical webcam and microphone.

### 5.10 Classes and Editors

Tests Classes reload recovery, offline navigation and HTML editor safeguards.

```bash
npm run test:browser -- --suite classes-editors --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/classes-offline-navigation-browser.test.js`
- `tests/classes-editor-html-browser.test.js`

### 5.11 Module Journeys

Tests cross-timezone student and teacher module journeys.

```bash
npm run test:browser -- --suite module-journeys --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/module-journeys-browser.test.js`

### 5.12 Prototype UI

Tests prototype-specific interfaces, banners, offline login artifacts and sign-in workflows using an isolated local environment.

```bash
npm run test:browser -- --suite prototype-ui --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/prototype-banner-browser.test.js`
- `tests/prototype-login-artifact-browser.test.js`
- `tests/prototype-login-journey-browser.test.js`

This is different from testing the deployed prototype environment.

### 5.13 Workers and Attachments

Tests media fingerprint consistency, image optimization, attachment integration and attachment failure policies.

```bash
npm run test:browser -- --suite workers-attachments --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/media-fingerprint-runtime.test.js`
- `tests/image-optimization-worker.test.js`
- `tests/image-attachment-integration.test.js`
- `tests/attachment-failure-policy.test.js`

### 5.14 Caption Layout

Tests caption wrapping and layout boundaries across different viewport sizes.

```bash
npm run test:browser -- --suite captions --headed --slow-mo 500 --verbose
```

**Test script:**

- `scripts/test-caption-layout.cjs`

### 5.15 Slide Recorder End-to-End

Runs the Slide Recorder Playwright end-to-end test suite.

```bash
npm run test:browser -- --suite recorder-e2e --headed --slow-mo 500 --verbose
```

**Underlying command:**

```bash
npm run test:e2e --prefix slide-recorder
```

If Slide Recorder dependencies are missing:

```bash
npm ci --prefix slide-recorder
```

### 5.16 RED–GREEN Regression Tests

Runs accumulated regression proof tests created during RED–GREEN development.

```bash
npm run test:browser -- --suite red-green --headed --slow-mo 500 --verbose
```

**Test files:**

- `tests/red-green/*.test.js`

This suite may contain both browser and non-browser regression tests.

---

## 6. Deployed Staging Browser Tests

### List available staging suites

```bash
npm run test:browser -- --target staging --list
```

### 6.1 Staging Teacher and Student Roles

Runs non-destructive teacher and student session smoke checks against the deployed staging environment.

```bash
npm run test:browser -- --target staging --suite staging-roles --headed --slow-mo 500 --verbose
```

**Test script:**

- `tests/classes-data/manual/staging-roles.mjs`

Staging authentication uses the configured staging test authentication mechanism.

Where required, configure `STAGING_TEST_AUTH_SECRET` before running staging tests.

**Windows PowerShell:**

```powershell
$env:STAGING_TEST_AUTH_SECRET="YOUR_SECRET"
```

**macOS/Linux:**

```bash
export STAGING_TEST_AUTH_SECRET="YOUR_SECRET"
```

Never commit authentication secrets to the repository.

The destructive staging stress test is deliberately excluded from the centralized browser test runner.

---

## 7. Deployed Prototype Browser Tests

### List available prototype suites

```bash
npm run test:browser -- --target prototype --list
```

### 7.1 Prototype Teacher and Student Roles

Runs non-destructive teacher and student session smoke checks against the deployed prototype environment.

```bash
npm run test:browser -- --target prototype --suite prototype-roles --headed --slow-mo 500 --verbose
```

**Test script:**

- `tests/classes-data/manual/prototype-roles.mjs`

Prototype authentication uses its separate temporary login mechanism.

Local browser suites cannot simply be redirected to the deployed prototype by changing the target. Only suites explicitly registered for that target are supported.

---

## 8. Running Individual Test Files

The centralized runner can execute a specific test file without running the entire suite.

```bash
node scripts/browser-test-runner.mjs --node-test tests/classroom-functional-browser.test.js --headed --slow-mo 500 --verbose
```

Multiple test files can also be specified:

```bash
node scripts/browser-test-runner.mjs --node-test tests/classroom-functional-browser.test.js tests/classroom-lifecycle-browser.test.js --headed --slow-mo 500 --verbose
```

Custom test-file execution supports the local target.

## 9. Verbose Reporting

Verbose mode provides terminal-based test progress independently of browser visibility.

**Example output:**

```text
START [1/1] classroom (target=local)
START tests/classroom-functional-browser.test.js
START real Studio controls publish private video evaluation
PASS [1 finished] real Studio controls publish private video evaluation
PASS classroom
Browser suites: 1 passed, 0 failed, 0 not run.
```

The reporting system provides:

- Suite start notifications.
- Test file start notifications for Node test suites.
- Individual test start and completion notifications for Node test suites.
- PASS and FAIL indicators.
- Execution duration.
- Overall suite execution summary.

Node test reporting automatically includes newly added tests executed by the runner, without requiring individual logging statements.

Script-based suites may provide different levels of individual test reporting.

The aggregate runner stops when a suite fails. Remaining suites are reported as not run in verbose mode.

## 10. Recommended Slow-Motion Settings

| Setting | Recommended use |
|---|---|
| `--slow-mo 0` | Normal-speed execution |
| `--slow-mo 100` | Quick visual inspection |
| `--slow-mo 250` | General visual testing |
| `--slow-mo 500` | Detailed observation |
| `--slow-mo 1000` | Slow step-by-step observation |

**Warning:** Slow-motion delays can cause otherwise passing tests to exceed their configured timeouts.

If a test fails during slow-motion execution, repeat it without slow motion before classifying it as an application regression.

## 11. Recommended Dual-Monitor Setup

For manual observation of automated tests:

1. Display the headed browser on the primary monitor.
2. Display the terminal on the secondary monitor.
3. Enable verbose reporting.
4. Adjust slow motion as necessary.
5. Observe the browser behavior alongside the current test name and execution status.

```bash
npm run test:browser -- --headed --slow-mo 500 --verbose
```

## 12. Browser Testing and the PR Gate

Manual browser testing and automated PR acceptance are separate activities.

- Headed execution is intended for human observation and debugging.
- Slow-motion execution is intended for manual inspection.
- Verbose reporting is independent of browser visibility.
- Headed and slow-motion execution must never become mandatory PR gate checks.
- Passing a manually observed test does not replace automated assertions.
- Normal prototype development should use the approved lightweight testing process.
- Comprehensive browser testing can be performed separately when validating prototype changes.
- Existing tests must not be weakened, removed or modified without the required owner approval.

The centralized browser runner inventory is not necessarily identical to the mandatory PR gate inventory.

## 13. Quick Reference

| Suite | Target | Purpose |
|---|---|---|
| `classroom` | Local | Classroom lifecycle and evaluation |
| `accessibility` | Local | Accessibility checks |
| `library-shared` | Local | Instructional Libraries |
| `library-teaching` | Local | Teacher Response Library |
| `studio-tab` | Local | Studio tab ownership |
| `studio-tabs` | Local | Studio navigation and layout |
| `instructional-workspace` | Local | Workspace ownership |
| `sync` | Local | Offline recovery and synchronization |
| `media` | Local | Media lifecycle |
| `classes-editors` | Local | Classes and HTML editors |
| `module-journeys` | Local | Teacher and student journeys |
| `prototype-ui` | Local | Prototype interfaces |
| `workers-attachments` | Local | Media workers and attachments |
| `captions` | Local | Caption layout |
| `recorder-e2e` | Local | Slide Recorder |
| `red-green` | Local | Regression proof tests |
| `staging-roles` | Staging | Staging authentication and roles |
| `prototype-roles` | Prototype | Prototype authentication and roles |

## 14. Source of Truth

The following repository files define the browser testing commands and registered suites:

- [package.json](https://github.com/swanjohn99/aslVideoEval/blob/main/package.json)
- [scripts/browser-test-runner.mjs](https://github.com/swanjohn99/aslVideoEval/blob/main/scripts/browser-test-runner.mjs)

Always use the following commands to obtain the latest registered suite inventory:

```bash
npm run test:browser -- --target local --list
npm run test:browser -- --target staging --list
npm run test:browser -- --target prototype --list
```

## 15. Documentation Verification

Last verified against main: December 24, 2026.

All 18 registered suite names, target restrictions and command-line option spellings were verified against the repository source code.

Individual test execution and each underlying browser launcher's support for headed and slow-motion options have not been independently verified.

This document covers the centralized browser runner inventory, rather than every individual test case or mandatory PR gate test.
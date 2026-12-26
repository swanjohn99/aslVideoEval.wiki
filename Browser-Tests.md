## 5. Local Browser Test Suites

The local browser test suites use an isolated test environment.

Each suite description contains the following information:

- Purpose: Why the suite exists.
- Test procedure: The operations that the suite exercises.
- Coverage: The application behavior that the suite targets.
- Limitations: The behavior that a successful test does not necessarily prove.
- Command: The command to run the suite.
- Source files: The files that contain the tests.

All commands in this section use the following options:

- `--headed` (alias `--head`): Show the browser.
- `--slow-mo 500`: Add a 500 ms delay to supported browser operations.
- `--verbose`: Show test progress in the terminal.

Additional optional runner flags:

- `--continue-on-failure`: Continue running remaining selected suites after a failure while still returning a non-zero exit status if any suite fails.
- `--media=upload|record|camera`: Choose how video-dependent journeys acquire video (`upload` default using committed synthetic MP4 fixtures; opt-in `record` using Chromium fake-camera capture through the real recorder UI; opt-in `camera` for local interactive headed physical-camera capture). `--media=record` and `--media=camera` support `--target=local` only; `--media=camera` refuses headless, CI, cloud workspaces, and non-TTY shells, never falls back to fake devices, and sets `CLIPRESPONSE_DISABLE_VISUAL_SCREENSHOTS=1`.

If a test exceeds its timeout, repeat the test with `--slow-mo 0`.

Some suites contain tests that do not open a browser.

### 5.1 Classroom

**Suite:** `classroom`

#### Purpose

Test the classroom lifecycle from student submission to teacher evaluation.

#### Test procedure

The suite exercises two principal workflows:

**Classroom lifecycle**

- Use teacher and student sessions.
- Create or prepare classroom content.
- Submit student work.
- Keep the submission private.
- Evaluate the submission.
- Publish teacher feedback.
- Open new sessions to check persistent application state.

**Functional Studio workflow**

- Use the Studio interface.
- Use actual Studio controls during evaluation.
- Publish video evaluation feedback.
- Check access from separate teacher and student sessions.

#### Coverage

- Student submission lifecycle.
- Teacher evaluation workflow.
- Feedback publication.
- Submission privacy.
- Teacher and student role separation.
- Persistence across browser sessions.
- Studio control behavior.

#### Limitations

A successful test does not prove that all assignment types work.

It does not prove that all video formats work.

The suite does not necessarily test recording from a physical camera.

#### Command

```bash
npm run test:browser -- --suite classroom --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/classroom-lifecycle-browser.test.js`
- `tests/classroom-functional-browser.test.js`

---

### 5.2 Accessibility

**Suite:** `accessibility`

#### Purpose

Identify accessibility violations in the application interface.

#### Test procedure

- Open application interfaces in a browser.
- Run automated axe-core accessibility checks.
- Examine the accessibility properties of the rendered interface.
- Report violations that the configured accessibility rules detect.

#### Coverage

The suite targets accessibility problems such as:

- Missing accessible names.
- Incorrect accessibility attributes.
- Invalid ARIA relationships.
- Incorrect semantic markup.
- Accessibility rule violations in the rendered interface.

The configured axe-core rules determine the exact coverage.

#### Limitations

Automated accessibility tests cannot identify all accessibility problems.

A successful test does not prove full WCAG compliance.

Manual keyboard navigation and screen-reader tests remain necessary.

#### Command

```bash
npm run test:browser -- --suite accessibility --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/quality-accessibility.test.js`

---

### 5.3 Shared Instructional Libraries

**Suite:** `library-shared`

#### Purpose

Test the shared Library manager and Library picker interfaces.

#### Test procedure

- Open the shared instructional Library interface.
- Use Library manager controls.
- Open the Library picker.
- Interact with Library items.
- Exercise the shared Library components.

#### Coverage

- Shared Library manager behavior.
- Library picker behavior.
- Interaction with instructional content.
- Consistent behavior of shared Library components.
- Integration between the Library interface and its controls.

#### Limitations

The suite does not necessarily test every operation in every Library.

Separate tests are necessary for Library-specific business rules.

#### Command

```bash
npm run test:browser -- --suite library-shared --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/shared-library-browser.test.js`

---

### 5.4 Teacher Response Library

**Suite:** `library-teaching`

#### Purpose

Test the Teacher Response Library interface.

Teachers use this Library to manage reusable response content.

#### Test procedure

- Open the Teacher Response Library.
- Use the Library controls.
- Interact with response items.
- Exercise the browser interface for reusable teacher responses.

#### Coverage

- Teacher Response Library interface behavior.
- Interaction with reusable response items.
- Library control behavior.
- Integration between the Library interface and its underlying functions.

#### Limitations

A successful test does not prove that every response format works.

It does not prove that every video upload or playback operation works.

#### Command

```bash
npm run test:browser -- --suite library-teaching --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/teaching-library-browser.test.js`

---

### 5.5 Studio Tab Ownership

**Suite:** `studio-tab`

#### Purpose

Prevent conflicts between multiple Studio browser tabs.

#### Test procedure

- Open Studio in multiple browser tabs.
- Exercise the Studio tab ownership mechanism.
- Exercise ownership handoff between tabs.
- Check the coordination between Studio instances.

#### Coverage

- Single-tab Studio ownership.
- Coordination between browser tabs.
- Ownership handoff.
- Prevention of conflicting Studio instances.

#### Application rule

The application must enforce the approved Studio ownership policy.

The policy must prevent conflicting editable Studio instances.

#### Limitations

This suite targets Studio ownership.

The Instructional Workspace suite tests Classes and Library ownership separately.

#### Command

```bash
npm run test:browser -- --suite studio-tab --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/studio-tab-browser.test.js`

---

### 5.6 Studio Lesson and Assignment Tabs

**Suite:** `studio-tabs`

#### Purpose

Test navigation and layout within Studio.

#### Test procedure

- Open the Studio interface.
- Interact with the Lessons tab.
- Interact with the Assignments tab.
- Exercise the associated navigation controls.
- Examine the sidebar layout.

#### Coverage

- Lesson and Assignment tab behavior.
- Studio navigation.
- Sidebar layout.
- Integration between navigation controls and Studio content.

#### Limitations

Navigation tests do not necessarily test content editing.

Separate tests are necessary for submission, evaluation and publication.

#### Command

```bash
npm run test:browser -- --suite studio-tabs --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/studio-tabs-browser.test.js`

---

### 5.7 Instructional Workspace

**Suite:** `instructional-workspace`

#### Purpose

Test workspace ownership across multiple browser tabs.

The application uses workspace ownership to prevent conflicting edits.

#### Test procedure

- Open Classes or Library workspaces.
- Open additional browser tabs.
- Exercise the workspace ownership mechanism.
- Check the coordination between workspace instances.

#### Coverage

- Classes workspace ownership.
- Library workspace ownership.
- Coordination between browser tabs.
- Prevention of conflicting workspace edits.

#### Application rule

The first eligible workspace instance can obtain editable ownership.

Additional instances must follow the approved read-only policy.

The application must prevent unauthorized changes from read-only instances.

#### Limitations

A browser test that checks disabled controls does not necessarily prove that the underlying mutation functions reject changes.

Separate authorization tests must verify the underlying functions.

#### Command

```bash
npm run test:browser -- --suite instructional-workspace --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/instructional-workspace-browser.test.js`

---

### 5.8 Offline Recovery and Synchronization

**Suite:** `sync`

#### Purpose

Test recovery from interrupted network connections.

ClipResponse uses local storage and background synchronization to preserve user work.

#### Test procedure

- Open the application in a browser.
- Exercise offline application behavior.
- Use IndexedDB-backed recovery mechanisms.
- Exercise synchronization retry operations.
- Check application recovery after a synchronization failure.
- Exercise encrypted personal class archive export and import (`archive-import.test.js`, `personal-archive-export.test.js`), including rejecting a forged archive re-encrypted with a valid account key after substituting video bytes and recomputing descriptors (#359), verifying authentic archive import with `X-Archive-Media-Digest`, opening and playing the video offline after membership removal, and rejecting cross-account imports. With `--verbose` (`ASL_BROWSER_VERBOSE=1`), `archive-import.test.js` prints `STEP 1/4`–`STEP 4/4` plain-language `LOOK FOR:` visual-verification guidance.

#### Coverage

- IndexedDB recovery and offline pending-media account isolation.
- Offline synchronization, retries, and recovery from interrupted operations.
- Preservation of local application state during tested failures.
- Real synthetic MP4 Studio journeys: nonzero feedback markers (`00:05`, `00:30`), quiz checkpoints (`00:05`, `00:10`), instruction replacement, Library reuse, Teacher Response Library corrections, automatic student prefetch, membership revocation & cache eviction, MP4 deduplication, and personal archive export/import with v2 media-fingerprint-bound completion seals (#359).
- Responsive caption layout and keyboard-accessible published feedback checks.
- Standalone OPFS recorder interruption recovery.

#### Failure risks

Problems in this area can cause:

- Loss of student work.
- Loss of teacher changes.
- Duplicate synchronization operations.
- Inconsistent local and server data.
- Changes that remain pending indefinitely.
- Acceptance of tampered archive media or broken offline archive playback after membership revocation.

#### Limitations

A successful test proves recovery only for the simulated failure conditions.

It does not prove recovery from every network interruption.

It does not prove recovery after the operating system deletes browser storage.

#### Command

```bash
npm run test:browser -- --suite sync --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/functional-sync/browser/*.test.js` (includes `archive-import.test.js` and `personal-archive-export.test.js`)

#### Studio viewers, recovery and dismissal

These checks cover [#547](https://github.com/swanjohn99/aslVideoEval/issues/547), [#548](https://github.com/swanjohn99/aslVideoEval/issues/548), [#549](https://github.com/swanjohn99/aslVideoEval/issues/549) and [#550](https://github.com/swanjohn99/aslVideoEval/issues/550). Use a checkout containing [the implementation and tests](https://github.com/swanjohn99/aslVideoEval/tree/2152699c54acf9463042093ee7069b81bb2e06ff). The examples use Node 22 and Chromium on macOS. Run from the project root in Bash. Each run creates local synthetic accounts and temporary storage. Use the operating system’s real temporary path on macOS so the offline fixture can resolve shared modules.

```bash
npm run preflight:setup
export TMPDIR="$(cd "${TMPDIR:-/tmp}" && pwd -P)"
for file in tests/red-green/{viewer-content-547,picker-refresh-550}.test.js \
  tests/functional-sync/browser/{studio-viewers,studio-pending-media,dialog-retry}.test.js \
  tests/media-functional/recorder-navigation.test.js; do
  HEADED=1 ASL_BROWSER_VERBOSE=1 node --test "$file" || break
done
```

The terminal prints each action and what to look for. Record the screen locally to pause or replay short transitions. The normal headless commands are `npm run test:sync:browser` and `npm run test:media:lifecycle`. Run the two nonvisual companions with `node --test tests/functional-sync/viewer-media.test.js tests/red-green/viewer-help-547.test.js`. The two browser regression proofs also run through RED–GREEN.

For the additional hands-on checks, use a disposable local teacher profile, a second synthetic student, and two visibly different generated clips. Use the same profile for the teacher's tabs. Use a separate browser context for the student. Never use real submissions. In the browser network panel, throttle or block only the request under review and restore normal networking after each case. Record the revision, browser, reviewer, date, outcome, and a screenshot or timestamp for each scenario in the [coverage matrix](https://github.com/swanjohn99/aslVideoEval/blob/67110d1cb146a1206495b8a1edf5b8e791ae2b00/docs/functional-coverage-matrix.md#manual-review-evidence). A passing script does not supply a human verdict.

**V547 · Teacher viewing saved content**

1. In Classes, save an instruction video and a two-choice assignment quiz. Copy the class, unit and assignment to their Libraries. Use a video lesson in Lesson Library. Keep the editable tab open for each workspace.
2. From a second tab choose View in Studio. Seek to 30 seconds and play. Check the read-only banner, the current item, the saved quiz choices, key and response setting where applicable. Use Back. Confirm the same search, filters, expanded rows, selection and scroll position.
3. Open another viewer while the editor has an unfinished change. Compare saved text, images and attachments. Test a locked occurrence against a newer Library version. Disconnect after caching and repeat. Reconnect and revoke access in the synthetic setup, then refresh.

Pass when navigation stays in the originating tab, the saved version plays, private changes stay private and no write, quiz attempt or lock takeover occurs. Fail on an empty shell, a wrong version, an enabled mutation, a lost parent selection or content that stays accessible after confirmed revocation. An uncached item must explain why it cannot open.

Sources include `studio-viewers.test.js`, `viewer-content-547.test.js`, `viewer-media.test.js` and `viewer-help-547.test.js` in the paths above.

**F548 · Teacher feedback during a stalled upload**

1. Open the student submission in Evaluation Studio, pause at five seconds, type a distinctive note and attach the alternate video. The script holds media preflight. Check that editing locks while scrolling, playback and Close remain usable.
2. Close during playback. Let synchronization finish while closed. Repeat with a reload. Select the original marker and choose Done. Confirm exactly one attachment, the original text and no published student feedback.
3. Repeat while delaying the feedback save, then fail it and retry. Change the selected submission before releasing the original request. Check the same controls wherever feedback is available in Edit Lesson and Edit Assignment. In read-only views check that authoring stays unavailable.

Pass when the player advances, the closed panel stays closed, and only the intended draft recovers. Fail on a frozen panel, silent loss, duplicate clip, surprise publication or changes to another selection. Source files include `studio-pending-media.test.js` and `tests/functional-domain/evaluation-media-recovery.test.js`.

**R549 · Recorder and durable recovery**

1. Record and stop. Try browser Back, Escape and Close separately, declining discard each time. Retake and save. Try Back while saving, fail the local save, play the retained preview, then retry. Also deny camera permission and retry after restoring it.
2. For a feedback attachment, video comment and instruction replacement, disconnect while upload is pending. Try Studio Back and browser Back separately. Before local acceptance expect a guard. After the local save confirmation leave, select a different item, then reconnect, reload and reopen the original. For offline reload use a cached Classes shell. An uncached Studio document needs connectivity to load.
3. Check the original account, item, timestamp, revision and media. Repeat with a conflicting change before reconnecting. Confirm that reviewing a conflict preserves the newer work.

Pass when the retake survives failure, the camera stops on exit, and each accepted operation resolves once on its original target. Fail on a missing draft, stale update, duplicate, blocked exit after durable acceptance or a stream left active. Browser capture uses a simulated camera. Only a real-device reviewer can judge physical camera quality.

Sources include `recorder-navigation.test.js`, `tests/media-functional/lifecycle-browser.test.js`, `studio-pending-media.test.js` and `tests/functional-sync/browser/video-journeys.test.js`.

**D550 · Refresh and pending writes**

1. In Classes choose Add class from Library. While revisions are delayed, search the cached entries. Close, reopen and press Escape. Reopen again and enter a different search before releasing the response. Check focus on the launcher after dismissal.
2. Start Copy and Link separately. Repeat slow saves for student access, quiz questions, class/unit/lesson/assignment names, class tags, submission settings and Teaching Library rename. Try both Close controls where present, Cancel, Escape and the parent’s Back action where offered. Try changing a quiz field during save.
3. Interrupt each write and retry. Reopen another item before a delayed read returns. Verify the original target and final state after refresh. The component tests use delayed persistence callbacks. Confirm server state separately in the integrated workspace.
4. Enroll a synthetic student while the teacher’s Classes page is open. Open Student Access from the student count, wait for the new member, then use header Close. Verify focus returns to the refreshed count on that class. Repeat with footer Close and Escape.
5. Navigate from Lesson Library to Classes in the same tab. Open account submission settings and enter 09:27. Use browser Back, choose Stay, then press Escape and decline discard. Check for one discard prompt and the original edit. Hold the settings PUT, save, and try Back again. Stay, fail the request with a 503 and retry once. Back should now reach the Library without a warning. Reopen settings and check for 09:27. Choosing Leave can discard a draft and cannot undo a write already sent.

The quiz check mounts the inline Studio form. The rename check routes dialog cancellation through the Teaching Library close handler. Both explicitly focus the form after the save disables its fields and check that the form handles Escape. During hands-on review, also press Escape without moving focus after Save to check the natural keyboard path.

Pass when reads dismiss immediately, writes cannot be duplicated or silently discarded, and failure restores usable controls with the draft intact. Waiting during a write protects its target and avoids implying that dismissal cancels an accepted change. Fail on conflicting controls, silent waits, stale updates or lost focus. Sources are `picker-refresh-550.test.js`, `dialog-retry.test.js` and `dialog-navigation-550.test.js`.

**Controller companion for Library transfers**

Run `node --test tests/functional-domain/library-classes-ui-coverage.test.js` to exercise the Library controller, including its import and read-only paths. Its transfer double returns an opaque preflight token so the controller can load. Archive validation itself requires the separate ZIP tests. The [mock repair](https://github.com/swanjohn99/aslVideoEval/commit/c1b57096) preserved every existing assertion.

**Evidence from 2026-12-26**

Codex inspected these synthetic Chromium frames on macOS at `2152699c`. The observations cover the pictured transitions. See the [follow-up verification register](https://github.com/swanjohn99/aslVideoEval/blob/prototype/docs/functional-coverage-matrix.md#studio-viewers-recovery-and-dismissal-547550) for later walkthroughs.

- V547 shows the [read-only player at 30 seconds](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/viewer.png).
- F548 shows [5.2 seconds during synchronization](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/feedback.png), [5.6 seconds after Close](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/closed.png) and [the original note with the alternate clip](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/recovered.png).
- R549 shows a [retained recorder preview after local save failure](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/retry.png).
- D550 shows [Close during refresh](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/picker.png) and [focus back on the launcher](https://github.com/swanjohn99/aslVideoEval/wiki/images/studio-2152699c/returned.png).

D550 passed the [focus and browser Back retest](https://github.com/swanjohn99/aslVideoEval/commit/18c7189c) on Chromium for macOS. The first dismissal restored focus. The deadline survived the failed save and persisted after one retry.

#### Independent Library copies (#491)

Run these prototype checks with Node 22 and installed Playwright Chromium. They use isolated local teachers and temporary storage. The sync suite includes the five files under `tests/functional-sync/browser/`. The busy Class Library check lives under `tests/red-green/`. Run all six in visible Chromium windows, one at a time, from the project root in Bash. The terminal shows a numbered step and a visual cue for each phase.

```bash
for file in tests/red-green/classes-busy-library-export.test.js tests/functional-sync/browser/{library-copy-recovery,library-copy-activity,library-live-copy,library-copy-launchers,library-copy-video}.test.js; do
  node scripts/browser-test-runner.mjs --head --verbose --slow-mo 100 --node-test "$file" || break
done
```

Run the companion integration checks separately with `node --test tests/functional-sync/library-additive-copy.test.js`.

1. **Offline recovery (#497)** — `library-copy-recovery.test.js` queues a lesson, closes the source and restarts Chromium with its saved profile. A different teacher should see no private task. Offline access with a mismatched cached account should ask for reconnection. Switch back and reconnect two Classes tabs. After a rejected account switch and a lost response, look for one completed copy and one saved entry with the original ID. The destination stays closed.
2. **Activity (#499)** — `library-copy-activity.test.js` simulates a temporary outage and a rejection for two lessons with the same name. Look for distinct identifiers and Retry only on the waiting copy. Retry it, expand Recently completed and confirm the saved copy appears. Discard the rejected local copy in Lesson Library. Only its error should disappear.
3. **Open Library (#499)** — `library-live-copy.test.js` opens an editor and a reader, selects Favorites, searches and expands a class. Leave the rename dialog open when another tab adds a class. Look for the locked pending copy only in the editor, then one confirmed copy in both tabs. Check the selection, scroll position and filters. Discard one rename and save another. All copies should survive.
4. **Classes and Studio (#501)** — `library-copy-launchers.test.js` cancels and then names a Class template, adds a unit to open editor and reader tabs, and starts matching assignment copies from Classes and Studio during another save. Look for two distinct assignments and the independent save. An unfinished Studio instruction should stay intact. After clearing it, copy the lesson and reload all four Libraries.
5. **Video replacement (#501)** — `library-copy-video.test.js` pauses a replacement upload. Add to Library should ask you to wait. After the replacement finishes, copy again. Only one lesson should be saved, with the replacement video.
6. **Busy Class Library (#501)** — `tests/red-green/classes-busy-library-export.test.js` checks that copying from Classes preserves the editor in another tab.
   1. Create Functional ASL and open Class Library in a second tab. Look for **Create class**.
   2. In Classes, select **Save to Class Library** from the Functional ASL menu. The test accepts the name **Independent export**.
   3. Watch the original Library tab. The new entry should appear automatically and **Create class** should remain enabled. The test also checks that Classes reports no error and the server lists exactly one additional entry.

The companion integration file checks simultaneous creates, preservation of an unrelated draft, denied edits and deletes, and an injected quota failure. The browser checks use real local persistence and controlled network failures. They do not assess production deployment or screen-reader narration.

---

### 5.9 Media Lifecycle

**Suite:** `media`

#### Purpose

Test the media lifecycle and media processing functions.

#### Test procedure

- Exercise native camera/MediaRecorder capture, permission denial/recovery, retake, disposal, and resource cleanup (`lifecycle-browser.test.js`).
- Decode committed synthetic MP4 fixtures (`short.mp4`, `standard.mp4`, `alternate.mp4`) and verify native seeking and frame markers (`mp4-fixtures.test.js`).
- Run shared Studio video journeys (`studio-media-journey.test.js` and `studio-media-phase2.test.js`) using default MP4 `upload` or opt-in real recorder capture (`--media=record` / `--media=camera`):
  - Student video submission, fresh-session native playback/seek, and classmate HTTP 403 isolation.
  - Teacher instruction video addition, workspace persistence, and fresh-session student playback/seek.
  - Timestamp feedback (`00:02`) with teacher video correction, draft privacy, publication, and student playback/seek.
  - Offline queued student video submission (disconnecting before Save), reconnect commit, and fresh-session playback/seek.

#### Coverage

- Synthetic media recording, decoding, lifecycle management, and resource cleanup.
- Committed MP4 fixture native decoding and seek accuracy.
- Shared Studio upload and opt-in recording journeys (student submission, teacher instruction, timed feedback + teacher video correction, offline queued submission).

#### Failure risks

Problems in this area can cause:

- Unplayable video.
- Failed media processing.
- Media resources that remain allocated.
- Excessive memory consumption.
- Incomplete media cleanup.

#### Limitations

Synthetic media and `--media=record` fake-camera frames do not prove physical camera hardware compatibility or OS permission prompts.

Studio has no offline service worker, so lazy-loaded `mediabunny.mjs` inspection requires connectivity before Stop and offline recovery reloads after reconnect.

For physical hardware verification, run the standalone local headed walkthrough (`tests/media-functional/manual/physical-camera-walkthrough.mjs`) or `--media=camera --headed` on a local interactive machine.

#### Commands

Default (`upload` mode):

```bash
npm run test:browser -- --suite media --headed --slow-mo 500 --verbose
```

Opt-in simulated camera recording (works headless or headed):

```bash
npm run test:browser -- --suite media --media=record --verbose
npm run test:browser -- --suite media --media=record --headed --verbose
```

Opt-in physical camera recording (local interactive headed workstation only):

```bash
npm run test:browser -- --suite media --media=camera --headed --verbose
HEADED=1 node tests/media-functional/manual/physical-camera-walkthrough.mjs
```

#### Source files

- `tests/media-functional/*.test.js`
- `tests/helpers/media-acquisition.mjs`
- `tests/media-functional/manual/physical-camera-walkthrough.mjs` (manual walkthrough, outside automated discovery)

---

### 5.10 Classes and Editors

**Suite:** `classes-editors`

#### Purpose

Test Classes recovery and HTML editor safeguards.

#### Test procedure

**Classes recovery**

- Open the Classes interface.
- Exercise offline navigation.
- Exercise browser reload operations.
- Check the recovery behavior.

**HTML editor**

- Open the relevant editor interfaces.
- Exercise HTML editor operations.
- Check the editor safeguards.

#### Coverage

- Classes offline navigation.
- Recovery after browser reload.
- HTML editor behavior.
- Editor safeguards.
- Preservation of application state during tested recovery operations.

#### Failure risks

Problems in this area can cause:

- Loss of unsaved workspace changes.
- Incorrect content after a browser reload.
- Invalid HTML editor content.
- Inconsistent editor behavior.

#### Limitations

The suite does not necessarily test every rich-text editor feature.

Separate tests are necessary for all attachment types and content formats.

#### Command

```bash
npm run test:browser -- --suite classes-editors --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/classes-offline-navigation-browser.test.js`
- `tests/classes-editor-html-browser.test.js`

---

### 5.11 Module Journeys

**Suite:** `module-journeys`

#### Purpose

Test teacher and student module workflows across time zones.

#### Test procedure

- Use teacher and student browser sessions.
- Exercise module workflows.
- Use the time-zone conditions defined by the tests.
- Check application behavior during the module journeys.

#### Coverage

- Teacher module workflows.
- Student module workflows.
- Cross-time-zone behavior.
- Integration between application modules.

#### Related business rules

ClipResponse uses date and time rules for:

- Class availability.
- Unit availability.
- Lesson availability.
- Assignment availability.
- Assignment due dates.
- Grace periods.

The individual test assertions determine which of these rules the suite verifies.

#### Limitations

The suite does not necessarily test every time zone.

Separate tests are necessary for daylight-saving transitions and all scheduling boundary conditions.

#### Command

```bash
npm run test:browser -- --suite module-journeys --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/module-journeys-browser.test.js`

---

### 5.12 Prototype UI

**Suite:** `prototype-ui`

#### Purpose

Test prototype-specific interfaces and authentication workflows.

This suite runs in an isolated local environment.

It does not connect to the deployed prototype merely because its name contains `prototype`.

#### Test procedure

**Prototype banner**

- Open the prototype interface.
- Exercise prototype banner behavior.

**Prototype login artifact**

- Exercise the prototype login artifact.
- Exercise the supported offline artifact behavior.

**Prototype login journey**

- Exercise the prototype sign-in workflow.
- Check the browser behavior during the sign-in journey.

#### Coverage

- Prototype environment identification.
- Prototype banner behavior.
- Prototype login artifact behavior.
- Offline artifact handling.
- Prototype sign-in workflow.

#### Limitations

The suite does not prove that the deployed prototype is available.

It does not prove that deployed temporary login URLs remain valid.

Use the `prototype-roles` suite to test the deployed prototype.

#### Command

```bash
npm run test:browser -- --suite prototype-ui --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/prototype-banner-browser.test.js`
- `tests/prototype-login-artifact-browser.test.js`
- `tests/prototype-login-journey-browser.test.js`

---

### 5.13 Workers and Attachments

**Suite:** `workers-attachments`

#### Purpose

Test media fingerprints, image processing and attachment handling.

#### Test procedure

**Media fingerprint**

- Exercise media fingerprint generation.
- Compare fingerprint behavior across the supported runtime implementations.

**Image optimization**

- Exercise the image optimization worker.
- Check the image processing behavior.

**Attachment integration**

- Exercise image attachment integration.
- Check the interaction between attachment processing and the application.

**Attachment failure policy**

- Exercise attachment failure conditions.
- Check the behavior defined by the attachment failure policy.

#### Coverage

- Media fingerprint consistency.
- Image optimization.
- Image attachment integration.
- Attachment failure handling.
- Worker integration.

#### Failure risks

Problems in this area can cause:

- Incorrect media identification.
- Duplicate media storage.
- Failed image processing.
- Invalid attachments.
- Incorrect attachment failure handling.

#### Limitations

Some tests in this suite can run without a visible browser.

The suite does not necessarily test every image format or attachment size.

A successful fingerprint test does not prove that the complete media deduplication lifecycle works.

#### Command

```bash
npm run test:browser -- --suite workers-attachments --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/media-fingerprint-runtime.test.js`
- `tests/image-optimization-worker.test.js`
- `tests/image-attachment-integration.test.js`
- `tests/attachment-failure-policy.test.js`

---

### 5.14 Caption Layout

**Suite:** `captions`

#### Purpose

Test caption layout across different viewport sizes.

#### Test procedure

- Open the caption layout test environment.
- Use different viewport sizes.
- Exercise caption text wrapping.
- Examine caption layout boundaries.

#### Coverage

- Caption text wrapping.
- Caption layout boundaries.
- Caption behavior at the tested viewport sizes.
- Responsive caption layout.

#### Failure risks

Problems in this area can cause:

- Caption text outside its container.
- Incorrect text wrapping.
- Caption text that is difficult to read.

#### Limitations

The suite tests caption layout.

It does not test speech recognition accuracy.

It does not test translation accuracy.

It does not necessarily test caption synchronization with audio.

#### Command

```bash
npm run test:browser -- --suite captions --headed --slow-mo 500 --verbose
```

#### Source files

- `scripts/test-caption-layout.cjs`

---

### 5.15 Slide Recorder End-to-End

**Suite:** `recorder-e2e`

#### Purpose

Test the Slide Recorder application through its Playwright end-to-end suite.

#### Test procedure

- Start the Slide Recorder test environment.
- Execute the registered Playwright end-to-end tests.
- Exercise the Slide Recorder workflows defined by those tests.
- Check the expected results.

#### Coverage

- Slide Recorder end-to-end workflows.
- Integration between the tested Slide Recorder components.
- Browser behavior during the tested recording workflows.

#### Limitations

The Slide Recorder maintains a separate test configuration.

Its configuration determines the exact test coverage.

A successful test does not prove compatibility with all physical recording devices.

#### Prerequisites

If the Slide Recorder dependencies are not installed, run:

```bash
npm ci --prefix slide-recorder
```

#### Command

```bash
npm run test:browser -- --suite recorder-e2e --headed --slow-mo 500 --verbose
```

#### Underlying command

```bash
npm run test:e2e --prefix slide-recorder
```

#### Source location

- `slide-recorder/`

---

### 5.16 RED–GREEN Regression Tests

**Suite:** `red-green`

#### Purpose

Prevent previously corrected defects from returning.

#### RED–GREEN procedure

During development:

1. Write a test for the required behavior.
2. Run the test against the unchanged application.
3. Confirm that the test fails for the expected reason.
4. Implement the application change.
5. Run the test again.
6. Confirm that the test passes.
7. Retain the test for future regression testing.

#### Test procedure

The suite executes the accumulated RED–GREEN regression tests.

Each test checks the behavior defined in its own assertions.

The suite grows as developers add regression tests.

#### Coverage

- Previously corrected defects.
- Previously implemented behavior.
- Regression conditions recorded during development.

#### Limitations

A regression test protects only the behavior that its assertions verify.

A test with weak assertions can pass while the application contains a defect.

Some RED–GREEN tests do not require a browser.

#### Command

```bash
npm run test:browser -- --suite red-green --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/red-green/*.test.js`

---

## 6. Deployed Staging Browser Tests

The staging target connects to the deployed staging environment.

Use this target to test deployed application behavior.

Do not use this target for destructive tests unless the owner gives explicit approval.

### 6.1 List Available Staging Suites

To list the registered staging suites without executing them, run:

```bash
npm run test:browser -- --target staging --list
```

### 6.2 Staging Teacher and Student Roles

**Suite:** `staging-roles`

#### Purpose

Check teacher and student sessions in the deployed staging environment.

#### Test procedure

- Connect to the deployed staging application.
- Use the configured staging authentication mechanism.
- Exercise teacher session behavior.
- Exercise student session behavior.
- Perform the non-destructive smoke checks.

#### Coverage

- Deployed staging application access.
- Teacher authentication.
- Student authentication.
- Teacher and student session behavior.
- Basic deployed application functionality.

#### Authentication

Staging uses its configured test-user authentication mechanism.

If the environment requires `STAGING_TEST_AUTH_SECRET`, configure the secret before execution.

For Windows PowerShell:

```powershell
$env:STAGING_TEST_AUTH_SECRET="YOUR_SECRET"
```

For macOS or Linux:

```bash
export STAGING_TEST_AUTH_SECRET="YOUR_SECRET"
```

Do not commit authentication secrets to the repository.

#### Limitations

This suite is a smoke test.

It does not execute all local functional tests against staging.

It does not execute the destructive staging stress test.

A successful smoke test does not prove that all deployed application features work.

#### Command

```bash
npm run test:browser -- --target staging --suite staging-roles --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/classes-data/manual/staging-roles.mjs`
- `scripts/staging-test-keychain.mjs`

---

## 7. Deployed Prototype Browser Tests

The prototype target connects to the deployed prototype environment.

Prototype authentication differs from staging authentication.

Use the prototype-specific authentication mechanism.

### 7.1 List Available Prototype Suites

To list the registered prototype suites without executing them, run:

```bash
npm run test:browser -- --target prototype --list
```

### 7.2 Prototype Teacher and Student Roles

**Suite:** `prototype-roles`

#### Purpose

Check teacher and student sessions in the deployed prototype environment.

#### Test procedure

- Connect to the deployed prototype application.
- Use the configured prototype login mechanism.
- Exercise teacher session behavior.
- Exercise student session behavior.
- Perform the non-destructive smoke checks.

#### Coverage

- Deployed prototype application access.
- Prototype authentication.
- Teacher session behavior.
- Student session behavior.
- Basic deployed prototype functionality.

#### Authentication

The prototype uses its separate temporary login mechanism.

If a temporary login URL has expired, obtain a valid login URL before execution.

Do not treat an expired login URL as an application regression.

#### Limitations

This suite does not execute all local browser tests.

The local browser suites cannot automatically run against the deployed prototype.

The runner rejects suites that do not support the selected target.

A successful smoke test does not prove that the prototype passes the complete main-branch PR gate.

#### Command

```bash
npm run test:browser -- --target prototype --suite prototype-roles --headed --slow-mo 500 --verbose
```

#### Source files

- `tests/classes-data/manual/prototype-roles.mjs`

---

## 8. GitHub Actions Manual Video Review (MP4 + SRT)

Visual verification tests are executed **automatically on GitHub Actions** (not manually clicked by a human). Open **GitHub Actions → Manual video review → Run workflow** (`.github/workflows/manual-video-review.yml`) to run curated browser journeys or non-destructive deployed role checks and download the recorded evidence.

During each run, Playwright drives the browser automatically while recording the session as an `.mp4` video. The step-by-step verbose reviewer instructions (what is happening, what to look for, and pass criteria) are automatically turned into:

- **Timed `.srt` subtitle files** synchronized with the video so even an unfamiliar reviewer knows what to check at every moment.
- **Burned-in `MANUAL REVIEW REQUIRED` visual overlays** (red border and caption) on the `.mp4` during active visual-verification checkpoints.
- **Timestamped review intervals in `index.md`** pointing directly to the exact seconds in each video that require human judgment.

### Workflow options

| Input | Options / Default | Purpose |
|---|---|---|
| `target` | `isolated` *(default)*, `prototype`, `staging` | `isolated` starts a disposable app inside the GitHub runner (no live secrets). `prototype` and `staging` run non-destructive teacher/student role checks against the deployed site in their dedicated GitHub Environment. |
| `journey` | `all` *(default)* or one named journey | Selects which isolated Studio journeys to record (`feedback`, `quiz`, `offline`, `replacement`, `correction`, `recorder`, `caption-desktop`, `caption-mobile`, `studio-desktop`, `studio-mobile`). |
| `run_all_browser_suites` | `false` *(default)* | On `target=isolated`, also runs `npm run test:browser -- --verbose` (with `--continue-on-failure` when enabled) and includes `browser-suites.log` in the uploaded artifact. |
| `continue_on_failure` | `true` *(default)* | Continues remaining journeys/suites after a failure and always uploads the `.mp4` + `.srt` + `index.md` artifact. |
| `slow_mo` | `'0'` *(default)*, `'100'`, `'250'`, `'500'`, `'1000'`, `'1500'`, `'2000'` | Delays browser actions in milliseconds (`BROWSER_SLOW_MO`) for easier visual review (`0` for normal speed). |

### Artifacts

Each run uploads a 7-day artifact containing:

- `*.mp4` (H.264 `yuv420p` with `faststart`) with burned-in `MANUAL REVIEW REQUIRED` checkpoint cues.
- Matching `*.srt` subtitle files generated directly from the journey's verbose step instructions.
- `index.md` summarizing capture results and exact timestamp intervals to inspect.
- `browser-suites.log` when `run_all_browser_suites` is checked.

### Staging New Visual Journeys on `prototype` (Before `main` Integration)

Because `prototype-policy.mjs` protects `.github/workflows/*` and `scripts/*` on the `prototype` branch, newly added visual verification walkthroughs are staged under `tests/classes-data/manual/` while on `prototype` (where they can be run locally with `--head --slow-mo 500 --verbose`), and then registered in `scripts/video-review/` and `.github/workflows/manual-video-review.yml` during `main` integration so GitHub Actions records their `.mp4` + `.srt` automatically.

#### Unit Library Local-First Import/Export & Duplicate Preview (`#621`)

- **Staged script on `prototype`:** `tests/classes-data/manual/unit-library-import-visual-review.mjs` (to be wired as the `library-import` journey in `manual-video-review.yml` for GitHub Actions `.mp4` + `.srt` recording during `main` integration).
- **Local run command (headed + slow-mo + verbose):**

```sh
node scripts/browser-test-runner.mjs --script tests/classes-data/manual/unit-library-import-visual-review.mjs --head --slow-mo 500 --verbose
```

- **Verbose reviewer cues (and SRT checkpoints once wired into `manual-video-review.yml`):** Prints `WHAT IS HAPPENING`, `WHAT TO LOOK FOR`, and `PASS CRITERIA` for every step:
  1. **Seed Unit Library:** Creates `"Unit 1 Fingerspelling"` with lesson `"Alphabet Demo"` and a synthetic MP4 video.
  2. **Export `.zip`:** Exports the Unit Library and confirms `Exported 1 entries, 1 videos, and 0 attachments.` in the status bar.
  3. **Identical re-import (default skip):** Re-imports the same `.zip` and pauses on the preview dialog (`0 new, 1 identical, 0 matching title with different content`, **Skip identical entries (recommended)** checked by default); confirms `Skipped 1 identical unit` and that only 1 card remains.
  4. **Offline independent copy (unchecked):** Switches the browser offline, unchecks **Skip identical entries (recommended)**, imports, and confirms a 2nd independent card appears immediately with `Saved locally; sync pending.` (no server round trip).
  5. **Immediate offline local playback:** Opens the newly imported unit's lesson in Studio while still offline and plays the locally staged video smoothly from IndexedDB.
  6. **Reconnect & background sync:** Reconnects network and confirms `Saved locally; sync pending.` clears once background upload and server commit complete.

---

## Test Coverage Interpretation

### Test Suite Versus Individual Test

A test suite contains one or more test files.

A test file can contain multiple individual tests.

The number of suites does not equal the number of individual tests.

### Test Procedure Versus Test Assertion

A test procedure performs operations.

A test assertion checks the result of an operation.

For example, a test can click the Save button without checking whether the server saves the data.

The click alone does not prove that the Save operation works.

A useful Save test must check the required saved state.

### Visual Observation Versus Automated Verification

Headed mode lets a developer observe browser operations.

Slow-motion mode makes the operations easier to observe.

Verbose mode identifies the current test.

These options help developers diagnose problems.

They do not improve the assertions in a test.

A test can pass even when a developer observes incorrect application behavior.

This condition indicates a possible gap in test coverage.

### Test Failure Classification

When a test fails, determine the cause before modifying the application or the test.

| Classification | Description |
|---|---|
| Application regression | The application violates a valid business rule. |
| Obsolete test | The test expects behavior that the owner has replaced. |
| Test defect | The test contains incorrect logic or assertions. |
| Environment failure | The test environment does not meet its requirements. |
| Authentication failure | The test cannot establish the required session. |
| Timeout | An operation does not complete within the configured time. |
| Intermittent failure | The same code produces inconsistent test results. |
| Coverage gap | The test does not check an important expected result. |

If a test fails in slow-motion mode, repeat it at normal speed.

If the test fails at normal speed, investigate the failure.

Do not increase a timeout solely to make a failing test pass.

Do not remove or weaken an assertion without the required owner approval.

### Coverage Verification Status

The browser test runner defines the registered suite inventory.

The individual test files define the actual test procedures and assertions.

The suite descriptions in this document identify the intended coverage.

An assertion-level audit is necessary to establish the exact coverage of each individual test.

A successful test suite does not prove that all related business rules work.

### Source of Truth

- [Browser test runner](https://github.com/swanjohn99/aslVideoEval/blob/main/scripts/browser-test-runner.mjs)
- [Package scripts](https://github.com/swanjohn99/aslVideoEval/blob/main/package.json)
- [Test source directory](https://github.com/swanjohn99/aslVideoEval/tree/main/tests)
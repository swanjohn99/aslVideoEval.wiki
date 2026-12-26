# Chapter 4: Instructional Libraries, Teacher Response Library & ZIP Import/Export

> **Screenshots note:** The screenshots in this guide were captured from the ClipResponse **prototype** environment and will be updated with staging screenshots later.

ClipResponse makes it easy to build your ASL curriculum once and reuse it semester after semester—without ever carrying over last term's student roster, submissions, grades, or dates. This chapter explains all five Libraries, how **Link vs. Copy** works, how ClipResponse protects started student work automatically, how to back up or share Libraries with `.zip` files, and how to build a reusable **Teacher Response Library** for faster feedback.

## Table of Contents

- [1. Overview of All Five Libraries](#1-overview-of-all-five-libraries)
- [2. Navigating & Managing Instructional Libraries](#2-navigating--managing-instructional-libraries)
  - [Shared Tree, Search, Tags, and Favorites](#shared-tree-search-tags-and-favorites)
  - [Concurrent Editing Across All Five Workspaces](#concurrent-editing-across-all-five-workspaces)
  - [Saved-Only Reader Tabs](#saved-only-reader-tabs)
- [3. Link vs. Copy When Inserting from the Library Picker](#3-link-vs-copy-when-inserting-from-the-library-picker)
  - [Choosing Link or Copy](#choosing-link-or-copy)
  - [What Travels with a Library Entry vs. What Stays in the Class](#what-travels-with-a-library-entry-vs-what-stays-in-the-class)
  - [Editing Linked Items and Detaching to an Independent Copy](#editing-linked-items-and-detaching-to-an-independent-copy)
- [4. Protecting Started Assignments (Automatic Linked-Assignment Splitting)](#4-protecting-started-assignments-automatic-linked-assignment-splitting)
  - [What Counts as "Started"?](#what-counts-as-started)
  - [Which Edits Trigger a Split vs. Which Do Not](#which-edits-trigger-a-split-vs-which-do-not)
  - [How Automatic Splitting Works](#how-automatic-splitting-works)
  - [Ended Classes Never Sync or Split](#ended-classes-never-sync-or-split)
  - [Deleting a Linked Library Assignment](#deleting-a-linked-library-assignment)
- [5. Independent Add to Library & Concurrent Copies](#5-independent-add-to-library--concurrent-copies)
  - [Queuing a Copy While Another Tab Owns the Library](#queuing-a-copy-while-another-tab-owns-the-library)
  - [Tracking Copies in Activity and Discarding Failed Copies](#tracking-copies-in-activity-and-discarding-failed-copies)
- [6. Local-First ZIP Export & Import Across All Five Libraries](#6-local-first-zip-export--import-across-all-five-libraries)
  - [Exporting a Library (.zip)](#exporting-a-library-zip)
  - [Importing a Library (.zip) & Duplicate Preview](#importing-a-library-zip--duplicate-preview)
  - [Offline Staging, Immediate Playback, and Read-Only Tabs](#offline-staging-immediate-playback-and-read-only-tabs)
- [7. Teacher Response Library (Reusable Evaluation Feedback)](#7-teacher-response-library-reusable-evaluation-feedback)
  - [Creating and Organizing Reusable Responses](#creating-and-organizing-reusable-responses)
  - [Using and Saving Responses During Studio Evaluation](#using-and-saving-responses-during-studio-evaluation)

---

## 1. Overview of All Five Libraries

ClipResponse provides **five** specialized Libraries—four **Instructional Libraries** for curriculum materials and one separate **Teacher Response Library** for reusable grading feedback:

| Library | What It Stores | Supports Nested Children? | Where You Use It |
| --- | --- | --- | --- |
| **Class Library** | Complete reusable class templates (units, lessons, and assignments) | Yes (units, lessons, assignments) | Start a new draft class in **Classes** |
| **Unit Library** | Reusable units containing lessons and assignments | Yes (lessons, assignments) | Insert into a class or a Class Library template |
| **Lesson Library** | Standalone reusable lessons (instructional text, videos, attachments) | No | Insert into any unit in **Classes**, **Class Library**, or **Unit Library** |
| **Assignment Library** | Standalone reusable assignments (instructions, media, quizzes, default response format) | No | Insert into any unit in **Classes**, **Class Library**, or **Unit Library** |
| **Teacher Response Library** | Reusable signed ASL feedback clips and written evaluation notes | No | Insert directly into student feedback inside **Teacher Studio** |

The four Instructional Libraries share the exact same tree view, search, tags, favorites, embedded **Edit in Studio** authoring, and local-first automatic saving as **Classes**. The **Teacher Response Library** has its own focused interface tailored for quick feedback reuse during evaluation.

---

## 2. Navigating & Managing Instructional Libraries

![Instructional Library overview showing search, Favorites, Tags filters, Create button, More menu, and Activity](images/how-to-use/13-instructional-library-overview.png)
**Highlighted callouts:** **(1)** Create a new Library entry

### Shared Tree, Search, Tags, and Favorites

Every Instructional Library gives you familiar, consistent controls:

- **Search bar (`Search titles, units, or tags...`):** Filter your library entries instantly by title, nested unit/item name, or tag.
- **★ Favorites:** One-click filter to show only starred items, combinable with tags and search.
- **Tags ▸ / Clear tags / Clear filters:** Organize curriculum by level (for example, `ASL 1`, `Fingerspelling`, `Deaf Culture`) and clear filters in one click.
- **Create button (e.g., `Create lesson`, `Create class`):** Create a new Library entry directly from scratch.
- **Tree actions:** Expand Class and Unit templates to add, rename, duplicate, reorder, or remove nested children, or click **Edit in Studio** on any owned lesson or assignment to author its videos, text, and quizzes in the same tab.
- **Deletion impact warning:** Before deleting a Library entry, ClipResponse checks your synced active classes locally and warns you how many active classes and assignment occurrences currently link to it.

### Concurrent Editing Across All Five Workspaces

ClipResponse enforces a **single editor per workspace** within your browser profile, while keeping all five instructional workspaces completely independent:

- **Classes**
- **Class Library**
- **Unit Library**
- **Lesson Library**
- **Assignment Library**

This means you can safely keep **all five workspaces open and editable at the same time in separate tabs**—alongside **Evaluation Studio** in another tab—without any of them blocking each other.

### Saved-Only Reader Tabs

If you open a **second tab** of the *same* Library (for example, two **Lesson Library** tabs in the same browser profile):

1. The **first tab** keeps editing ownership.
2. The **second tab** opens in **read-only mode** showing only server-confirmed saved content (never unsaved local drafts or pending copies from the first tab).
3. In a read-only tab, you can still **search, expand trees, filter by tags/favorites, browse, refresh, and export a `.zip`**.
4. Editing, creating, deleting, discarding, **Edit in Studio**, and **Import library (.zip)** are disabled so the two tabs can never overwrite each other.
5. To switch editing to the second tab, close the first editor tab and reload the second tab.

---

## 3. Link vs. Copy When Inserting from the Library Picker

Whenever you insert content from a Library—starting a class from **Class Library**, adding a unit to a class, or adding a lesson or assignment to a unit—the Library Picker lets you choose between **Link** and **Copy**.

![Library Picker modal explaining Copy versus Link when adding reusable content](images/how-to-use/14-library-picker-link-vs-copy.png)
**Highlighted callouts:** **(1)** Search reusable Library entries · **(2)** Dismiss picker safely (even during refresh)

### Choosing Link or Copy

| Choice | How It Behaves | Best Used When… |
| --- | --- | --- |
| **Link** | Keeps the class item connected to the Library entry while the class is active. Editing the Library entry automatically updates linked active classes (with protection for started assignments). | You teach multiple sections of ASL 101 and want typo fixes, updated videos, or revised rubrics to stay synchronized everywhere. |
| **Copy** | Creates a standalone, independently editable item in the class. Later Library edits never change the copy. (If you copy a Unit or Class template, any nested links inside it stay preserved.) | You want to customize an assignment or unit heavily for one specific section without changing your master template. |

> **Note:** **Link** requires the Library entry to be saved on the server first (it is disabled for brand-new unsaved local-only Library entries so a class can never hold a broken link). **Copy** remains available even while offline using your cached Library entries.

> **Tip:** You can link the **same** Library assignment more than once in a class (for example, a baseline signing check in Week 1 and a progress check in Week 15). Each occurrence receives its own independent schedule, student access list, submissions, and feedback.

### What Travels with a Library Entry vs. What Stays in the Class

Libraries store **reusable teaching material**, while Classes store **semester administration and student work**:

| Data Category | Travels to / from Library? | Notes |
| --- | --- | --- |
| **Titles & structure** (units, lessons, assignments) | **Yes** | New children added to a linked Unit or Class template arrive in active classes as **Draft** with no dates so students never see unfinished work early. |
| **Teacher instructions** (rich text, images, videos, handouts) | **Yes** | Authorized media references travel safely; reused Library videos keep fresh retention deadlines in new classes. |
| **Quiz questions & checkpoints** | **Yes** | Assignments only. |
| **Expected response format** (Assignment Library) | **Yes (default)** | The **only** assignment setting that travels with the Library. Linked class occurrences inherit it and can override it locally. |
| **Publication status** (`Draft` / `Published`) | **No** | Every newly inserted class, unit, lesson, or assignment starts as **Draft**. |
| **Schedules, due dates, grace periods, manual closures** | **No** | Always configured per class. |
| **Student enrollment & Student access lists** | **No** | Newly inserted or copied assignments default to **All students**. |
| **Video recording restrictions, time limits, attempt/retry limits** | **No** | Always configured per class. |
| **Class discussions, student submissions, teacher feedback** | **No** | Never copied into a Library or into another class. |
| **Student content export permission** | **No** | Defaults to off in every new class. |

### Editing Linked Items and Detaching to an Independent Copy

- **Linked items are read-only in Classes for instructional content:** **Edit in Studio** is disabled on linked items inside Classes (and on children inside a linked Unit or linked Class template). To edit shared instructions, open the original item in the Library.
- **Class settings remain editable:** Even on a linked assignment or linked Class, you can freely edit its class-level title, publication status, schedule, grace period, student access list, video recording restrictions, time/attempt limits, and expected response format override right inside Classes.
- **Make independent copy (Detach):** If you decide later that a linked Class, linked Unit, or linked Lesson/Assignment should diverge from its Library source, choose **Make independent copy (Detach)**. Detaching happens in place—it preserves the item's identity, schedules, class settings, nested links, and **all existing student submissions and feedback**.

---

## 4. Protecting Started Assignments (Automatic Linked-Assignment Splitting)

When multiple active classes link to the same Assignment Library entry, what happens if you improve the instructions or video *after* some students have already begun working? ClipResponse protects started student work automatically through **Linked-Assignment Splitting**.

### What Counts as "Started"?

An assignment is considered **started (locked)** as soon as **any** student has durable participation in it—including:

- Clicking into or saving a written response
- Starting, saving, or uploading a video response
- Answering a quiz checkpoint or starting a timed attempt
- Saving a student comment in the assignment thread

This includes retained work from students who were later removed from the class. Simply publishing an assignment, viewing it, or passing its due date does **not** lock it if zero students have participated.

### Which Edits Trigger a Split vs. Which Do Not

Only edits to **protected student-visible instructional content** trigger a split on a locked linked assignment:

| Protected Content (Triggers a Split on Started Linked Assignments) | Excluded Changes (Never Trigger a Split) |
| --- | --- |
| Adding, editing, or deleting **rich-text teacher instruction boxes** (including links and attachments) | **Draft-only** teacher instructions (not yet visible to students) |
| Adding, replacing, or removing **instructional images** | Pure **reordering** of boxes or choices without changing content |
| Adding, replacing, or removing **instructional videos** or **timestamped instructional notes** | Standalone **quiz answer-key** edits |
| Adding, editing, or deleting **quiz questions** (prompts, options, or checkpoint timestamps) | **Titles**, publication status, schedules, grace periods, manual closures, **Expected response format**, recording/time/attempt limits, student access lists, tags, favorites, student submissions, or teacher feedback |

### How Automatic Splitting Works

When you save a protected content change to a Library entry, ClipResponse checks each clean, active, non-ended class linked to it:

| Assignment State in Active Class | What ClipResponse Does Automatically |
| --- | --- |
| **No students have started** | **Updates in place:** The linked assignment receives the new instructions while keeping its exact ID, schedule, and student access list. |
| **≥ 1 student started, assignment is OPEN, and authorized not-started students exist** | **Splits cleanly into two assignments:**<br>1. **Original assignment:** Converts to an independent (unlinked) copy restricted to **Selected students** containing only the authorized students who already started—preserving their exact original instructions, submissions, discussions, feedback, and deadlines.<br>2. **Sibling replacement assignment:** Created in the same unit right beside the original, linked to the Library with the updated content, same name, publication state, schedule, and settings, restricted to **Selected students** for exactly the authorized students who have *not* started yet. |
| **≥ 1 student started, and assignment is CLOSED (or no authorized not-started students remain)** | **Converts original to independent copy only:** Preserves the started students' snapshot and work under **Selected students** without creating a replacement. |

> **Important:** After an automatic split, **both** the preserved original and any sibling replacement are set to **Selected students** (never **All students**). That guarantees newly enrolling students will not accidentally see two copies of the assignment—you choose explicitly which one to grant them.

> **Note:** If a class currently has unsaved local edits in your browser, ClipResponse leaves your draft untouched, records a deferral in **Activity**, and completes the Library sync automatically as soon as you save or discard that class's local edits.

### Ended Classes Never Sync or Split

Once a published class's **class end date** has passed, Library edits and deletions **never** sync to or split assignments in that class—even if the class is still highlighted in yellow under **Published** while waiting for an open grace-period assignment to close. Once all published assignments close, the class moves to **Inactive** as a frozen, self-contained historical archive.

### Deleting a Linked Library Assignment

- Deleting an assignment from the Library **immediately blocks new student starts** on the server.
- On sync, active class occurrences with **zero started students** are removed automatically.
- Active class occurrences with **started students** remain in place as protected tombstones so students who already began can finish against the last available instructions and media.

---

## 5. Independent Add to Library & Concurrent Copies

You can save a class, unit, lesson, or assignment to a Library at any time—**even if you already have that destination Library open for editing in another browser tab**.

### Queuing a Copy While Another Tab Owns the Library

1. In **Classes** (or inside an eligible **Studio · Edit** session), select **Save to Class Library** or **Add to Library**.
2. Confirm or adjust the name for the new Library entry.
3. Keep working right where you are—ClipResponse queues a brand-new independent copy without forcing a save on your source class and without disturbing any unrelated drafts in the destination Library.

> **Important:** Before copying from Studio, finish any open instruction text edit or pending video replacement first so the copy captures the complete, final version.

What you will see across your open tabs:

- **Editable destination Library tab:** Displays the new entry right away with a **`Sync pending`** status badge (editing that entry stays locked until the server confirms it).
- **Saved-only reader tab:** Displays the new entry only *after* the server confirms the save.
- **Unrelated drafts stay safe:** Saving your other edits in the Library will never erase the queued copy, and discarding an unrelated edit will never erase the confirmed copy.

### Tracking Copies in Activity and Discarding Failed Copies

1. Select **Activity** beside your account initials in Classes, any Library, or Studio.
2. Each queued copy appears with its title and a **short identifier** so you can easily tell matching titles apart.
3. If you were offline or hit a temporary connection error, reconnect and select **Retry** on that copy. (Do not click **Add to Library** again unless you intentionally want a second separate copy.)
4. If the server permanently rejects a copy (for example, due to a conflict or missing link target), open the **editable destination Library**, review the item, and select **Discard local copy**. This removes only that failed local copy and reloads any saved version without touching your other edits.

---

## 6. Local-First ZIP Export & Import Across All Five Libraries

All **five** Libraries—**Class**, **Unit**, **Lesson**, **Assignment**, and **Teacher Response**—share one unified `.zip` export and import tool. Use it to back up your curriculum locally, move content between accounts, or share ready-to-teach ASL units with a colleague.

### Exporting a Library (.zip)

1. Open the Library you want to export.
2. Select **More...** in the top toolbar and choose **Export library (.zip)**.
3. ClipResponse packages:
   - All Library JSON structure, titles, tags, instructions, and quiz questions.
   - All referenced **videos**, **downloadable attachments**, and **inline images**.
4. Your browser downloads the `.zip` archive and confirms the summary in the status bar (for example: `Exported 1 entries, 1 videos, and 0 attachments.`).

### Importing a Library (.zip) & Duplicate Preview

1. Open the **exact same type of Library** that created the `.zip` file.
   - For example, import a **Class Library** `.zip` inside **Class Library**—even if it contains units and lessons.
   - Renaming the `.zip` file never changes its Library type.
2. Select **More...** → **Import library (.zip)** and choose your `.zip` file.
3. **Pre-flight type check:** ClipResponse verifies the archive's Library type and integrity *before* touching your drafts, refreshing data, comparing duplicates, or staging media.
   - If you picked the wrong Library, a clear message tells you which Library to open instead, your unsaved edits stay completely untouched, and you can retry immediately.
   - If the archive is damaged or unsupported, ask for a fresh Library export.
4. **Duplicate detection & preview dialog:** Before writing anything, ClipResponse compares the archive against your current Library and displays a clear breakdown:
   - **New entries**
   - **Identical entries** (exact content match)
   - **Matching title with different content**
5. By default, **Skip identical entries (recommended)** is checked so re-importing a backup does not clutter your Library with duplicates. Uncheck it if you deliberately want an independent duplicate copy.
6. Confirm the import. ClipResponse translates archived media into fresh asset IDs and runs the Library's normal validation and save flow.

### Offline Staging, Immediate Playback, and Read-Only Tabs

- **Immediate local staging & offline playback:** Imported entries and all of their bundled videos and attachments are staged locally in your browser right away. Even if you import while **offline**, the new entries appear immediately with `Saved locally; sync pending.`, and you can open them in **Edit in Studio** and play their videos smoothly from local storage right away.
- **Automatic background upload:** As soon as you are online (or when you reconnect), ClipResponse uploads the media and commits the entries to the server in the background, clearing the pending notice automatically.
- **Read-only tabs:** In a saved-only reader tab, only **Export library (.zip)** is available. **Import library (.zip)** is hidden and disabled to protect the active editor tab.

---

## 7. Teacher Response Library (Reusable Evaluation Feedback)

During ASL evaluation, teachers frequently give similar signed coaching tips—such as reminders about handshape clarity, facial grammar (non-manual markers), signing space, or pacing. The **Teacher Response Library** lets you save those signed video clips and written notes once and reuse them in seconds.

![Teacher Response Library showing search, Favorites filter, New entry, More menu, and Activity](images/how-to-use/15-teacher-response-library.png)
**Highlighted callouts:** **(1)** Add a reusable signed feedback clip or note · **(2)** Search saved feedback responses

### Creating and Organizing Reusable Responses

1. Open **Teacher Response Library** from the Library menu.
2. Select **+ New entry**.
3. Give your feedback entry a clear, recognizable title (for example, `NMS — Eyebrows for WH-Questions`).
4. Record or upload a signed ASL demonstration clip, write a reusable text note, or include both.
5. Save the entry. Use **★ Favorites** and `Search responses...` to keep your most-used coaching clips at your fingertips.
6. Use **More...** to **Export library (.zip)** or **Import library (.zip)** whenever you want to back up or share your response collection.

### Using and Saving Responses During Studio Evaluation

- **Inserting a reusable response:** While evaluating a student's video in Teacher Studio, open the **Teacher Response Library** picker from the feedback editor. It opens as an **in-Studio modal** right over your workspace—so you can search, preview, and insert a signed clip or written note without leaving the student's video or losing your playback timestamp.
- **Save to Library from evaluation:** If you just recorded a great signed explanation or wrote a helpful note directly on a student's submission, select **Save to Library** right from the evaluation editor to store a copy in your **Teacher Response Library** for future students.

---

← Previous: [[Chapter 3|Guide-Authoring-Content-and-Quizzes]] | Hub: [[How to Use Guide|How-to-Use-Guide]] | Next: [[Chapter 5: Evaluating Submissions & Timestamped Feedback|Guide-Teacher-Evaluation-and-Feedback]] →

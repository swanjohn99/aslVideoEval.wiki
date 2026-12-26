# ClipResponse — How to Use Guide

> **Screenshots note:** All screenshots in this guide were captured from the ClipResponse **prototype** environment (`images/how-to-use/`). They will be replaced with staging screenshots later. See the [Prototype-to-Staging Screenshot Replacement Inventory](#prototype-to-staging-screenshot-replacement-inventory) at the bottom of this page for a 1-to-1 replacement checklist.

Welcome to the complete user manual for **ClipResponse** (VisiblyEd ClipResponse) — a visual-first ASL (American Sign Language) video teaching, student submission, and timestamped evaluation platform designed for Deaf and hearing educators and students.

---

## Table of Contents

- [Chapter Directory](#chapter-directory)
- [How ClipResponse Is Organized (Mental Model)](#how-clipresponse-is-organized-mental-model)
- [Quick Start: Teachers (10-Minute Setup)](#quick-start-teachers-10-minute-setup)
- [Quick Start: Students (5-Minute Setup)](#quick-start-students-5-minute-setup)
- [Key Concepts Glossary](#key-concepts-glossary)
- [Prototype-to-Staging Screenshot Replacement Inventory](#prototype-to-staging-screenshot-replacement-inventory)

---

## Chapter Directory

| Chapter | Audience | What You Will Learn |
| --- | --- | --- |
| **[Chapter 1: Getting Started, Sign-In, Roles, Settings & Navigation](Guide-Getting-Started-and-Account)** | Teachers & Students | Supported browser (Google Chrome), camera/mic permissions, signing in with Google/Microsoft, onboarding, switching between Teaching and Participating modes, default timezone/deadline settings, multi-tab rules, accessibility, and the offline Help Center. |
| **[Chapter 2: Managing Classes, Enrollment & Scheduling](Guide-Teacher-Classes-and-Scheduling)** | Teachers | Building the **Class → Unit → Lesson / Assignment** hierarchy, publishing vs. drafts, hierarchical scheduling, class timezones, due dates vs. grace periods, manual closure, class invitation links, two-column Student Access management, and active vs. inactive classes. |
| **[Chapter 3: Authoring Lessons, Assignments, Media & Quizzes](Guide-Authoring-Content-and-Quizzes)** | Teachers | Using embedded **Edit in Studio**, authoring rich-text instructions and pictures/attachments, recording/uploading instructional videos, Slide Recorder, UDL expected response formats vs. enforced video recording restrictions, inline timestamped video quizzes, and timed evaluations. |
| **[Chapter 4: Instructional Libraries, Teacher Response Library & ZIP Import/Export](Guide-Libraries-and-Content-Reuse)** | Teachers | Using all 5 Libraries (Class, Unit, Lesson, Assignment, and Teacher Response), choosing **Link vs. Copy**, automatic linked-assignment splitting to protect started student work, concurrent Add to Library copies, and local-first `.zip` export/import with duplicate detection. |
| **[Chapter 5: Evaluating Submissions, Timestamped Feedback & Discussions](Guide-Teacher-Evaluation-and-Feedback)** | Teachers | Navigating Evaluation Studio, resizable left/right panel layout, student-grouped review cards, adding timestamped evaluation feedback (`M` shortcut, text, private notes, recorded or Library demonstration clips), Draft vs. Published feedback, submission locking, **Review done**, and discussions. |
| **[Chapter 6: Student Guide — Joining Classes, Completing Work & Reviewing Feedback](Guide-Student-Experience)** | Students | Joining a class by invitation link, organizing classes with personal tags and favorites, viewing lessons, recording/uploading video and written responses, taking inline video quizzes and timed evaluations, reviewing published timestamped feedback, and exporting/opening local **Student Class Archives**. |
| **[Chapter 7: Offline Mode, Sync, Background Activity, Media Retention & Troubleshooting](Guide-Offline-Sync-Activity-and-Troubleshooting)** | Teachers & Students | Local-first storage, automatic sync, release updates, exact Teacher & Student offline capability matrix, reading the **Activity** drawer and pending uploads, resolving save conflicts, media retention periods (60–730 days) and shared-media protection, and camera/browser troubleshooting. |

---

## How ClipResponse Is Organized (Mental Model)

ClipResponse separates **course structure**, **reusable content**, and **day-to-day teaching/learning** into three coordinated workspaces that you can keep open side by side in separate browser tabs:

| Workspace | URL / Entry Point | Who Uses It | Primary Purpose |
| --- | --- | --- | --- |
| **Classes** | `/classes` | Teachers & Students | **Teachers:** Create and organize Classes, Units, Lessons, and Assignments; set schedules, deadlines, grace periods, publication status, student access, and invitation links; launch embedded **Edit in Studio** for instructional authoring.<br>**Students:** View enrolled Published and Inactive classes, filter with personal **Favorites** and **Tags**, check schedules, and export local class archives. |
| **Libraries** | `/library` | Teachers | Four **Instructional Libraries** (**Class**, **Unit**, **Lesson**, **Assignment**) for building reusable templates you can **Link** or **Copy** into classes, plus the separate **Teacher Response Library** for reusable signed feedback clips and notes. Supports local-first `.zip` export and import. |
| **Studio** | `/studio` (or `/`) | Teachers & Students | **Teachers (Evaluation Studio):** Review student submissions grouped by student, leave timestamped video/text evaluation feedback, manage **Review done** status, and participate in lesson/assignment discussions.<br>**Students (Participation Studio):** Watch instructional videos, answer video quiz checkpoints, record/upload video responses, submit written work, participate in discussions, and review published teacher feedback. |
| **Activity** | **Activity** button in top bar | Teachers & Students | Account- and device-specific popup showing unresolved upload/sync errors, warnings, active video uploads, offline-queued items, and 24-hour completion history. |
| **Help Center** | `/help` (or Account Menu → Help) | Teachers & Students | Built-in searchable documentation cached for offline access. |

![ClipResponse Teacher Classes Workspace Overview](images/how-to-use/05-teacher-classes-overview.png)
**Highlighted callouts:** **(1)** Create a new class · **(2)** Add a class from the Class Library · **(3)** Filter by Favorites, All, Draft, Published, or Inactive · **(4)** Open embedded Edit in Studio authoring · **(5)** Activity status & Account menu

> **Important — One Authoring Editor vs. One Studio Tab:**
> - **Classes** and each of the four **Instructional Libraries** have their own independent editor lock — you can edit all five simultaneously in separate tabs. A second tab of the *same* workspace opens in **read-only** mode showing saved content only.
> - **Studio** allows at most **one active Studio tab** per signed-in account and browser profile across both teacher and student modes.

---

## Quick Start: Teachers (10-Minute Setup)

1. **Sign in with Google Chrome:** Open ClipResponse, sign in with your Google or Microsoft account, and select **Teacher (Teaching)** during onboarding (or switch via the **Account Menu** in the top-right corner). See [Chapter 1](Guide-Getting-Started-and-Account).
2. **Set your defaults:** Open the **Account Menu → Default submission settings** to set your default class timezone and default assignment deadline time (for example, `5:00 PM`).
3. **Create your first Class:** Go to **Classes**, click **Create class**, enter a title (such as *ASL 101 — Fall 2026*), and configure start/end dates, timezone, student comment preferences, and video retention (default: 60 days). See [Chapter 2](Guide-Teacher-Classes-and-Scheduling).
4. **Add a Unit, Lesson, and Assignment:** Expand the class row, click **+ Unit**, then expand the unit and click **+ Lesson** and **+ Assignment**.
5. **Author instructional content:** Click **Edit in Studio** on a lesson or assignment to open the embedded authoring editor in the same tab. Add written instructions (**Add instructions**) and record or upload an ASL instruction video (**Record instruction video** / **Upload instruction video**). For assignments, optionally add timestamped **Quiz** checkpoints. See [Chapter 3](Guide-Authoring-Content-and-Quizzes).
6. **Configure deadlines and restrictions:** Click an assignment's schedule date to set its **Due date**, optional **Grace period** (whole days), **Expected response format**, and any **Video recording restrictions** (continuous recording, timed video, or max attempts).
7. **Publish and invite students:** Switch the Class, Unit, and items from **Draft** to **Published**. Open the class's **Actions → Copy invitation link** and share the link with your students.
8. **Evaluate submissions:** Open **Studio**, select a student's video submission, press **Add feedback** (or `M`) to add timestamped written notes, private notes, or signed demonstration clips, click **Done**, and click **Publish** when ready for the student to see it. Mark the student **Review done** when finished. See [Chapter 5](Guide-Teacher-Evaluation-and-Feedback).

---

## Quick Start: Students (5-Minute Setup)

1. **Open your teacher's invitation link in Google Chrome:** Sign in with your Google or Microsoft account (choosing **Student** if asked), complete enrollment, and confirm you see the class in **Classes**. See [Chapter 6](Guide-Student-Experience).
2. **Organize your classes:** Star important classes with **Favorites** or apply personal **Tags** — these are private to you.
3. **Open an Assignment in Studio:** Click an open published lesson or assignment to open **Studio**. Read the warm-amber **Teacher instructions** card and check any expected response or recording restriction notices.
4. **Submit your work:** Click **+ Add response** to record or upload an ASL video response and/or submit a written response. For video quizzes, press Play and answer each checkpoint when the video pauses.
5. **Check upload status:** If you recorded a video or went offline, click **Activity** in the top bar to confirm your video finished uploading and is accepted by the server.
6. **Review your feedback:** Once your teacher publishes feedback, click the amber timestamp buttons below your video — playback automatically pauses at each timestamp and plays any attached teacher demonstration clip before resuming.
7. **Back up your work:** When you want a permanent personal copy, use **Export your work** from Student Classes to save a local `.clipresponse` archive file.

---

## Key Concepts Glossary

| Term | Plain-Language Definition |
| --- | --- |
| **Draft vs. Published** | **Draft** items (and everything inside them) are visible only to the author/teacher. **Published** items become visible to authorized students only when *every* parent above them (Class and Unit) is also Published. |
| **Due Date vs. Final Submission Date** | The **Due date** is the assignment's scheduled end date. The **Final submission date** is the due date plus any **Grace period** (in whole calendar days in the class timezone). Submissions between the due date and final submission date are accepted and marked **late**. |
| **Manual Closure** | A teacher action that stops new student submissions immediately without changing the assignment's due date or grace period. Stays closed until deliberately reopened. |
| **All Students vs. Selected Students** | Every new assignment defaults to **All students** (current and future enrollees). Switching to **Selected students** grants visibility and participation only to explicitly checked students. |
| **Expected Response Format (UDL)** | Instructional guidance (*Video only*, *Written only*, *Video and written*, or *Student's choice*). Following Universal Design for Learning, it is **never** enforced as a software lock — both video and written tools stay available. |
| **Video Recording Restrictions** | Software-enforced rules applied when recording a video: **Continuous recording** (no pausing), **Timed video recording**, and **Maximum attempts** (applies to the student's first video). |
| **Timed Evaluation / Timed Quiz** | An assessment with server-enforced timing and attempt limits. **Must be started online** so the server can verify the timer and remaining attempts. |
| **Link vs. Copy (Libraries)** | **Link** keeps a class item connected to a Library template (edits happen in the Library; class schedules/access stay local). **Copy** creates a standalone class item that never receives future Library updates. |
| **Linked-Assignment Splitting** | When a teacher edits protected instructional content (instructions, images, videos, quiz questions) in a Library item that is linked to an active class where students have already started, ClipResponse converts the original into a **Selected students** copy for started students and creates a linked sibling replacement for authorized not-started students (if still open). |
| **Timestamped Evaluation vs. Ordinary Comments** | **Timestamped evaluation** is formal teacher feedback displayed as chronological amber timestamp buttons directly below the video seeker, with optional attached clips and private notes. **Ordinary timestamped comments** appear as dot markers and can be added by teachers or students where discussion is allowed. |
| **Review Done** | A teacher-only checkbox/status per student and item in Teacher Studio that turns the student's group green and moves it below pending students. Independent of publishing feedback or locking submissions; automatically reopens if the student updates a published comment. |
| **Active vs. Inactive Class** | A published class past its end date stays **Active** (highlighted in amber) while any published assignment remains open. Once the end date passes and all published assignments are closed, the class moves to **Inactive** and freezes as a read-only snapshot. |
| **Saved Locally vs. Accepted by Server** | **Saved locally** means work is stored safely in your browser's IndexedDB on this device (not yet visible on other devices or to others). **Accepted by server** means synchronization succeeded and the new revision is stored in the cloud. |
| **Student Class Archive (`.clipresponse`)** | An encrypted, server-signed, read-only local snapshot of a student's own accepted submissions, returned feedback, and (only if explicitly enabled by the teacher and service) published instructional content. Stays on the student's device and opens offline in the Archive Viewer. |

---

## Prototype-to-Staging Screenshot Replacement Inventory

Every screenshot embedded in this guide lives in `images/how-to-use/` inside the wiki repository (`https://github.com/swanjohn99/aslVideoEval.wiki.git`). When you are ready to swap prototype screenshots for staging screenshots, replace each PNG file in place with the same filename — no Markdown edits will be needed.

| Filename (`images/how-to-use/...`) | Used In Chapter(s) | What to Capture on Staging |
| --- | --- | --- |
| `01-landing-page.png` | Ch. 1 | Public landing / sign-in portal (`/`) while signed out |
| `02-welcome-onboarding.png` | Ch. 1 | First-time user Welcome & role selection screen (`/welcome`) |
| `03-account-menu.png` | Ch. 1 | Top bar with Account Menu dropdown expanded (showing Teaching/Participating toggle, Settings, Help, Sign out) |
| `04-help-center.png` | Ch. 1, Ch. 7 | Built-in offline Help Center (`/help`) |
| `05-teacher-classes-overview.png` | Hub, Ch. 2 | Teacher Classes workspace (`/classes`) with an expanded class, unit, lesson, and published/draft assignments |
| `06-teacher-edit-class-dialog.png` | Ch. 2 | Edit Class modal showing dates, timezone, default deadline, student comment preferences, content downloads, and retention |
| `07-teacher-assignment-editor.png` | Ch. 2 | Edit Assignment modal (top section: title, schedule, due date, grace period, final submission date, start time) |
| `08-teacher-student-access.png` | Ch. 2 | Two-column Student Access dialog showing enrolled/granted vs. removed/no-access columns |
| `10-embedded-studio-authoring.png` | Ch. 3 | Embedded Studio Authoring opened via **Edit in Studio** from Classes |
| `11-assignment-settings-and-restrictions.png` | Ch. 3 | Edit Assignment modal (lower section: Expected Response Format and Video Recording Restrictions) |
| `13-instructional-library-overview.png` | Ch. 4 | Shared Instructional Library (`/library?type=units` or other type) with entries and ZIP export/import controls |
| `14-library-picker-link-vs-copy.png` | Ch. 4 | Library Picker modal opened from Classes showing **Link** vs. **Copy** choice |
| `15-teacher-response-library.png` | Ch. 4, Ch. 5 | Teacher Response Library (`/library?type=response`) for reusable feedback clips |
| `16-teacher-studio-overview.png` | Ch. 5 | Teacher Evaluation Studio (`/studio?view=teaching`) showing player, breadcrumb, and student-grouped discussion panel |
| `17-teacher-timestamped-feedback.png` | Ch. 5 | Teacher Studio Timestamped Evaluation panel with amber timestamp buttons below seeker, `Feedback at`, `Upload/Record/Add from Library`, `Text feedback`, `Private instructor note`, and `Done/Publish/Remove` |
| `18a-class-invitation-join.png` | Ch. 2, Ch. 6 | Student Class Invitation join page (`/invite?code=...`) |
| `18-student-classes-overview.png` | Ch. 6 | Student Classes workspace (`/classes` as student) with Published/Inactive filters, Favorites, and Tags |
| `19-student-studio-assignment.png` | Ch. 6 | Student Studio (`/studio?view=participating`) viewing an open published assignment |
| `20-student-feedback-review.png` | Ch. 6 | Student Studio reviewing published Teacher Timestamped Feedback in read-only mode |
| `21-student-class-archive.png` | Ch. 6 | Student Class Archive export / archive view |
| `22-activity-drawer.png` | Ch. 7 | Shared Background Activity popup open from top bar |
| `23-read-only-tab-banner.png` | Ch. 1, Ch. 7 | Secondary Classes (or Library) tab displaying the Read-Only mode banner |

---

**Start reading:** [[Chapter 1: Getting Started, Sign-In, Roles, Settings & Navigation|Guide-Getting-Started-and-Account]] →

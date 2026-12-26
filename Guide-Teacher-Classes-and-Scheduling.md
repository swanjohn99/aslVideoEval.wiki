# Chapter 2: Managing Classes, Enrollment & Scheduling (Teachers)

> **Screenshots note:** The screenshots in this guide were captured from the ClipResponse **prototype** environment and will be updated with staging screenshots later.

The **Classes** workspace is where teachers create and organize courses, configure class-wide policies, schedule units, lessons, and assignments, invite students, control per-assignment student access, and monitor ended or inactive classes.

---

## Table of Contents

1. [Classes Workspace Tour](#1-classes-workspace-tour)
2. [Building the 4-Level Course Hierarchy](#2-building-the-4-level-course-hierarchy)
3. [Configuring a Class in Edit Class](#3-configuring-a-class-in-edit-class)
4. [Publication & Student Visibility Rules](#4-publication--student-visibility-rules)
5. [Hierarchical Scheduling, Deadlines & Grace Periods](#5-hierarchical-scheduling-deadlines--grace-periods)
6. [Class Invitations & Student Access](#6-class-invitations--student-access)
7. [Active vs. Inactive Classes](#7-active-vs-inactive-classes)

---

## 1. Classes Workspace Tour

When you open **Classes** in Teacher mode, you see all of your classes in a clean, searchable outline.

![Teacher Classes workspace overview showing filters, search, and class columns](images/how-to-use/05-teacher-classes-overview.png)
**Highlighted callouts:** **(1)** Create a new class · **(2)** Add a class from the Class Library · **(3)** Filter by Favorites, All, Draft, Published, or Inactive · **(4)** Open embedded Edit in Studio authoring · **(5)** Activity status & Account menu

### Top toolbar controls

| Control | What it does |
| --- | --- |
| **Search (`Search classes, units, lessons…`)** | Filters your classes and expands matching units, lessons, and assignments by title. Also finds archived/inactive classes by title before opening them. |
| **Create class** | Creates a new draft class using your account's default submission timezone and deadline time. |
| **Add class from Library** | Opens your **Class Library** so you can add an existing class template as a **Link** (connected to the Library) or as an independent **Copy**. |
| **More..** | Opens links to **Slide Recorder**, **Lesson Library**, **Assignment Library**, **Teacher Response Library**, **Unit Library**, **Class Library**, and **Refresh workspace**. |
| **Save changes** / **Discard changes and reload** | Appear only when a class has unsaved or conflicted local changes. Normally, ClipResponse saves each class automatically when you complete an action. |

### Filters, favorites, date navigation, and tags

Directly above the class list, the organizer bar lets you slice your classes without altering their structure:

- **☆ Favorites:** One-click toggle to show only starred classes. Favorites work independently of tags so you can combine them.
- **Status tabs (`All` / `Draft` / `Published` / `Inactive`):**
  - **All:** Shows every class across all statuses.
  - **Draft:** Unpublished classes hidden from students.
  - **Published:** Active published classes, including future published classes and ended classes that still have open published assignments.
  - **Inactive:** Ended classes whose published assignments are all closed.
- **Year jump buttons & `Enter date range`:** Jump quickly to a class end year or filter to classes whose scheduled end date falls between a **From** and **To** date.
- **Tags:** Expand the **Tags** disclosure to filter by custom tags (with **Clear tags** and **Clear filters** shortcuts).

### Table columns

| Column | What it displays |
| --- | --- |
| **Name** | Clickable sort header. Shows the class/unit/lesson/assignment icon, title, quick rename button (`✎`), tags, and expand/collapse chevron (`›`). |
| **Students** | On class rows, shows enrolled student count (e.g., `N students`). On assignment rows, shows `All students` / `All N students` or `G of N students`. Clicking either opens the **Student access** panel directly. |
| **Schedule** | Clickable sort header. Shows the start and end/due date range, inheritance hints (when dates come from a parent), and opens the editor when clicked. |
| **Status** | Clickable sort header. Shows `Draft`, `Published`, `Inactive`, or an amber open-assignment reminder when an ended class still has open published assignments. |
| **Actions** | Primary quick actions (such as publishing, **Edit in Studio**) plus the **`More ▾`** menu for class, unit, lesson, and assignment administration. |

> **Note:** Teacher changes save **automatically per class** as soon as you finish an action (clicking **Done** in an editor, toggling a favorite, publishing/unpublishing, reordering, copying, or confirming a deletion). Typing inside a field never triggers partial saves mid-edit.

---

## 2. Building the 4-Level Course Hierarchy

Every course in ClipResponse follows a clear four-level outline:

```text
Class
 └── Unit
      ├── Lesson       (instructional content + optional public or private discussion)
      └── Assignment   (instructional content + private student responses, deadlines, recording rules, & optional video quiz)
```

### Creating and organizing items

1. Click **Create class** to add a new class (it starts in **Draft**).
2. Expand the class row (`›`) and add one or more **Units** (either brand new or from your **Unit Library**).
3. Expand a unit and add **Lessons** and **Assignments** (new or from your **Lesson Library** / **Assignment Library**).
4. Use the row controls and **`More ▾`** menus to manage structure:
   - **Reorder:** Move units within a class or lessons/assignments within a unit to match your syllabus order. Pure reordering never breaks student work or triggers assignment splits.
   - **Copy:** Duplicate a class, unit, lesson, or assignment. Copying a class clears schedules and grace periods, starts the copy in **Draft**, gives it its own unique invitation link, and resets assignment access on the copy to **All students**.
   - **Download outline:** Export a readable class outline directly from the class menu for syllabus planning or record-keeping.
   - **Save to Library / Add to Library:** Save a class, unit, lesson, or assignment to the matching Library. Library entries keep instructional material (titles, instructions, videos, attachments, quiz questions, and default expected response format for assignments) while stripping class schedules, student lists, discussions, and student work.

### Deleting items & started-assignment protection

ClipResponse strictly protects student work against accidental deletion:

- **Unstarted items:** Confirming deletion of an unstarted lesson, assignment, unit, or class removes it normally. Deleting an unsaved new entry simply discards it locally.
- **Started assignments cannot be deleted:** Once any student has started an assignment (clicking into a written response, starting a recording, saving/uploading a video, answering a quiz checkpoint, starting a timed attempt, or saving a comment in the assignment thread), teachers **cannot delete** that assignment in Classes.
- **Deleting a parent (Unit or Class) that contains a started assignment:**
  - ClipResponse deletes every unstarted descendant outside the protected branch.
  - Every started assignment stays in its original place, and **every ancestor needed to reach it** (its Unit and Class) is retained in the tree with its original identity, access rules, and schedule intact.

> **Important:** Started-assignment protection prevents accidental data loss during course cleanup. If you intentionally need to remove a specific student's access and work from an assignment, use the **Student access** panel described in [Section 6](#6-class-invitations--student-access).

---

## 3. Configuring a Class in Edit Class

Open **Edit Class** from a class's **`More ▾`** menu (or by clicking its schedule). All changes in **Edit Class** apply when you click **Done** and discard when you click **Cancel** (except **Student access**, which opens its own panel where changes apply immediately).

![Edit Class dialog showing schedule, timezone, student comments, content downloads, and retention settings](images/how-to-use/06-teacher-edit-class-dialog.png)
**Highlighted callouts:** **(1)** Class title · **(2)** Class timezone and default deadline time · **(3)** Save class changes

### Every setting in Edit Class

| Section | Control | Behavior & Rules |
| --- | --- | --- |
| **Details** | **Class name** | The title shown to you and enrolled students across Classes and Studio. |
| **Schedule** | **Start date**, **End date (optional)**, **Duration** slider | Sets the academic window for the class. Units, lessons, and assignments inherit these dates when left blank. |
| **Class settings** | **Submission at** | Default deadline clock time for **newly scheduled** assignments in this class (e.g., `23:59`). Changing this leaves existing assignment deadlines untouched. |
| **Class settings** | **Timezone** | Sets the class's authoritative timezone (e.g., Eastern, Central, Mountain, Pacific, UK, IST, UTC). Applies to all students regardless of their device's location. |
| **Student comments** | **Allow video comments** / **Allow text comments** | Two independent checkboxes (both enabled by default). Control whether students can post new discussion comments, replies, and timestamped comments in lessons and assignment threads. **Does not affect** the main assignment **+ Add response** submission, required written/video submissions, quiz answers, or teacher instructions/feedback. Existing comments remain visible. When both are unchecked, ordinary student commenting is read-only. |
| **Student access** | **Manage student access…** | Shows the enrolled student count and opens the dedicated two-column **Student access** dialog without losing your unapplied Edit Class edits. |
| **Content downloads** | **Allow students to save instructional content** | **Off by default** and **not copied** into new classes. When checked, you must also check **I confirm I have the rights, permissions and institutional authorization to allow permanent copies.** Controls whether students can include your instructional material inside their personal **Export your work** archive (also requires service-side enablement). Turning this off later blocks new exports but cannot recall already-completed exports. Students can always export their own accepted work and returned personal feedback separately. |
| **Retention** | **Student video retention** | Choose **60 days** (default), **90 days**, **180 days**, **365 days**, or **730 days**. Governs how long student videos and attachments are retained on the server for this class. |

> **Note on media retention and shared files:** Identical files reused across classes or Libraries share one underlying stored copy while keeping each usage's permissions and expiration independent. Physical cleanup runs daily only after **all** retained usages (including Library entries and protected records) are released **and** a separate **7-day safety window** has passed. Text records, grades, and timestamps survive physical media cleanup.

---

## 4. Publication & Student Visibility Rules

ClipResponse separates **visibility** (controlled by Publication and Student Access) from **participation** (controlled by Schedules and Deadlines).

### Core visibility rules

- **Cascading parent publication:** Students can see a published lesson or assignment **only when every parent above it** (both its **Unit** and its **Class**) is also **Published**, and—for assignments—only when the student has assignment access.
- **Drafts stay hidden:** A **Draft** class, unit, lesson, or assignment—and everything inside it—is completely hidden from students.
- **Empty published items are valid:** A published lesson or assignment appears in both Teacher Studio and Student Studio even before you add instructions, videos, or comments.
- **Future published classes are read-only previews:** If you publish a class (or unit/lesson/assignment) with a **future start date**, it appears under **Published** and in Student Studio right away as a **read-only preview**. Students can view published instructional videos and text, but cannot submit responses, attempt quizzes, or post comments until the start time arrives.

### Publishing & Publish All

- Publishing a class, unit, lesson, or assignment whose **Start date** is blank automatically sets its start to the **current publication date and time** (sampled from the server when online, or estimated when offline), as long as that time fits within its parent's schedule. If it does not fit, the start stays inherited (or you are prompted to resolve the conflict).
- Existing start dates—including future start dates and dates kept through Draft and republish—are always preserved.
- **Publish All** publishes a class or unit together with its child items using the same start-date initialization rule.

### Unpublishing a started assignment

If you move a started assignment—or a unit or class containing a started assignment—back to **Draft**:

1. ClipResponse displays a **warning** reminding you that students have already started or submitted work and that unpublishing will hide the assignment from them.
2. Confirming moves the item to **Draft** and hides it from students on their next sync.
3. **Nothing is deleted:** All accepted student submissions, returned feedback, class memberships, the class invitation link, and per-assignment student access settings remain intact.
4. **Republishing** later restores visibility for the exact same enrolled students without requiring them to rejoin.

---

## 5. Hierarchical Scheduling, Deadlines & Grace Periods

ClipResponse uses a strict top-down schedule hierarchy so course dates stay consistent and predictable.

![Edit Assignment dialog showing schedule, start time, expected response format, video recording rules, and grace period](images/how-to-use/07-teacher-assignment-editor.png)
**Highlighted callouts:** **(1)** Assignment title · **(2)** Save assignment settings

### How hierarchical scheduling works

1. **Class timezone independence:** Every start date, start time, due date, and final submission date is interpreted in the **class's timezone**, regardless of where you or your students live.
2. **Parent boundaries constrain children:**
   - **Units** must start and end within their **Class's** effective start and end dates.
   - **Lessons and Assignments** must start and end within their **Unit's** effective start and end dates.
   - Equal start dates and equal end dates are allowed.
3. **Automatic inheritance:** Leaving a child's start or end date blank inherits its parent's effective boundary automatically (recursively up to the class). If no ancestor sets a boundary, that side is unbounded.
4. **Preventive calendar:** The built-in calendar crosses out dates that would violate a parent, descendant, or opposite-boundary rule and explains why in hover text (for example, naming the conflicting parent/descendant type and boundary date).
5. **No silent date shifting:** Changing a date never silently moves or truncates another stored date. If a conflict already exists, ClipResponse shows a clear save-blocking warning until you resolve it.

### Assignment start time (minute precision) & Daylight Saving Time

- **Classes, Units, and Lessons** use date-only controls (newly chosen start dates begin at local midnight in the class timezone, or at the parent's exact start instant if later on the same date).
- **Assignments** also provide a **Start time** clock (to minute precision in the class timezone), displaying a live preview (`Assignment opens: …`).
  - Editing **Start time** never alters the due date, grace period, or manual closure.
  - Clearing the assignment's start date clears the explicit start time and falls back to inheriting the unit's start date and time.
  - **DST handling:** If a chosen clock time occurs twice during a "fall back" transition, ClipResponse uses the **earlier** instant. If a chosen clock time is skipped during a "spring forward" gap, ClipResponse advances by the gap and displays the resolved time right in the editor.
- **Changing the class timezone:** Future scheduled dates and times keep their **local calendar date and clock time** in the new timezone (for example, Friday at 5:00 PM New York time becomes Friday at 5:00 PM Chicago time). Manual closures keep their original exact instant.

### Due date, Grace period, Final submission date, and Manual closure

| Term | How it works |
| --- | --- |
| **Due date** | The assignment's scheduled end date (subject to unit/class hierarchy). |
| **Grace period** | Whole nonnegative calendar days (`0`, `1`, `2`, …) in the class timezone, with no arbitrary maximum. |
| **Final submission date** | Calculated automatically as **Due date + Grace period**. Submissions turned in after the Due date and before the Final submission date are marked **late**. With `0` grace days, Final submission date equals Due date. A grace period (or individual extension) **may extend past both the Unit and Class end dates**. |
| **Manual submission closure** | You can close an assignment manually from its menu to stop new submissions earlier **without changing its Due date or Grace period**. Manual closure remains in effect across other schedule edits until you deliberately reopen the assignment. |

> **Tip:** If neither an assignment nor any ancestor above it has an end date, submissions stay open indefinitely until you set a due date or close the assignment manually.

### What students see before, during, and after the participation window

In Student Studio, the primary response button always reflects the student's exact participation status (with full date, time, timezone, and explanation on hover or keyboard focus):

| Window State | Student Studio Button | What students can do |
| --- | --- | --- |
| **Before effective start** | `Starts on [date] at [time]` *(disabled)* | Preview published instructions and instructional videos (read-only). No submissions, quiz attempts, or comments. |
| **During open window** | `+ Add response` *(enabled)* | View instructions, submit video/written responses, take video quizzes, and post allowed comments. |
| **After Final submission date (or earlier manual closure)** | `Ended on [date]` *(disabled)* | View published instructions, their own accepted work, and returned teacher feedback. No new submissions. |

---

## 6. Class Invitations & Student Access

ClipResponse uses **invitation links** for student enrollment (there is no manual add-by-email) and a unified two-column **Student access** panel for managing both class rosters and per-assignment access.

### Copying and sharing the Class Invitation Link

Every saved class has **one stable, unique invitation link** built from your active site address (copied classes each receive their own separate link).

1. Make sure the class is **Published**, **saved online** (no unconfirmed local edits), and that you are **online**.
2. Open the class's **`More ▾`** menu (or open the class's **Student access** panel) and click **Copy invitation link**.
3. Send the copied link to your students using your normal school email or messaging system.

> **Why is `Copy invitation link` disabled?**
> To prevent sharing broken or premature links, **Copy invitation link** is disabled when a class is in **Draft**, when you are **offline**, or when the class has **unsaved/unconfirmed edits**. Save and publish the class while online to enable it. (If you previously shared a link and later move the class back to Draft, students who open it see that the class is not open yet; the same link works again as soon as you republish.)

### How students join using your invitation link

![Class invitation enrollment page where students enter their coupon code to join](images/how-to-use/18a-class-invitation-join.png)
**Highlighted callouts:** **(1)** Enter invitation code (if required) · **(2)** Join the class

1. The student opens your invitation link in Google Chrome.
2. If signed out, they sign in with Google or Microsoft (and complete first-time onboarding if new) and are returned automatically to the class invitation page.
3. The page shows the **Class name** so the student can confirm they are joining the right class.
4. The student enters the **Coupon code** and clicks **Join class**. *(The **Pay by card** box currently shows **Coming soon** and collects no payment details.)*
5. On success, the student is enrolled once (re-opening the link later takes them straight to the class without re-entering a coupon) and clicks **Open class** to enter their Participating view.

### Managing students with the two-column Student Access panel

You can open **Student access** in three ways for both **Classes** and **Assignments**:
- Click the student count in the **Students** column (`N students` on a class row; `All students` or `G of N students` on an assignment row).
- Choose **Student access** from the row's **`More ▾`** menu.
- Click **Manage student access…** inside **Edit Class** or **Edit Assignment**.

![Two-column Student access panel showing No access on the left and Has access on the right](images/how-to-use/08-teacher-student-access.png)
**Highlighted callouts:** **(1)** Two-column Student Access list (No access vs. Has access) · **(2)** Close Student Access dialog

Notice the **`Changes apply immediately`** badge at the top: unlike **Edit Class** or **Edit Assignment**, actions inside **Student access** take effect on the server right away.

- **Left column (`No access` / `Removed`):** Students who are currently blocked, removed from the class, or not granted access to this assignment—each with a full-contrast name, email, and a **`Grant →`** button.
- **Right column (`Has access`):** Active students—each with a full-contrast name, email, `Started` / `Submitted` pills (on assignments), and a **`← Remove`** button.
- Both columns include independent search boxes so you can find students by name or email quickly.

### Assignment access modes: All enrolled students vs. Selected students only

Every new assignment (and every manual copy) defaults to **All enrolled students**. At the top of an assignment's **Student access** panel, you can choose:

| Mode | Who can see & submit | What happens when a new student joins the class |
| --- | --- | --- |
| **All enrolled students** *(default)* | Every currently enrolled student plus future joiners. | Automatically receives access. |
| **Selected students only** | Only students listed in the right-hand **Has access** column. | Appears in the left-hand **No access** column until you explicitly click **`Grant →`**. |

> **Tip:** Switching from **All enrolled students** to **Selected students only** keeps access for all currently enrolled students—only future joiners start in **No access**. If you want to assign a makeup task to just 1 or 2 students in a large class, click **`Remove all students`** first, then click **`Grant →`** on the specific students you want.

> **Note:** An assignment's access settings stay intact if you move it to Draft and republish it, or if a linked Library assignment updates. Saving to a Library strips student-specific access settings, and copying an assignment resets the copy to **All enrolled students**. (Exception: if a locked linked assignment automatically splits after a Library edit, both the preserved original and any sibling replacement switch to **Selected students only** so newly joining students require an explicit grant.)

### Removing vs. Restoring access (Critical differences)

Understanding the difference between removing a student from a **Class** versus removing a student from an **Assignment** is essential:

| Action | Confirmation required? | What happens to student work? | Can the student rejoin / be restored? |
| --- | --- | --- | --- |
| **Grant →** (Assignment or Class restore) | **No** (applies immediately) | Restoring class access restores access to **All students** assignments (leaving **Selected students** assignments as **No access** until granted). Granting assignment access after earlier removal starts fresh. | Yes—immediately active on the student's next sync. |
| **← Remove from a Class** | **Yes** | **Preserves** all past submissions and returned teacher feedback. Immediately revokes online class access. | **Blocked** from rejoining via the invitation link, **unless** you restore them from the **Removed** column (which clears the block). Other students can still use the same invitation link. |
| **← Remove from an Assignment** | **Yes** (with explicit destructive warning if the student has `Started` or `Submitted` work) | **PERMANENTLY DELETES** that student's submission, assignment comments, quiz progress, and teacher feedback/evaluations for that assignment! | If you click **`Grant →`** later, the student starts completely fresh—**deleted work cannot be recovered**. |

> **Warning:** Removing a student's access to an **assignment** permanently deletes all of their existing work and feedback for that assignment. Always check for the `Started` or `Submitted` badges and read the confirmation dialog carefully before confirming.

---

## 7. Active vs. Inactive Classes

ClipResponse automatically tracks when a published class reaches the end of its schedule so you never lose access to grading or late submissions.

### Ended classes with still-open published assignments (Amber indicator)

If a published class's **End date** passes while one or more published assignments are still open (for example, during a grace period, an individual extension, or an assignment with no end date awaiting manual closure):

- The class **stays Active** under the **Published** filter.
- In Teacher Classes, the class row, affected unit rows, and each still-open published assignment display an **amber highlight/indicator** and the count of open assignments to remind you to close them once submissions are complete.
- **Library synchronization and linked-assignment splitting stop** once the class end date has passed, keeping the class's instructional snapshots frozen against later Library edits.
- Eligible students can still submit work until each assignment's Final submission date or manual closure.
- As each open assignment's cutoff passes—or as you close it manually—the amber indicator clears automatically. (Draft units and draft assignments do not keep an ended class active.)

### When a class becomes Inactive

Once the class end date has passed **and** all published assignments in the class are closed (by reaching their Final submission dates or by manual closure):

- The class moves automatically to the **Inactive** filter and freezes as a self-contained snapshot.
- **What stays available:**
  - **Teachers** keep full access to accepted student work and evaluation in **Studio**.
  - **Students** can still view published material and their own returned feedback, and organize inactive classes with personal favorites and tags.
- **What becomes read-only vs. still allowed in Teacher Classes:**
  - Class administration—including schedules, settings, and **Student access** changes—becomes **read-only**.
  - You can still **Copy** the inactive class (which clears schedules and grace periods so the copy starts cleanly in **Draft**), **Save it to the Class Library**, or **Delete** unprotected items (started assignments remain protected).

---

**Navigation:** Previous: [[Chapter 1: Getting Started, Sign-In, Roles, Settings & Navigation|Guide-Getting-Started-and-Account]] | Hub: [[How to Use Guide|How-to-Use-Guide]] | Next: [[Chapter 3: Authoring Lessons, Assignments, Media & Quizzes|Guide-Authoring-Content-and-Quizzes]]

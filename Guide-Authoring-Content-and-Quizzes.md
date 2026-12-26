# Chapter 3: Authoring Lessons, Assignments, Media & Quizzes (Teachers)

> **Screenshots note:** The screenshots in this guide were captured from the ClipResponse **prototype** environment and will be updated with staging screenshots later.

This chapter walks you through creating rich, accessible instructional content in ClipResponse—combining ASL instructional videos, formatted text, pictures, downloadable files, assignment response settings, and interactive inline video quizzes.

## Table of Contents

- [1. Launching Embedded Studio Authoring](#1-launching-embedded-studio-authoring)
  - [Opening Edit in Studio from Classes or a Library](#opening-edit-in-studio-from-classes-or-a-library)
  - [Navigating Safely: Back Guards and Multiple Tabs](#navigating-safely-back-guards-and-multiple-tabs)
  - [When Edit in Studio Is Disabled](#when-edit-in-studio-is-disabled)
- [2. How Instructional Content Is Organized](#2-how-instructional-content-is-organized)
  - [Teacher Instructions vs. Class Discussions](#teacher-instructions-vs-class-discussions)
  - [Adding Multiple Text and Video Instructions](#adding-multiple-text-and-video-instructions)
  - [Adjusting the Authoring Layout](#adjusting-the-authoring-layout)
- [3. Rich-Text Editor, Pictures & Downloadable Attachments](#3-rich-text-editor-pictures--downloadable-attachments)
  - [Formatting Text and Attaching Files](#formatting-text-and-attaching-files)
  - [Automatic Picture Preparation Rules](#automatic-picture-preparation-rules)
  - [Waiting for Attachment Preparation Before Saving](#waiting-for-attachment-preparation-before-saving)
  - [File Privacy and Access Protection](#file-privacy-and-access-protection)
- [4. Recording & Uploading Instructional Videos](#4-recording--uploading-instructional-videos)
  - [Recording Directly in ClipResponse](#recording-directly-in-clipresponse)
  - [Uploading an Existing Video](#uploading-an-existing-video)
  - [Replacing a Lesson Video Safely](#replacing-a-lesson-video-safely)
  - [Recording ASL with Slides (Slide Recorder)](#recording-asl-with-slides-slide-recorder)
- [5. Assignment Configuration: Expected Response Format vs. Recording Restrictions](#5-assignment-configuration-expected-response-format-vs-recording-restrictions)
  - [Expected Response Format (UDL Guidance Only)](#expected-response-format-udl-guidance-only)
  - [Video Recording Restrictions (Software-Enforced)](#video-recording-restrictions-software-enforced)
  - [How Students See Assignment Notices](#how-students-see-assignment-notices)
- [6. Authoring Quizzes (Inline Video Quizzes & Assignment Quizzes)](#6-authoring-quizzes-inline-video-quizzes--assignment-quizzes)
  - [Inline Video Quizzes (Timestamped Checkpoints)](#inline-video-quizzes-timestamped-checkpoints)
  - [Assignment Quiz Questions, Limits, and Privacy](#assignment-quiz-questions-limits-and-privacy)
- [7. Timed Evaluations & Online Enforcement](#7-timed-evaluations--online-enforcement)
- [8. Timed Instructions vs. Ordinary Timestamped Comments](#8-timed-instructions-vs-ordinary-timestamped-comments)

---

## 1. Launching Embedded Studio Authoring

In ClipResponse, structural settings (class and unit organization, titles, `Draft` / `Published` status, schedules, student access lists, and assignment rules) live in **Classes** (or the **Instructional Libraries**). Instructional content—your ASL videos, written directions, pictures, downloadable handouts, and quiz questions—is authored inside **Embedded Studio Authoring** (`Studio · Edit`).

![Embedded Studio Authoring workspace showing Back to Classes, Assignment quiz controls, and the Teacher instructions panel](images/how-to-use/10-embedded-studio-authoring.png)
**Highlighted callouts:** **(1)** Return to Classes without reloading

### Opening Edit in Studio from Classes or a Library

Embedded Studio Authoring opens **in the same browser tab** where you are already working—so you never have to juggle extra authoring tabs or lose your place.

1. Open **Classes** (or any of the four instructional Libraries: **Class Library**, **Unit Library**, **Lesson Library**, or **Assignment Library**).
2. Find the lesson or assignment you want to edit.
3. Select **Edit in Studio** either directly on the item's row or inside the **Edit lesson** / **Edit assignment** dialog.
4. The workspace switches smoothly to **Studio · Edit**, displaying:
   - A clearly labeled return button (**← Back to Classes** or **← Back to Library**) in the top-left corner.
   - The item's type and status badge (for example, `ASSIGNMENT · DRAFT`) and title breadcrumb.
   - **Add to Library** and **Activity** buttons in the top-right corner.
   - The main content/quiz area and the collapsible **Teacher instructions** panel.

> **Tip:** You do not need to force a server save before clicking **Edit in Studio**, even for a brand-new local draft class or Library item. Your edits flow through the same automatic per-class or per-entry save pipeline as Classes and Libraries.

### Navigating Safely: Back Guards and Multiple Tabs

When you finish editing instructional content, select **← Back to Classes** (or **← Back to Library**), or press your browser's **Back** button. ClipResponse immediately returns you to your exact previous view—preserving your expanded tree, search text, tag filters, scroll position, and any pending work without reloading the page.

Both **← Back to Classes / Back to Library** and the browser **Back** button actively guard against losing work:

| Active Work in Progress | What Happens If You Click Back | What to Do |
| --- | --- | --- |
| **Active video recording** | Navigation is paused with a visible warning. | Stop and save or discard your recording, then go back. |
| **Unsaved text draft or quiz edit** | Navigation is paused with a visible warning. | Save or cancel your open composer, then go back. |
| **Foreground save in progress** | Navigation waits with a visible status message. | Let the save finish (usually a moment), then go back. |
| **Background video upload already queued** | Navigation is **allowed** safely. | Your queued video continues uploading in the background and can be monitored in **Activity**. |

> **Warning:** An in-progress camera recording cannot survive a full browser refresh (`F5` / `Ctrl+R`) or closing the browser tab. Always stop and save your recording before reloading or closing the window.

You can also keep **Evaluation Studio** (regular Studio for reviewing published student submissions and giving feedback) open in a separate browser tab while you author in Classes or a Library. When your instructional edits save and are accepted by the server, Evaluation Studio updates automatically in place without interrupting your video playback, selected student, or unsaved feedback.

### When Edit in Studio Is Disabled

In some situations, **Edit in Studio** remains visible so the layout stays predictable, but it is disabled (grayed out) with an explanation on hover or keyboard focus:

- **Saved-only reader tab:** You already have another tab open editing that same workspace (for example, a second **Classes** tab or a second **Lesson Library** tab). Close the first editor tab and reload the reader tab if you want to edit there.
- **Linked Library item inside Classes:** The lesson or assignment is linked to a Library entry (either directly or through a linked Unit or Class template). Edit the shared content at its original Library source instead, or detach it into an independent copy first.
- **Ended / Inactive class:** Once a published class has ended and moved to **Inactive**, its content is frozen as a read-only archive.
- **Blocked or conflicted save:** If the class or Library entry currently has an unresolved save conflict or rejection, resolve it first before editing its instructional content.

---

## 2. How Instructional Content Is Organized

### Teacher Instructions vs. Class Discussions

Lessons and assignments share one clean, unified content model:

- **Teacher instructions** are your study material—all instructional text, pictures, handouts, and ASL videos.
- **Class discussions and student responses** are the conversation and submitted work attached to that lesson or assignment.

Even though both use the same easy-to-read cards and rich-text/video player, ClipResponse keeps them clearly separated visually and functionally:

| Feature | Teacher Instructions (Study Material) | Discussion & Student Responses |
| --- | --- | --- |
| **Where they appear** | First, collapsible **Teacher instructions** group | Below instructions in the discussion thread |
| **Card color (light & dark themes)** | Warm amber cards | Cool slate-blue cards |
| **Corner label in main panel** | `Teacher` | `Teacher` (for teacher replies) or the student's name |
| **Travels to Library on Add to Library?** | **Yes** (along with quiz questions) | **No** (stays strictly inside the class) |
| **Can discussion edits alter instructions?** | Never | Never |

> **Note:** An **empty published lesson or assignment** (one with no text or video instructions yet) is still valid and visible to students as long as it and all of its parent units/class are published and the student has access. Schedules control *when* students can participate, not whether a published item is listed.

### Adding Multiple Text and Video Instructions

You are not limited to a single text box or a single video. You can add as many written instructions and instructional videos as your lesson or assignment needs:

1. In the **Teacher instructions** panel, select **+ Add instruction** (or **Add instructions**).
2. Choose whether to write text instructions, **Record instruction video**, or **Upload instruction video**.
3. Repeat to add additional clips—for example, a main ASL prompt video, a vocabulary breakdown video, and a written checklist with a PDF handout.
4. Notice the clear button labels:
   - Instructional authoring uses **Add instructions**, **Record instruction video**, and **Upload instruction video**.
   - Classroom discussion uses **Add comment**, **Record video comment**, and **Upload video comment**.

### Adjusting the Authoring Layout

On desktop computers, the navigation/instructions side column can be customized without interrupting playback or unsaved drafts:

- Select **Left** or **Right** at the top of the panel to move the **Teacher instructions** column to whichever side you prefer (default is **Right** at 35% width).
- Drag the vertical divider bar to resize the column wider or narrower.
- Your preferred side and width are remembered automatically in your browser. On mobile screens, the layout stacks vertically for comfortable reading.

---

## 3. Rich-Text Editor, Pictures & Downloadable Attachments

Every written instruction, student response, lesson comment, and teacher reply uses the same structured rich-text editor and viewer.

### Formatting Text and Attaching Files

1. Open a text instruction composer in **Studio · Edit**.
2. Type and format your directions using the toolbar (headings, bold, italics, lists, and clickable web links).
3. To add a picture or downloadable handout (such as a PDF, worksheet, or audio file), select **Attach file**—or paste or drag-and-drop the file directly into the editor.
   - **Supported raster pictures** appear inline inside the instruction text along with a download button.
   - **Other files** (PDFs, documents, audio, and other non-image files up to **50 MiB**) appear as clean downloadable attachment chips. ClipResponse intentionally serves non-image attachments as downloads rather than embedded viewers for security and reliability.

### Automatic Picture Preparation Rules

To keep pages fast and reliable for students on slower connections or school networks, ClipResponse automatically prepares every newly added picture in a background browser worker before uploading it:

| Rule | Behavior |
| --- | --- |
| **Maximum resolution** | Long edge is resized to at most **2560 px** (smaller images are never upscaled). |
| **Output format & quality** | Standard photos are encoded as **JPEG at 85% quality**. **PNG** and **WebP** images are encoded as **PNG** to preserve transparent backgrounds. |
| **Maximum output size** | **10 MiB** cap for pictures (**50 MiB** for non-image attachments). If the first pass exceeds 10 MiB, ClipResponse makes one stronger optimization pass (JPEG 42.5% quality, or halved dimensions for PNG). If it still exceeds 10 MiB, you receive a clear error asking you to choose a smaller image. |
| **Rejected image formats** | **GIF** (both static and animated), **APNG** (animated PNG), and **SVG** are rejected before upload—even if the file was renamed with a different extension. |
| **Animated WebP** | Converted to a static PNG with transparency preserved; ClipResponse displays a notice that animation was flattened. |
| **Existing saved images** | Already-saved content is never altered retroactively. |

### Waiting for Attachment Preparation Before Saving

While a picture or file is being prepared, ClipResponse protects you from accidentally saving incomplete instructions:

- A visible status message (`Preparing attachments…`) appears.
- **Save**, **Publish**, and **Add to Library** buttons are temporarily disabled until preparation finishes.
- If you click **Cancel**, **Discard**, or switch to another item while preparation is running, ClipResponse cleanly cancels the in-flight preparation so the file is never inserted into the wrong instruction box.
- Once preparation finishes (or if you cancel it), Save and Publish become available again automatically.

> **Important:** If you close the browser tab *while* a picture is still being prepared (before it finishes staging), select the file again next time you open the editor. Once staged, queued uploads retry automatically on reconnect and can be tracked in **Activity**.

### File Privacy and Access Protection

Every attached picture or file receives a unique, immutable ID and is checked independently by the server on every request:

- Only you (the teacher/owner) and **currently authorized students** enrolled in a class where that lesson or assignment is published and accessible can view or download the file.
- Simply knowing a link or copying text never grants unauthorized access to a protected attachment.
- Deleting a single lesson or copy never breaks copies of the same file still used in your Libraries or other active classes.

---

## 4. Recording & Uploading Instructional Videos

### Recording Directly in ClipResponse

ClipResponse is designed for smooth, camera-first ASL recording in **Google Chrome**:

1. Inside **Studio · Edit**, select **Record instruction video**.
2. If Chrome asks for camera or microphone permission, select **Allow**.
3. Position yourself in the camera preview so your hands, torso, and facial expressions are clearly framed and well-lit.
4. Select **Start recording**. A short countdown gives you time to get your hands in position before recording begins.
5. Sign your instruction, then select **Stop**.
6. Review your video in the preview player:
   - If you want another take, select **Re-record** (your previous unsaved take is discarded cleanly).
   - When you are happy with the clip, select **Save**.
7. Your video is saved immediately to your browser's local storage and begins uploading in the background. You can check upload progress any time by clicking **Activity** in the top-right corner.

### Uploading an Existing Video

If you already recorded an ASL lesson on your computer, tablet, or with Slide Recorder:

1. Select **Upload instruction video** in **Studio · Edit**.
2. Pick the video file from your computer.
3. ClipResponse stages the file locally and uploads it in the background while keeping your editor responsive.

### Replacing a Lesson Video Safely

Sometimes you need to re-record or update an instructional video in a **lesson** after students have already posted comments on it:

- ClipResponse allows you to replace a lesson's instructional video directly without deleting student discussions.
- Before replacing, a clear warning lets you know that timestamps from older comments may no longer match the new video's timing.
- After replacement, **all existing student and teacher comments remain visible**, and old timestamps are automatically marked as detached so clicking them will never jump to the wrong moment in the new video.

> **Note:** Replacing an instructional video on a **linked assignment** where students have already started working follows ClipResponse's automatic assignment-splitting protection. See [Chapter 4: Protecting Started Assignments](Guide-Libraries-and-Content-Reuse#4-protecting-started-assignments-automatic-linked-assignment-splitting).

### Recording ASL with Slides (Slide Recorder)

If you want to sign alongside a slide deck (for example, vocabulary slides, grammar visuals, or comprehension prompts), ClipResponse includes a companion **Slide Recorder** tool accessible from the **Classes** page (at `/slide-recorder/`):

1. Open **Slide Recorder** from Classes while signed in with your Google account.
2. Open your presentation slides in a browser tab. (For the smoothest window arrangement and keyboard shortcuts, you can install the optional ClipResponse Slide Recorder Chrome extension.)
3. Record your ASL signing alongside your slides.
4. When you stop recording, Slide Recorder encodes a silent **H.264 MP4** directly in your browser and **downloads the MP4 file to your computer**.
5. Upload that downloaded MP4 into any lesson or assignment using **Upload instruction video**.

> **Note:** Slide Recorder works completely locally in Chrome—recordings are never automatically uploaded to ClipResponse cloud storage until you choose to upload the MP4 into a lesson, assignment, or Library entry.

---

## 5. Assignment Configuration: Expected Response Format vs. Recording Restrictions

Assignment response options and recording rules are configured inside **Classes** (under **Edit assignment** → **Assignment options**), keeping the Studio instruction area clean and uncluttered.

![Edit assignment dialog showing assignment name, schedule, and Assignment options including Expected response format](images/how-to-use/11-assignment-settings-and-restrictions.png)
**Highlighted callouts:** **(1)** Expected response format (UDL guidance) · **(2)** Video recording restrictions (continuous, timed, max attempts)

To configure an assignment:

1. In **Classes**, locate the assignment and open **Edit assignment**.
2. Scroll to **Assignment options**.
3. Set the **Expected response format** and any optional **Video recording restrictions**.
4. Select **Done** to apply and save your changes.

### Expected Response Format (UDL Guidance Only)

Following **Universal Design for Learning (UDL)** principles, **Expected response format** tells students how you expect them to respond without ever locking them out of an alternative format if they need an accommodation or clarification:

| Option | Meaning for Students |
| --- | --- |
| **Video response only** | Guides students to submit a signed ASL video. |
| **Written response only** | Guides students to submit a written response. |
| **Video and written response** | Guides students to submit both a video and a written response (each part submits independently). |
| **Video or written response — student's choice** | Lets students choose whichever format works best for them. |

- **No software lock:** Both video and written response tools remain available to students regardless of this setting.
- **Travels with the Library:** Expected response format is the **only** assignment setting that travels with an Assignment Library entry as an inheritable default. You can still override it on an individual class occurrence without changing the Library entry.

### Video Recording Restrictions (Software-Enforced)

Unlike Expected response format, **Video recording restrictions** are actively enforced by ClipResponse when a student records a video response:

- **Continuous recording (no pausing):** Prevents the student from pausing and resuming mid-recording.
- **Timed video recording:** Enforces a maximum recording duration so students sign within the allotted time.
- **Maximum attempts:** Limits how many video recording attempts a student gets for their **first video response**.

> **Important:**
> - **Recording restrictions stay with the class**—they are never copied into Library templates.
> - **Attempt limits apply to the student's first video.** As a teacher, you can still accept that video or allow additional chances as video replies in the thread while preserving the original submission.
> - **Relaxing a restriction or increasing a time limit** never resets attempt history or automatically grants extra attempts.

### How Students See Assignment Notices

ClipResponse makes assignment expectations clear without cluttering the screen:

- **Above written instructions:** Both the **Expected response format** and any active **Video recording restrictions** appear prominently at the top of the center panel.
- **Over an instructional video:**
  - If **no** video recording restrictions are enabled, the video plays cleanly with no warning overlay.
  - If **one or more** video recording restrictions are enabled, a clear warning notice displays **over the instruction video thumbnail** before playback. As soon as the student presses **Play**, the notice collapses into a **slim one-line strip** above the video so the rules remain glanceable without blocking the signer.

---

## 6. Authoring Quizzes (Inline Video Quizzes & Assignment Quizzes)

Quizzes let you check comprehension directly inside an assignment—either paused at exact moments inside an ASL instructional video, or as structured questions in the **Assignment quiz** panel.

> **Important:** Quizzes are available on **assignments only—never on lessons**. Lessons focus on instruction and discussion without quiz questions or quiz attempts.

### Inline Video Quizzes (Timestamped Checkpoints)

An **inline video quiz** attaches questions to specific timestamps on your instructional video:

1. Open your assignment in **Studio · Edit** and add or select an instructional video.
2. Play or scrub the video to the exact timestamp where you want comprehension checked.
3. Select the option to add a **timestamped quiz question** at that moment.
4. Choose the question type:
   - **Multiple-choice:** Enter the question prompt, add answer choices, and mark the correct choice.
   - **Written (open-ended):** Enter the prompt for students to answer in text.
5. Save the checkpoint. Repeat at additional timestamps as needed.

**What students experience:** When a student watches the instructional video, playback **pauses automatically** at each checkpoint until they submit an answer. Submitting locks that checkpoint answer and unlocks the next section of the video.

### Assignment Quiz Questions, Limits, and Privacy

In the main **Assignment quiz** panel (shown in the screenshot in Section 1), you can also manage structured quiz questions and options:

- **Add quiz question:** Add multiple-choice or written questions to the assignment.
- **Preview quiz:** See how the questions will look to students before publishing.
- **Allow written response alongside quiz:** Let students include an additional written response with their quiz submission.
- **Retry limits & time limits:** Configure how many attempts or how much time students have to complete the quiz.
- **Clean keyboard & Escape handling:** Pressing **Escape** or selecting **Cancel** safely closes a question dialog or preview without erasing your already-saved questions.

> **Privacy safeguard:** Correct answer keys and private teacher notes are **never** sent to student browsers before authorized release. Additionally, when a student submits a quiz checkpoint answer, ClipResponse saves a snapshot of the exact question prompt and selected choice text at that moment—so your review remains accurate even if you adjust question wording later.

---

## 7. Timed Evaluations & Online Enforcement

ClipResponse supports offline work for untimed lessons, untimed assignments, and untimed video quizzes, but **timed work requires a live connection**:

| Activity Type | Works Offline? | Why |
| --- | --- | --- |
| **Untimed lessons & discussions** | Yes (cached material) | Syncs automatically on reconnect. |
| **Untimed assignments & untimed video quizzes** | Yes | Syncs on reconnect after verifying instructions did not change. |
| **Timed evaluations & timed quizzes** | **No — online required to start** | Requires an active internet connection so the server can accurately verify the timer and attempt count. |

If a student works offline on an untimed assignment and the teacher modifies or splits that assignment while the student is offline, ClipResponse **never** submits the student's work silently under changed instructions. Instead, on reconnect, it pauses submission, preserves the student's local draft, recording, or quiz answers, displays the latest instructions, and asks the student to contact the teacher or explicitly confirm before submitting.

---

## 8. Timed Instructions vs. Ordinary Timestamped Comments

Videos in ClipResponse support three distinct timestamped features. Knowing the difference helps you pick the right tool for teaching, discussion, or grading:

| Feature | Who Can Add It | Where It Appears | How It Plays Back |
| --- | --- | --- | --- |
| **Timed Instructions** | Teachers only (on instructional videos) | Chronological labeled timestamp buttons below the video seeker | Uses the clean evaluation-style viewer (read-only for students): pauses playback at the timestamp and plays any attached demonstration clip before resuming. |
| **Timed Evaluation Feedback** | Teachers only (on student videos in Evaluation Studio via **Add feedback** / **Done**) | Chronological labeled timestamp buttons below the seeker (separate from comment dots) | Pauses playback at published feedback timestamps; plays any attached teacher clip and resumes the main video when finished. |
| **Ordinary Timestamped Comments** | Teachers and students (where class comment preferences allow) | Small dot markers on the video timeline | Lets teachers and students annotate any video with text or video comments at a specific moment. |

> **Tip:** Both teachers and students can disable or enable video and text student comments at the class level in **Edit Class** (**Allow video comments** / **Allow text comments**). Those class comment preferences apply to ordinary comments and replies—they never block teacher instructions, teacher feedback, or required assignment responses and quiz answers.

---

← Previous: [[Chapter 2|Guide-Teacher-Classes-and-Scheduling]] | Hub: [[How to Use Guide|How-to-Use-Guide]] | Next: [[Chapter 4: Instructional Libraries & Content Reuse|Guide-Libraries-and-Content-Reuse]] →

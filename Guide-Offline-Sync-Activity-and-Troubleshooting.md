# Chapter 7: Offline Mode, Sync, Background Activity, Media Retention & Troubleshooting

> **Screenshots note:** The screenshots in this guide were captured from the ClipResponse **prototype** environment and will be updated with staging screenshots later.

ClipResponse is built **local-first**. Your drafts, class edits, and recorded ASL videos are saved safely on your device first and then synchronized with the server automatically. This chapter explains how offline mode works, how to monitor background uploads, how to resolve save conflicts, how long videos are kept, and how to fix common camera or browser issues.

## Table of Contents

1. [Local-First Storage & Automatic Synchronization](#1-local-first-storage--automatic-synchronization)
2. [Working Offline](#2-working-offline)
3. [Background Activity & Pending Video Uploads](#3-background-activity--pending-video-uploads)
4. [Workspace Saving, Conflicts & Discard (Classes & Libraries)](#4-workspace-saving-conflicts--discard-classes--libraries)
5. [Media Retention, Shared Media Protection & Local Storage Cleanup](#5-media-retention-shared-media-protection--local-storage-cleanup)
6. [Camera, Microphone, Browser & Troubleshooting Guide](#6-camera-microphone-browser--troubleshooting-guide)

---

## 1. Local-First Storage & Automatic Synchronization

### Account-Isolated Local Storage

ClipResponse stores cached class data, unsaved text drafts, queued workspace edits, and recorded or downloaded videos inside your browser's local storage (**IndexedDB** and **OPFS**).

- **Isolated by account:** Every local record, cached video, and Activity entry is separated by your signed-in account. Signing out or clearing data for one account never exposes another person's work on a shared computer.
- **Smart disk reuse:** Within your own signed-in account, identical cached or queued files can share one local copy on your device to save disk space. Removing one cached item never deletes local video bytes that are still needed by another cached item or a pending upload.

> **Important:** If you share a browser or switch accounts on the same computer, Classes may ask you to reconnect online before showing saved work. Always open Classes online with your own account and wait for **Ready for offline workspace editing** before going offline.

### Automatic In-Place Synchronization

While you are online, ClipResponse keeps your screen up to date automatically—you do not need to keep pressing **F5** or reloading the page.

- **In Studio (Teacher and Student):** ClipResponse automatically checks for new published comments, teacher replies, timestamped comments, instruction updates, schedule changes, quiz progress, evaluation locks, and published feedback.
- **Zero interruption:** Incoming updates appear in place without stopping video playback, interrupting an active recording, losing your comment scroll position, or erasing unsaved text drafts.
- **If an item is removed or access changes:** If a comment, video reply, or assignment you are currently viewing is deleted or your access is removed, ClipResponse shows a clear notice and moves you back cleanly without losing unsaved drafts.
- **In Student Classes:** Returning to the Student Classes tab silently refreshes your enrolled classes and personal tags.

### Progressive Backoff & Pausing on Inactive Items

To save battery and network bandwidth on Chromebooks and laptops, ClipResponse only runs automatic background checks when they are needed:

- **Active polling runs only when:** Your browser tab is visible and focused, you are online, you were recently active, you are not currently recording, and you are viewing an open, active, published item.
- **Automatic slowdown:** If nothing changes for a while, ClipResponse gradually checks less often (progressive backoff) and pauses after extended inactivity. As soon as you click, type, or new activity arrives, the normal check schedule resumes.
- **No continuous polling on inactive views:** Closed assignments, ended or inactive classes, historical assignment reviews, empty units, collapsed Teacher Studio navigation panels, local student archives, draft items, and Library views do not poll continuously. Instead, they check for updates when you return to the tab, reconnect, or reopen them.

### Manual Refresh & Automatic Release Updates

- **Manual Refresh:** If you want to check for updates right away, select the **Refresh** button in Studio or Classes. A manual refresh checks both for new data and for a newer version of ClipResponse.
- **Automatic release updates:** Whenever a new version of ClipResponse is deployed to the server, open browser tabs detect the update and reload automatically so your browser never sends outdated data to the server.
- **Your local work is protected during updates:**
  - If your browser has an older version open, the server rejects stale save requests instead of corrupting data.
  - Any pending unsaved changes on your device are preserved and reprocessed using the new app code before syncing.
  - Reloading the page (**F5** / **Ctrl+R**) recovers the app shell from the network when online, opens the cached workspace when offline, and **never clears your IndexedDB local work**.

---

## 2. Working Offline

ClipResponse monitors your internet connection continuously and shows clear text labels so you always know whether your work is local or synced.

### Status Indicators at a Glance

| Where You See It | Exact Status Text | What It Means |
| --- | --- | --- |
| **Studio header** | `Online` / `Offline` | Shows whether your browser currently has an internet connection. |
| **Studio save status** | `Cloud Save queued · local copy retained` | Your edit or video is safely stored on this device and will upload automatically when you reconnect. |
| **Studio publish status** | `Publish queued · local copy retained` | Your publish action is stored locally and waiting to sync with the server. |
| **Student Studio badge** | `Ready for offline use` | Videos for your current view are already saved locally with valid offline permissions. |
| **Classes workspace** | `Ready for offline workspace editing (page and assets cached)` | The Classes app shell is cached; you can safely edit cached classes offline. |
| **Classes workspace** | `Offline workspace not ready yet` | You have not opened Classes online yet on this device. Open Classes while online first. |
| **Classes / Library bar** | `Saved locally · Not synced` | Your edits are saved on this device but have not been confirmed by the server yet. |
| **Video player (offline)** | `This video is not saved on this device.` | This video was never cached on your device. Connect to the internet to watch it. |

### What Teachers and Students Can and Cannot Do Offline

> **Tip:** Before going offline (for example, before traveling or entering a room with weak Wi-Fi), open the pages and videos you need while online and wait for **Ready for offline workspace editing** (Teachers) or **Ready for offline use** (Students).

| Role | Can Do Offline (After Opening Online First) | Cannot Do Offline |
| --- | --- | --- |
| **Teachers** | • Edit cached Classes and Library items<br>• Organize tags and favorites<br>• Author text and video instructions in the workspace editor<br>• Queue edits and recordings locally | • Open Studio for the very first time without an already-open tab (initial Studio load requires internet)<br>• Copy class invitation links for unpublished or unconfirmed classes<br>• Check for new student submissions<br>• Confirm server-side publication |
| **Students** | • Watch videos already cached on the device<br>• Work on untimed ordinary assignments<br>• Answer untimed video quiz checkpoints<br>• Draft written responses<br>• Record video responses that queue locally | • Start a **timed evaluation** or **timed quiz** (must start online so the server can enforce the timer and attempt limit)<br>• Open videos or assignments never cached on this device<br>• Load Studio from scratch while offline |

### Saved Locally on This Device vs. Accepted by the Server

ClipResponse clearly separates local saves from server-confirmed saves so you never have to guess whether your work is final:

1. **Saved locally on this device:** Your browser stores drafts, queued class edits, and recorded videos in local storage (IndexedDB) for your signed-in account. **Other users and your other devices cannot see this work yet.**
2. **Accepted by the server:** Once you reconnect and synchronization succeeds, the server records the new revision. In Classes, the status changes to **All changes saved** with the confirmed timestamp and revision number.

### Offline Limitations & Edge Cases

- **Deadlines are enforced by the server clock:** Changing the clock on your computer or Chromebook cannot extend a due date, grace period, or manual closure. When you reconnect, the server checks the real deadline and current access rules.
- **Access changes take effect on reconnect:** If a teacher hides a class, removes your enrollment, or revokes access to a specific assignment while you are offline, those changes apply as soon as you reconnect. Revoked cached items are removed from your device, any currently open revoked assignment notifies you and closes cleanly, and queued offline writes stop retrying while preserving your unsent local drafts for manual recovery.
- **Timed evaluations and timed quizzes require starting online:** You cannot start a timed recording or timed quiz offline because the server must verify the start time and remaining attempt limit.
- **Sign-in expiration:** If your sign-in session expires while offline, queued uploads pause safely until you sign in again.
- **If an assignment changed or split while you were offline:**
  - When you reconnect, ClipResponse checks whether the assignment's instructions changed in place or whether the assignment was split into a newer version while you were offline.
  - ClipResponse **never submits your work silently under changed instructions**. Instead, it pauses submission, preserves your local recording, written draft, or quiz answers, and tells you to contact your teacher.
  - Before submitting preserved work under changed instructions, ClipResponse shows you the latest instructions and requires your explicit confirmation.

---

## 3. Background Activity & Pending Video Uploads

Whenever ClipResponse is uploading a video, syncing a class or Library copy, or waiting for your internet connection to return, you can check its exact status in the **Activity** popup.

### Opening the Activity Popup

1. Look at the top right corner of **Studio**, **Classes**, or any **Library**.
2. Select **Activity** next to your account initials. *(In Studio, **Activity** replaces the old standalone Settings button; local video **Settings** is now inside your account menu.)*
3. Press **Esc** or click outside the popup to close it at any time.

![ClipResponse Activity drawer showing background upload and sync status](images/how-to-use/22-activity-drawer.png)
**Highlighted callouts:** **(1)** Activity button in top bar · **(2)** Pending uploads, sync errors, waiting tasks & 24h history

> **Note:** The Activity popup is non-modal—it **never opens automatically**, **never resizes your workspace**, and **never interrupts video playback or recording**. Both teachers and students use the exact same Activity interface.

### How Items Are Ordered in Activity

Activity automatically sorts items by priority so you see problems first:

1. **Unresolved errors** (top) — Tasks that stopped and need your attention.
2. **Warnings** — Temporary issues such as a brief connection drop.
3. **In progress & waiting tasks** — Active uploads, pending Library copies, and unsaved classes waiting to sync.
4. **Recent completions** (bottom, collapsed by default) — Finished tasks from the last **24 hours**. Resolved history is automatically cleared after 24 hours.

### What Each Activity Status Means

| Status | Meaning | What You Should Do |
| --- | --- | --- |
| **In progress** | Your video or edit is actively uploading or syncing right now. | Keep the browser tab open until it completes. |
| **Waiting** | Your device is offline or waiting for an earlier step to finish. **Waiting is normal offline behavior, not an error.** | Wait for your internet connection to return; ClipResponse will resume automatically. |
| **Error** | Synchronization or upload stopped and needs your attention. | Read the message, reconnect or sign in if prompted, and select **Retry** (or replace the file if permanently rejected). |

### Retrying & Protecting Unfinished Uploads

- **Use Retry:** After reconnecting to the internet or signing back in, open **Activity** and select **Retry** on any paused or failed task.
- **Independent Library copies:** When you copy an item to a Library, each queued copy receives a short identifier in Activity so you can tell matching titles apart. If a copy stalls, select **Retry** for that item—do not click **Add to Library** again unless you want a duplicate copy.
- **Closing or dismissing never deletes your work:** Closing the Activity popup never cancels an upload, and dismissing an Activity notice **never deletes your saved local video or draft**.
- **Unfinished uploads are always protected:** Clearing completed local videos from your device storage skips unfinished uploads so queued recordings are never erased.

### Permanent Rejections vs. Temporary Pauses

Not every upload error is the same:

- **Temporary (transient) errors:** Network drops or brief server hiccups appear as warnings and automatically retry while you are online (or when you click **Retry**).
- **Sign-in pauses:** If your login session expires, uploads pause without losing data and resume once you sign in again.
- **Permanent rejections:** If the server permanently rejects a file (for example, an unsupported file type such as a GIF or animated PNG, or a file exceeding the size limit), automatic retries stop and no **Retry** button is shown for those rejected bytes. Your local file stays intact on your device so you can select or upload a replacement file.
- **Image preparation errors:** If a pasted or attached picture fails browser preparation before upload, ClipResponse explains the issue and asks you to reselect a replacement image.

### Recovering Media After a Local Save or Upload Interruption

If your internet drops right after you finish recording, or if a local save is interrupted:

- ClipResponse keeps the video bytes safely on your device and may display:
  > **Video retained on this device. Retry synchronization from Activity, then reopen this item.**
- **Do not clear browser data.** Reconnect to the internet, open **Activity**, select **Retry**, and then reopen the lesson or assignment once synchronization finishes.

---

## 4. Workspace Saving, Conflicts & Discard (Classes & Libraries)

In **Classes** and the four instructional Libraries (**Class Library**, **Unit Library**, **Lesson Library**, and **Assignment Library**), ClipResponse saves each class or top-level Library entry independently.

### Automatic Saving on Completed Actions

ClipResponse saves automatically whenever you **complete** an action—such as:

- Applying an editor change (clicking Save/Apply in a dialog)
- Toggling a favorite star
- Publishing or unpublishing an item
- Reordering units, lessons, or assignments
- Copying an item or confirming a deletion

Typing inside a text field does **not** send partial half-finished saves to the server mid-edit.

> **Note:** While rich-text pictures or attachments are still being prepared in the background, save, publish, and copy-to-library buttons temporarily pause with clear status text so incomplete content is never saved. You can still cancel or discard the edit at any time.

### Adding an Independent Copy to a Library

You can use **Save to Class Library** or **Add to Library** from Classes or an eligible Studio editor even if another browser tab currently owns editing for that destination Library:

- **Sync pending:** The copy is stored on your device. The editable destination Library tab shows it immediately with pending status; read-only tabs show it once the server confirms the save.
- **Other drafts stay untouched:** Adding a copy never saves or overwrites your other unsaved edits. (Finish any open instruction edit or pending video replacement before copying.)
- **If a local copy is rejected:** Review it in the editable Library tab and select **Discard local copy** to remove only that failed local copy without affecting your other edits.

### Understanding Workspace Save Statuses

| Status Text | Meaning | Recommended Action |
| --- | --- | --- |
| **All changes saved** *(with timestamp & revision)* | The server has confirmed and stored your latest changes. | Safe to close the tab or switch to another device. |
| **Saved locally · Not synced** | You are offline or the save is queued on this device. | Stay on this device until you reconnect, or click **Save changes** once online. |
| **Save not confirmed · Retry to verify** | The network dropped before the browser received confirmation from the server. | Click **Save changes** to retry safely—ClipResponse prevents duplicate writes. |
| **Conflict · Local changes retained** | Another browser or device saved a newer version of this same class. | Follow the conflict recovery steps below. |

### Resolving Cross-Device Save Conflicts

If you edit the same class on two different devices or browsers without syncing in between, ClipResponse detects the version mismatch, stops automatic saving for that class, and displays **Conflict · Local changes retained**.

**Why there is no automatic merge:** ClipResponse intentionally avoids automatic merging so it never silently overwrites newer schedules, mixes incompatible edits, or endangers accepted student work.

**How to recover safely:**

1. **Copy what you want to keep:** Your local edits remain visible in the editor so you can copy any text, titles, or settings into a note or another window.
2. **Load the latest server version:** Select **Discard local changes and load latest** on the conflicted class (or **Discard changes and reload** in the toolbar).
3. **Wait for reload to complete:** ClipResponse loads the newer server version successfully before discarding your local draft.
4. **Reapply and save:** Paste or reapply only the changes you still need, then confirm the status returns to **All changes saved**.

> **Warning:**
> - **Always wait for `All changes saved` before switching devices.** Local drafts and queued videos stay only on the device where you created them.
> - **Never clear browser site data or cookies** while you have unsaved edits (`Saved locally · Not synced`) or pending uploads in Activity. Clearing browser storage permanently erases unsubmitted local work.

---

## 5. Media Retention, Shared Media Protection & Local Storage Cleanup

### Server Retention Periods & Library Exemption

- **Default class retention:** Videos, PDFs, images, and attachments used in a class are retained on the server for **60 days** by default.
- **Teacher overrides:** Teachers can change a class's retention period to **90, 180, 365, or 730 days** in Classes settings.
- **Library exemption:** Instructional media stored in any **Library** is **exempt** from class expiration for as long as it remains in the Library.

### Shared Media Protection & the 7-Day Safety Window

ClipResponse uses **content-addressed shared storage** to protect media safely and efficiently:

- **One stored copy, independent permissions:** If the same video or attachment is reused across multiple classes or Library items, the server stores one underlying copy while keeping each item's ownership, permissions, feedback, annotations, and quiz questions completely separate. Sharing storage never lets another user see your private files.
- **Protected by every active usage:** Deleting one comment, removing one class, or letting one class expire removes only *that* usage's protection. The underlying file is **never** permanently deleted while any other active class, Library entry, protected historical record, or unfinished upload still needs it.
- **7-day safety window:** Daily physical cleanup permanently removes a file **only** after every retained usage has been released **and** a separate **7-day safety window** has passed.
- **Text and timestamps survive cleanup:** Even after expired media files are physically cleaned up, written comments, grades, timestamps, and logical assignment records remain intact.

### Extending Retention Before Physical Deletion

- If a class's media has expired, a teacher can extend the class's retention period (for example, from 60 days to 365 days) **before** physical deletion begins.
- When the new deadline moves into the future (or becomes indefinite) and the file has not yet started physical deletion, ClipResponse restores remote access and retention protection together.
- Once physical deletion has started or finished, extending the retention period cannot recover the deleted file.
- Ordinary text edits, grade changes, or viewing an item **never** extend media retention automatically.

### Clearing Local Cached Videos & Disposable Thumbnails

- **Freeing space on your device:** You can clear completed local cached videos from your device storage at any time (for example, on a school Chromebook with limited storage).
- **Pending uploads stay safe:** Clearing completed videos automatically protects unfinished uploads so queued recordings are never deleted.
- **Check retention first:** Before clearing completed local videos, remember that if a video's server retention period has already expired, you will not be able to download it again after removing your local copy.
- **Disposable local thumbnails:** Video preview thumbnails are generated locally on your device from videos you already have cached—browsing a list never downloads full videos just to create thumbnails. Thumbnails are isolated by account, show simple placeholders on a new device or after clearing cache, regenerate automatically when local video bytes are available, and never block saving, uploading, or playing a video.

---

## 6. Camera, Microphone, Browser & Troubleshooting Guide

### Supported Browser

ClipResponse's first release supports **Google Chrome**. Keep Google Chrome up to date on your Chromebook, Windows PC, or Mac for the most reliable ASL video recording, playback, and offline storage.

### Checking Camera & Microphone Permissions

If ClipResponse cannot see your webcam or microphone:

1. Select the **site settings icon** (sliders or tune icon) in Chrome's address bar directly to the left of the page URL.
2. Confirm **Camera** is set to **Allow** (and set **Microphone** to **Allow** if you record audio).
3. Save any unsaved written text on the page first, then **reload the page**.

### Fixing a Busy Camera or Black Video Screen

If your camera preview is black or shows a "camera in use" error:

1. **Close other apps and tabs using the camera:** Quit or close Zoom, Google Meet, Microsoft Teams, or any other browser tab that is currently using your webcam.
2. **Check physical privacy controls:** Open any sliding webcam shutter on your laptop and check Chromebook keyboard camera-privacy switches.
3. **Reconnect USB webcams:** If you use an external USB camera, unplug it, wait 3 seconds, plug it back in, and select it again in ClipResponse before recording.

### Safe Recovery After a Recording Interruption

If your recording stops unexpectedly or your Wi-Fi drops right after you finish signing:

1. **Do not clear browser data** and do not sign out.
2. Select **Activity** next to your account initials.
3. Check whether your video is listed as **Waiting** or **Error** (retained locally on your device).
4. Once your internet connection returns, select **Retry** in Activity to finish uploading your video.

### Multiple Tabs & Read-Only Mode Recovery

ClipResponse protects your work when you have multiple browser tabs open in the same Chrome profile:

- **Different workspaces can be open together:** You can keep **Classes**, each of the four **instructional Libraries** (Class, Unit, Lesson, Assignment), and **Studio** open at the same time in separate tabs. Each workspace has its own independent editor lock.
- **Duplicate tabs of the same workspace become read-only:** If you open a second **Classes** tab (or a second **Lesson Library** tab), the first tab keeps editing control and the extra tab opens in **read-only** mode showing only saved content. In read-only mode you can search, expand, browse, refresh, and export a Library `.zip`, but editing, **Edit in Studio**, saving, and importing a `.zip` are disabled.

![Read-only workspace tab banner in ClipResponse](images/how-to-use/23-read-only-tab-banner.png)
**Highlighted callouts:** **(1)** Editing controls disabled while in read-only mode

**How to switch editing to a read-only tab:**

1. Find and **close** the original tab that currently owns editing for that workspace.
2. Return to the read-only tab and **reload** the page (**F5** / **Ctrl+R**). It will automatically acquire editing rights.

**Single Active Studio Tab:**

- ClipResponse allows **at most one active Studio tab** per signed-in account and browser profile (across both teacher and student modes).
- If you open a second Studio tab directly, it displays a clear notice with a **Retry** button instead of conflicting with your open Studio session.
- Launching an item from Classes or a Library reuses your existing Studio tab whenever it is safe. ClipResponse will **never** navigate away from an active recording or unsaved work in Studio.

### Common Error Messages & Exact Solutions

| Message or Symptom | Cause | Exact Solution |
| --- | --- | --- |
| `This video is not saved on this device.` | You are offline and tried to play a video that was never cached locally. | Connect to the internet and reopen the item so the video can load. |
| `Video retained on this device. Retry synchronization from Activity, then reopen this item.` | A video recording finished locally, but upload was interrupted or queued offline. | Reconnect to the internet, open **Activity** next to your initials, click **Retry**, then reopen the item. |
| `Offline workspace not ready yet` | Classes was not opened while online on this browser before disconnecting. | Connect to the internet, open Classes with your account, and wait for **Ready for offline workspace editing**. |
| `Saved locally · Not synced` | Workspace edits are stored on your device but not yet confirmed by the server. | Reconnect to the internet (sync runs automatically) or click **Save changes**. Do not clear browser data. |
| `Save not confirmed · Retry to verify` | Connection dropped before the server's confirmation reached your browser. | Click **Save changes** once online to confirm the save safely. |
| `Conflict · Local changes retained` | Another browser or device saved a newer version of the same class. | Copy any local edits you want to keep, click **Discard local changes and load latest**, wait for reload, then reapply and save. |
| Read-only workspace banner (editing disabled) | Another tab in the same browser profile already owns editing for that workspace. | Close the original editor tab, then reload the read-only tab. |
| Duplicate Studio tab notice with **Retry** | Another Studio tab is already open for your account in this Chrome profile. | Switch back to your existing Studio tab, or close the other Studio tab and click **Retry**. |
| Attachment permanently rejected (no **Retry** button) | Unsupported format (such as GIF or APNG) or file size exceeds server limits. | Remove the rejected attachment and select a supported replacement file (such as PNG, JPEG, WebP, or PDF). |
| Submission paused after reconnecting (assignment changed/split) | Your teacher updated instructions or the assignment split while you were offline. | Do not delete your local work. Review the updated instructions or contact your teacher before confirming submission. |
| Camera blocked or black screen | Chrome permission denied, another app is using the camera, or privacy shutter is closed. | Set **Camera** to **Allow** in Chrome site settings, close Zoom/Meet, check the physical shutter, and reload. |

### Accessing the Built-In Offline Help Center (`/help`)

ClipResponse includes a searchable, built-in **Help Center** at `/help` that works **even when you are offline** once cached on your device.

1. Open **Help** from the ClipResponse navigation bar or account menu (or visit `/help` directly).
2. Browse topics by role (Teacher or Student) or use the search box to find step-by-step articles on offline mode, pending uploads, save conflicts, media retention, and camera troubleshooting.

![ClipResponse built-in Offline Help Center](images/how-to-use/04-help-center.png)
**Highlighted callouts:** **(1)** Search Help Center articles · **(2)** Browse topics by category · **(3)** Offline-cached article content

---

Previous: [[Chapter 6: Student Guide|Guide-Student-Experience]] | Hub: [[How to Use Guide|How-to-Use-Guide]]

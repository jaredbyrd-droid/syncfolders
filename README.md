Download **SyncFolders-0.2.4.dmg** to your install as an application on your Mac. Supports Apple Silicon only. 

# syncfolders
SyncFolders is a backup / recovery application for macOS, Apple Silicon only. You simply select the folder(s) to backup and the destination, then schedule the frequency and backup type.

**Quick Start**
Get your first sync running in five steps.
1 Install. Open the downloaded .dmg, drag SyncFolders onto the Applications shortcut, then launch
it. If macOS shows a warning the first time, right-click the app and choose Open → Open. (The app
is signed and notarized, so this only happens once.)

2 Grant Full Disk Access. SyncFolders needs permission to read and write your folders. Open
System Settings → Privacy & Security → Full Disk Access, turn on SyncFolders (use + to add
it if needed), then relaunch.

3 Create a task. Click the + button (top-right). Enter a Name, click Choose… to pick a Source and a
Destination folder, and pick a Mode — start with Update, which never deletes anything. Click
Save. (Save stays dimmed until the name and both folders are set; a line at the bottom tells you
what's missing.)

4 Preview. Click Run. SyncFolders scans both folders and shows exactly what it will do — new files,
updates, and any safe-deletes — grouped by type. Nothing has changed yet.

5 Approve & Run. Click Approve & Run, watch the progress, and you're done. The task list shows
the result of the last run.

**Sync Modes**
• Update (safest) — copies new and changed files and never deletes anything. The best default for
backups.
• Mirror — makes the destination an exact copy of the source. Files no longer in the source are
moved to the SafetyNet (not erased).
• Backup with Versions — like Update, but before overwriting a file it moves the old version into the
SafetyNet first, so previous versions are kept.

**The SafetyNet — nothing is ever hard-deleted**
• Any file Mirror would delete, or Backup would overwrite, is moved into a hidden _SyncSafetyNet
folder inside your destination instead of being erased.
• To restore: click the SafetyNet button (box icon) in the toolbar, choose the task, expand a run by its
date and time, and click Restore. If something already occupies that spot, the app refuses rather
than overwriting it.
• Retention (per task): Keep All, Keep Last N Runs (default 5), or a Size Cap. Old preserved runs
are pruned automatically after successful syncs.

**Triggers — when a task runs**
• Manual — run on demand with Run, or Run All from the toolbar.
• Scheduled — every N minutes, at fixed times each day, or Weekly on specific weekdays at a set
time.
• Real-Time — watches the source folder and runs automatically a few seconds after changes settle.
• Pause All / Resume All — from the menu bar icon, temporarily stop and restart every scheduled
and real-time task.

**Filters (per task)**
• Exclude patterns skip matching files (e.g. *.tmp, node_modules/**).
• Include patterns limit the sync to only matching files.
• Ignore hidden files (on by default).
• Limit maximum file size to skip very large files.
• Use content comparison (SHA-256) to compare by contents when timestamps are unreliable (e.g.
across different drive formats).

**Logs, Settings & Menu Bar**
• Logs (list icon) — every past run with its result; filter by task or status, and click Show in Finder to
open the detailed log file.
• Settings (gear icon) — default SafetyNet retention for new tasks, Launch at Login, and
run-completion Notifications.
• Menu bar icon — run any task, Pause All / Resume All, open the main window, or quit.

**Built-in Safeguards**
• Preview first — you always see exactly what will happen before anything changes.
• Mass-delete guard — if a Mirror task's source is empty or unreadable (e.g. a drive that didn't
mount), the run aborts instead of wiping the destination.
• Atomic copies — files are written completely or not at all, so a crash never leaves a half-written file.
• No network access — everything runs on your Mac; the app never touches the internet.

---
nodes: [operations/clipboard, operations/clipboard/conflicts, operations/create, operations/rename, operations/trash, operations/trash/restore, operations/delete, operations/undo, operations/archives, operations/drag-and-drop, operations/drag-and-drop/copy-or-move, operations/progress, operations/progress/jobs]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Everyday operations

Copy, move, rename, and delete files with familiar keys, or press Ctrl+Z to
undo.

## Copy, move, and paste

<!-- node: operations/clipboard, Copy and cut -->
<!-- node: operations/clipboard, Paste destination -->
<!-- node: operations/clipboard, Same-folder copies and Duplicate -->
<!-- node: operations/clipboard, Move to and Copy to -->
<!-- node: operations/clipboard/conflicts, Dialog -->
<!-- node: operations/clipboard/conflicts, Choices -->

1. Select files and press Ctrl+C to copy or Ctrl+X to cut (cut items show
   scissors).
2. Open the destination and press Ctrl+V (works with other Linux file managers
   too).

With one folder selected, Ctrl+V pastes inside it; otherwise into the current
folder. Pasting a copy into its own folder creates `report (1).pdf`; Ctrl+D
(**Duplicate**) skips the clipboard. Right-click for **Move to…** or
**Copy to…**.

When a name is taken, **File already exists** offers:

| Choice | Result |
| --- | --- |
| **Replace** | Overwrite a same-kind item |
| **Keep Both** | Add `name (1).ext` beside it |
| **Merge** | Combine folders, replacing same-named files; moved merges remove the source and cannot be undone |
| **Skip** | Keep the existing item and transfer the rest (several items) |
| **Cancel** | Transfer nothing |

**Apply to All** applies your choice to matching conflicts.

## Create and rename

<!-- node: operations/create, Starting creation -->
<!-- node: operations/create, Naming the new item -->
<!-- node: operations/create, New Folder with Selection -->
<!-- node: operations/rename, Starting a rename -->
<!-- node: operations/rename, Editing -->
<!-- node: operations/rename, Committing and cancelling -->
<!-- node: operations/rename, Renaming a run of items -->

Press Ctrl+Shift+N for a new folder, type a name, and press Enter. Right-click
for **New Folder** or **New File**. Ctrl+Alt+N (**New Folder with Selection**)
moves the selection into a new folder.

To rename, press F2 or Ctrl+R, or pause and click a selected name. Enter or
clicking outside saves; Tab and Shift+Tab save and move to the next or previous
item; Escape cancels. In local folders, a relative path like `notes/todo.txt`
creates folders and moves the item there. Names the drive cannot store, such as
`x:y` on FAT, are refused with a reason.

## Trash, restore, and delete

<!-- node: operations/trash, Moving to Trash -->
<!-- node: operations/trash, Locations without Trash -->
<!-- node: operations/trash, Browsing Trash -->
<!-- node: operations/trash/restore, Lookup and confirmation -->
<!-- node: operations/trash, Deletion confirmations -->
<!-- node: operations/delete, Entry points -->

Press Delete to move items to Trash without a prompt. To restore one, open
**Trash** in the sidebar, right-click it, and choose **Restore**; Strata shows
its original path first.

Press Shift+Delete or choose **Permanently delete** (**Delete without Trash** on
network shares) to delete permanently after confirming. This cannot be undone.

Good to know:

- Inside Trash, Delete always confirms and deletes permanently.
- Locations without Trash—such as `/dev/shm`, folders opened as administrator,
  or a FUSE mount that refused it—ask before deleting permanently.

## Undo a mistake

<!-- node: operations/undo, Keys -->
<!-- node: operations/undo, History -->
<!-- node: operations/clipboard, Undo -->

Press Ctrl+Z to undo the last file operation; Ctrl+Shift+Z or Ctrl+Y redoes it.

| You did | Ctrl+Z |
| --- | --- |
| Move, cut, or Trash | Puts items back, and restores originals replaced by a move |
| Copy | Trashes the copies |
| Rename | Restores the old name |
| New folder or file | Trashes it |

The history holds 32 operations, shared by every window.

## Work with archives

<!-- node: operations/archives, Extracting -->
<!-- node: operations/archives, Activation -->
<!-- node: operations/archives, Extraction output -->
<!-- node: operations/archives, Compressing -->

Double-click an archive, or right-click for **Extract here** or **Extract to…**.
One top-level entry lands under its own name; several land in a folder named
after the archive (`photos/` for `photos.zip`). Nothing existing is overwritten.

To create one, select items and choose **Compress…**. Pick **ZIP**, **7Z**,
**TAR.GZ**, or **TAR**; ZIP and 7Z can be **Password protected**.

## Drag and drop

<!-- node: operations/drag-and-drop, Drop targets -->
<!-- node: operations/drag-and-drop, Spring-loaded navigation -->
<!-- node: operations/drag-and-drop/copy-or-move, Choosing the action -->
<!-- node: operations/clipboard, Cross-device drop prompt -->

Drop items onto a folder, a sidebar place, a parent breadcrumb, or an existing
tab.

| Drop | Result |
| --- | --- |
| Same drive | Move |
| Another drive | **Copy or move?** asks |
| Holding Ctrl | Copy |
| Holding Shift | Move |

Hover a folder for 750 ms to open it mid-drag, or press Escape to cancel. Drop
images, text, or links from other apps onto local folders to save them. To skip
the cross-device prompt, set
**Settings → General → FILE TRANSFERS → Drag & drop to another device** to
**Always copy** or **Always move**.

## Follow progress in Jobs

<!-- node: operations/progress, Progress dialog -->
<!-- node: operations/progress, Deletion progress -->
<!-- node: operations/progress, Cancellation -->
<!-- node: operations/progress/jobs, Dashboard -->
<!-- node: operations/progress/jobs, Cancellation -->

Operations lasting past 350 ms, or touching 16 or more items, show progress.
Copies, deletions, and compression use a bottom-right card while you browse; X
cancels, and permanently deleting one large local folder shows a live `N items
deleted` count. Moves, extraction, and restores use a progress dialog;
**Cancel** stops them. Completed changes stay done.

[Custom actions](actions.md) run in **Jobs** (reopen from the footer, such as
`1 job running`). **Details** shows output; **Cancel** stops a job; Escape
hides Jobs.

**Full detail:** [Archives reference](../reference/archives.md),
[Creating files and folders](../reference/keyboard-navigation.md#creating-files-and-folders),
and [Jobs and cancellation](../reference/custom-actions.md#jobs-and-cancellation)

---
title: Operations sweep
reviewed_at: 53fbf4034631a59da34fa904a63e5d319ac5734d
triggers: [crates/strata-fs/src/services/operations.rs, crates/strata-fs/src/services/operations/**, crates/strata-fs/src/services/file_source.rs, crates/strata-fs/src/services/file_source/tests.rs, crates/strata-fs/src/adapters/local_operations.rs, crates/strata-fs/src/adapters/local_operations/tests.rs, crates/strata-fs/src/adapters/local_operations/tests/paths.rs]
tools: [docs/testing.md, docs/trash-restore-testing.md, docs/archives.md, docs/filesystem-compatibility.md, scripts/fslab, scripts/generate-fixture.sh, scripts/qa-mutation.sh, tests/qa/fixtures/content-encrypted.7z, tests/qa/fixtures/file_drag_source.py, tests/qa/mutations]
---

## Scope

Everything that changes files on disk from the browser: New Folder and New File, inline rename with typed paths, copy, cut, and paste with their name conflicts and their exchange with other file managers, Move to and Copy to, Send to, drag and drop with its copy-or-move policy, column autoscroll, and content drops from other applications, filesystem-safe placement, copying, identity, and name fixing, releasing open files, leftover recovery, Trash with restore, Empty Trash, the flight animation, and FUSE refusals, permanent deletion with its dissolve, archives with RAR and archive preview, operation progress with the dock and the job queue, and undo and redo across all of them.

Left to other sweeps: pointer gestures and selection before a drag starts, the sidebar Trash row as a place to navigate to, file drops onto breadcrumbs, the modal dialog shell, rendering of archive members in the preview panel, the devices Send to lists, provider destinations inside Send to…, folder reloads after operations, and the 10xer-mode key variants.

## Setup

- A fixture tree with mixed names: Unicode, a non-UTF-8 name made with `printf 'bad\xff.txt'`, a 255-byte name, two names differing only by case, dot-prefixed files, a symlink, a read-only folder (`chmod 555`), and an empty folder.
- A second filesystem. `/dev/shm` serves cross-volume drops, Trash-unsupported paths, and copy-or-move prompts. Free-space refusals need a small tmpfs (`mount -t tmpfs -o size=8m`); skip those probes and say so when no mount is available.
- A filesystem without `RENAME_NOREPLACE`: a loop image made with `mkfs.ntfs -F`, mounted with `ntfs-3g -o permissions` so modes apply. `/dev/shm` and tmpfs support the flag.
- Run the ntfs-3g probes as a non-root user, so mode `0000` blocks reads. Skip them and say so when ntfs-3g is unavailable.
- `scripts/fslab/fslab.sh up` starts a privileged container with NFS, SMB, sshfs, vfat, exFAT, ntfs3, ntfs-3g, exfat-fuse, and casefold mounts; `fslab.sh probe` reports what each supports. Skip lab probes and say so when Docker cannot run privileged.
- A real USB stick formatted vfat, and one exFAT, for flush and unplug probes; the lab's loop devices live in RAM.
- An sshfs mount without `default_permissions` and an rclone mount, for FUSE Trash refusals and folder and file placement. The lab has no rclone; skip those probes and say so when `rclone` is not installed.
- A local rclone mount needs no cloud account: `rclone serve webdav /tmp/lab/remote --addr 127.0.0.1:18203`, then `rclone mount ":webdav,url='http://127.0.0.1:18203',vendor=rclone:" /tmp/lab/mnt --vfs-cache-mode full --cache-dir /tmp/lab/cache --tpslimit 6 -v --log-file /tmp/lab/rclone.log`. The `--tpslimit` keeps uploads pending after a copy ends. Unmount with `fusermount3 -u`.
- An Android phone paired with KDE Connect, whose filesystem `kdeconnectd` mounts with sshfs at `/run/user/<uid>/<device-id>`. The lab's sshfs allows links; skip those probes and say so without a phone.
- For fcitx5 rename probes and Wayland drag probes, a host run with `STRATA_QA_HOST=1`, and `STRATA_QA_DISPLAY=wayland` for the drags. See `docs/testing.md` "Wayland and input methods (host runs)". It needs the owner's consent, and `sway`, `swaymsg`, and `grim` for Wayland.
- A 9p or virtiofs share and a mergerfs pool, for deletion wording and folder copies. The lab has neither; skip those probes and say so when unavailable.
- A holder for open files on the NFS, SMB, and sshfs mounts: `less` or `tail -f` run from a terminal app, and the same run as a plain process outside any app unit.
- A large tree from `scripts/generate-fixture.sh` for progress, cancellation, and Empty Trash measuring.
- Archives built with system tools in ZIP, 7Z, TAR, and TAR.GZ; `tests/qa/fixtures/content-encrypted.7z` for passwords; hostile archives under `/tmp` with a `../` member, an absolute-path member, a symlink member pointing outside, and a header that lies about its size. RAR needs `rar` on PATH or a sample from `tests/fixtures/rar/`.
- A second local user (`useradd`) to own pre-created paths, and a Python Action that sleeps 30 s.
- Two windows of the same build for cross-window paste, undo, and progress dock checks.
- For content drops, Firefox and a Chromium-based browser, plus `tests/qa/fixtures/file_drag_source.py`, which offers raw MIME content from a separate process. Serve the dropped addresses from a local HTTP server and read its log; no request may arrive.
- A desktop session running `gvfsd` for `trash:///` listings. The pinned test container sets `GIO_USE_VFS=local` and cannot browse Trash.
- For administrator probes, GVfs's `admin` backend (`gvfsd-admin`), a polkit agent, and a root-owned `0700` folder opened through `admin://`. It holds files, a subfolder, and names shared with a Home folder. The pinned container has none of these; skip those probes and say so.
- Verify every operation on disk with `ls -la`, `stat`, and `cmp`, never in the listing alone. Watch the log for GTK criticals during dialogs and animations.
- `tests/qa/mutations/` holds deliberate defects the QA scenarios must catch; `./scripts/qa-mutation.sh drag-and-drop` or `rename-caret` is evidence when those areas changed.

## Probes

- Run each operation in Columns, Icons, and List, from the item menu, the keyboard, and the background menu where offered; the result on disk must be the same.
- Repeat a destructive operation on a directory removed underneath Strata (`rm -rf` from a shell while the dialog is open).
- After each operation, press Ctrl+Z then Ctrl+Shift+Z and diff the tree against a `find -printf '%p %s %T@\n'` snapshot taken before.

### operations/create

- Create inside an empty folder, a read-only folder, Trash, a Ctrl+F result, and in a Columns pane that is not the last column; note which column the editor opens in.
- Create with a 255-byte name, a name ending in a space, and `.hidden` with hidden files off.
- Press Ctrl+Shift+N ten times quickly while earlier items are still in their editors; the `(n)` suffixes must stay unique.
- Press Ctrl+Alt+N in Columns with a selection in one column and keyboard focus in another, and with a selection of only hidden items after hidden files are turned off.
- On vfat and on an SMB share with POSIX extensions, take `new folder` with a file, then create there.
- Create in a folder whose names are near the length limit.

### operations/rename

- Commit by Enter, by clicking another item, by clicking the background, and press F5 while editing.
- Focus a second window mid-edit, then come back and press Escape.
- Mid-edit, switch input methods with Super+Space under IBus and Ctrl+Space under fcitx5.
- With the stem preselected, compose with fcitx5 in List and Icons, after Ctrl+R, and on Wayland with `GTK_IM_MODULE` unset.
- Leave an edit open while another window is active, then close the Strata window from the taskbar; read the name on disk.
- On a vfat or SMB mount, rename to a case-only variant, to a name holding a tab or a combining mark, and to `notes.`; then undo each.
- Rename to a name differing only by case, to an existing name, and to a 255-byte name, in each mode. Rename to a name containing `/` in an `smb://` folder.
- Rename an item at the edge of the viewport, in a column narrower than the name, and while a filter is active.
- Rename an image while its thumbnail is still loading; the thumbnail must follow the new name.
- In Columns, toggle Show sizes in Columns view while a rename editor is open, then commit and cancel.
- With hidden files off, rename a file and a folder to dot names in each mode. Then create a file there from a shell, and repeat with hidden files on.
- With airy spacing, commit a rename that stays visible, then click into another folder before the reveal ends.
- Create an item in a slot that is already visible, with the list scrolled partway.
- In Icons and Columns, scrolled to the bottom, rename a new file so it sorts near the top, then press Down twice. Repeat with Page Down, and with Up.
- Tab through a run of files where each new name sorts past its neighbour, in each mode. Then press Tab at the last item and Shift+Tab at the first after such a re-sort.
- Tab out of a name that collides with a sibling, in Icons and in a Ctrl+F result. Tab out of an invalid name and an emptied field. Note where the editor and the error dialog's focus land.
- Tab in a Ctrl+Shift+N new-folder name field, in 10xer mode, in the file chooser, in a Ctrl+F filter result, and across List group headers.
- Hold Tab in a 1,000-item folder so rows scroll in; press Down while the next row is still being allocated.
- In Columns, press Tab at the last item of a column whose child column is open, and Shift+Tab in a column scrolled sideways.

### operations/rename/typed-paths

- Type paths through a folder that is a symlink to a folder, and with the parent folder read-only.
- Type a path across a mount point, such as `usb/x` with a vfat stick mounted at `usb`, and one whose last part vfat refuses.
- Name a New File with a path in List, Icons, and a Columns pane that is not the last column.
- From the deepest Columns pane, name a new item `../x`, and rename a file there `../../x`.
- Rename into new folders, then into existing ones; undo and redo each, and redo from a second window.
- Type a path in a Ctrl+F filter result.
- Rename a folder whose child columns are open to `sub/name`, then press Ctrl+Z.
- Rename a folder and a file to a relative path onto `/dev/shm`, from a Ctrl+F result and from a Columns pane that is not the last column.

### operations/clipboard

- Cut, then navigate away, switch mode, restart Strata, and paste in a second window; cut styling must clear on completion and on cancel.
- Paste with the pointer parked over a different column than the keyboard cursor; the destination footer names the folder that receives the files.
- Copy a file, delete or hide the current folder from a shell, press Alt+Up in Icons and List, then Ctrl+V.
- Copy name and Copy path for a multi-selection mixing a non-UTF-8 name, an apostrophe, a `$`, and a space; read the clipboard with `wl-paste | od -c` or `xclip -selection clipboard -o | od -c`.
- Copy the path of a non-UTF-8 folder, and of a name holding a newline, from the location-bar crumb and from Properties. Paste each into a GTK file dialog and into Ctrl+L.
- Copy the path of a symlink to a folder and of an `sftp://` folder.
- Cut 50,000 files and paste them into another folder, with the clipboard holding native paths and `file://` URIs mixed.
- Cut one file in a large Columns folder, scroll it out of view and back, then copy 1,000 files and scroll again.
- Start a foreground Move to…, cancel it, then fail one, and run Extract here after each.
- Paste an image copied from a browser, and paste into a read-only folder.
- Move to… and Copy to…: reach the destination through the dialog's search, pick Trash, pick a remote location, and pick the source folder itself.
- On the ntfs-3g mount, copy a folder and cancel the moment the progress bar fills; list the destination's parent with `ls -la`.
- Drag a multi-selection onto another device in List and Icons. Dismiss the Copy or move? prompt with Escape and with a click outside it, then press Down.
- Drop onto another device from a Ctrl+F result and from the preview header, then answer the Copy or move? prompt by keyboard.

### operations/clipboard/conflicts

- Paste a folder over a folder, a file over a folder, and a folder over a file; take each choice with Apply to all, then cancel midway through a batch of 20.
- Keep both twice on the same source and read the suffix sequence.
- On vfat, paste `a:b` where `a_b` exists, then where both `a_b` and `A_B` exist; answer Keep Both on a cut-paste and undo.
- Replace and Merge on tmpfs, where Trash is unavailable; cancel midway, then list hidden `.strata-originals-*` and `.strata-merge-*` names.
- Merge without Trash on NFS while another program holds one replaced file open; then cancel a second such merge.
- After a Merge, edit one placed file, only `touch` another, then undo.
- On tmpfs and on `/dev/shm`, where Trash is unavailable, Replace a folder holding files, in List, Icons, and Columns, without pressing F5.
- In an `admin://` folder, paste by copy and by cut: a file over a file, a folder over a folder. Then a file over a folder, and a folder over a file. Then copy a file from it over a same-named Home file and answer Replace, then Keep Both.
- Paste a batch mixing file-onto-folder, folder-onto-file, and same-kind conflicts; answer the first with Replace and Apply to All, on tmpfs and on a vfat stick.
- On the undo prompt for a folder meeting a file, with nothing else to move, press Enter, keypad Enter, and Space before moving the pointer. Repeat in a second window and after Alt+Tab back.
- Cut a folder onto a same-named folder on `/dev/shm`, answer Merge, then list both parents. Repeat with Move to… and with one source file held open by another program.
- Move `a/Photos/Photos` into `a` by drag, cut-paste, and Move to…, then copy it. Repeat through a symlink to `a/Photos` and on a vfat stick.
- Move a batch of two folders and a file onto namesakes, answering Merge with Apply to All on the first prompt.

### operations/clipboard/send-to

- Send to a mounted USB stick, an unmounted one, and a full one; open the menu with no removable device attached.
- With a provider destination and no drive, open Send to…, plug a drive in, then let the provider withdraw its destination.

### operations/clipboard/file-manager-formats

- Copy and cut a non-UTF-8 name, a name holding a newline, 1,000 files, and an `smb://` file. Paste each in Nemo, Dolphin, and the Desktop Icons NG desktop.
- Fill the clipboard with a GNOME `cut` header beside the KDE flag `0`, with an uppercase `CUT` header, and with a trailing blank line, then press Ctrl+V.
- Cut in Strata, paste in Dolphin, then press Ctrl+V in Strata again.
- Paste a foreign cut whose source was moved or deleted after the cut.
- Cut in one Strata process and paste in a second one, then press Ctrl+Z in each.

### operations/drag-and-drop

- Drop onto the source folder, onto a descendant of the dragged folder, onto a read-only place, onto the sidebar Trash row, onto a tab header, and onto another window.
- Hover a folder until it spring-loads, move away before it opens, then let it open.
- Start a drag in Icons from caption whitespace and from tile content, and in List from an unselected row.
- Start a multi-selection drag in the large fixture folder in List, Icons, and Columns, and hover several folders before dropping.
- Drag a folder onto a sidebar place, a pane background, and another window that each hold a same-named folder, answering Merge.
- In Columns, open a folder's subtree three levels deep, then drag that folder from its icon and hold it over the deepest open descendant row.
- Drag a folder together with a file and hold them over a sidebar row pinned to that folder, and over the folder's Icons card.
- Pin a folder to the sidebar, then drag that folder alone from Columns, List, and Icons and hold it over its sidebar row.
- In List, press a metadata cell of a row inside a multi-selection and drag, with columns reordered so Name is not first.

### operations/drag-and-drop/content-drops

- From real Firefox and Chromium-based browsers, drag an image, a link, and selected text onto each target kind. Read the saved bytes with `cmp` and `file`.
- Drag a Firefox image and release it at once, without hovering, on a folder row.
- Drop a link whose host is an IDN name, and one whose host is about 250 bytes.
- Drop a link with a port and query, and one whose host starts `www.`.
- Drop text and an image on a tab showing a remote folder, and on a tab while a modal dialog is open.
- Drop onto an rclone or sshfs mount, and onto the ntfs-3g mount, then list the folder with hidden files shown.
- Drag a Chromium image over 64 MB, and an SVG image.
- Drop twenty texts in a row quickly into the same folder.
- Drop with Open folder after dropping files on, in Columns with a child column open.

### operations/drag-and-drop/column-autoscroll

- Drag to the right edge of a column strip wider than the window; autoscroll must stop when the pointer leaves the edge and when Escape cancels the drag.

### operations/drag-and-drop/copy-or-move

- Drop from `/dev/shm` to home and back under each preference value.
- Drop between two folders on a bind-mounted path to see which device the detection reports.
- Drag a selection from a folder with a mount point directly inside, the mount-point folder included, onto another device. Mount or unmount a device while hovering.
- Drop onto another device from a Ctrl+F result and from the preview header under Always copy and Always move.
- On a Wayland host run (`STRATA_QA_HOST=1 STRATA_QA_DISPLAY=wayland`), drag quickly onto a same-volume folder without a modifier, with Ctrl, and with Shift. Start from a row, a Ctrl+F result, and the preview header.
- On that run, drag a Ctrl+F result and the preview header onto another device under Always ask, and drop a file offered by `tests/qa/fixtures/file_drag_source.py`.
- Start a drag with Ctrl held, release Ctrl over the target, then drop.

### operations/filesystem-compatibility

- Build a folder holding `10:00`, `notes.`, `CON`, `aux.c`, `report?.txt`, a non-UTF-8 `caf\xe9.txt`, a symlink to `10:00` and a dangling symlink. Copy, move, undo and redo it onto every lab mount and a real stick, then extract it as a tar.
- Move a folder across disks while one shell loop appends to a file in it. Repeat while another loop renames a sibling into it.
- Move hard-linked files off an SMB share right after writing them, and off FAT within 2 s of saving them.
- Move a folder holding two hard-linked names from a real SMB share and from a vfat stick. Rewrite the later name, at the same size, within 1 s of starting.
- Copy a folder holding hard links, a FIFO, a socket, and a device node into a setgid folder.
- Copy a `0555` subfolder with `user.*` xattrs and a 1 GiB sparse file the same way.
- Pull the real stick during a copy and during a move's final flush; then list hidden `.strata-copy-*` entries on both sides.
- Pause `sftp-server` with `kill -STOP` during a move onto sshfs, resume after 30 s, and compare both sides.
- On the KDE Connect mount, paste a file, a symlink, and a folder holding a symlink; paste again, then move a file between two of its folders.
- On the KDE Connect mount and on the lab's sshfs mount as the test user, not root, paste into a `0555` folder, and move a file into it from elsewhere on the same mount.
- Paste onto a stick reached through two nested symlinks, and onto a bind mount of it.
- Move 300 files to a rotational USB disk and to an SSD; watch for "Writing to device…" and count files on arrival.
- Produce every report section in one transfer, in a narrow window, while a Send to notice is visible.
- On an SMB share, look up a folder under a second spelling so the client drops `serverino`. Then move a folder off the share and Replace a file on it.
- On a vfat stick, Replace a file after a remount between the prompt and the copy, so the kernel renumbers its entries.
- On the throttled rclone mount, copy a folder with nested subfolders and 50 files of 150 kB, then rename it while uploads are pending.
- On the rclone mount, Merge a local folder into a same-named folder holding a subfolder and a file. The incoming side adds a new nested subfolder.
- On the rclone mount, cancel such a Merge midway.
- On the rclone mount, move a filled folder between two of its folders, Replace a folder, and extract an archive. List hidden `.strata-*` names after each.
- On the rclone mount, cancel a folder copy midway and list the destination with hidden files shown.
- Copy a large folder onto the mergerfs pool and onto the rclone mount; list hidden names in each destination while the copy runs.
- Copy a folder through the gvfsd-fuse path (`/run/user/<uid>/gvfs`) of an SFTP location; list hidden names while it runs.
- On the rclone mount with `--vfs-cache-mode writes` and with `off`, rename several files one after another, then move and copy a file in. Check sizes in the backing folder after 10 s.
- On the rclone mount, paste a large file and create a file at its name from a shell while the copy fills its stage.

### operations/filesystem-compatibility/open-files

- Hold a file below a folder on NFS, SMB, and sshfs, and unlink it from a shell. Then Delete, Move to another disk, and Move to Trash the folder.
- Repeat with each holder from Setup, and with the holder owned by another user.
- Delete 50 held folders at once and time the wait.
- On SMB without and with POSIX extensions, rename and move a folder while a file below it is open in another program.
- Play a video in the preview and move its folder to another disk from a second window, on NFS and on a local disk.
- Start a Delete while a thumbnail of a large image in that folder is still loading.

### operations/filesystem-compatibility/leftovers

- Make each kind by hand: `.strata-originals-<uuid>/`, `.strata-merge-<uuid>/`, `.strata-copy-<uuid>`, `.strata-extraction-<uuid>`, an older `.strata-replaced-<uuid>`, `.strata-replacement-ab12Cd`, and `.strata-copy-notes`. Open the folder in Columns, List, Icons, the portal chooser, and a peek.
- Restore an originals folder whose names are taken by a file, a folder, and a symlink; restore a merge folder whose subfolders were deleted.
- Open the review, remove one item from a shell, then press Restore and Delete… on it.
- Close the folder before pressing Review on the card; reopen the same folder in a second window in the same session.
- Kill Strata with `kill -9` during a Replace on sshfs and on NFS, then open the folder.
- Open an `sftp://` folder holding leftovers.
- Unplug an ntfs3 stick during a Replace without Trash, then plug it in with udisks' default options and open the folder.
- Mount a vfat stick last written in a time zone to the west that holds a fresh `.strata-probe-*`.
- At corner roundness 200, open a review long enough to scroll and scroll to each end.

### operations/trash

- Trash from a Ctrl+F result, a multi-column selection, a second window viewing the same folder, and the file chooser (both menu and Delete). Try reaching `trash:///` in the chooser.
- Drop a `/dev/shm` selection on the sidebar Trash row.
- Delete a recursive Ctrl+F result selection mixing `/dev/shm` and home items.
- Delete in a read-only tmpfs mount.
- Open and Delete in folders whose first listed entry is a dangling symlink, or a symlink into a stalled or unmounted network mount.
- Under `gvfsd`, re-trash a restored non-UTF-8 name and delete it permanently from Trash.
- Trash the folder open in another window and watch how that window recovers.
- Watch for GTK criticals while the Trash pane refreshes during an open Restore or Empty dialog.
- Drop a link to a folder on a stalled or unmounted network mount onto the sidebar Trash row.
- At corner roundness 0 and 200, open the Shift+Delete, no-Trash, "Move N items to Trash?", and Restore dialogs with one item and with enough items to scroll; scroll to each end.
- In the Shift+Delete and `/dev/shm` no-Trash confirmations: Escape, backdrop click, Enter, and Tab order; confirm the payload still exists on disk.
- Leave a no-Trash and a "Move N items to Trash?" confirmation open while an extraction finishes and selects its folder, then cancel each.
- In Columns, delete the open folder while a transfer's cancel is pending, from a column scrolled sideways, and in a filtered column; cancel one deletion midway.
- Dismiss the Shift+Delete confirmation by backdrop click in a second tab, with the filter field open, and in each view mode; press Down after each.
- Shift+Delete a mixed selection of a folder link, a file link, a dangling link, and a socket; repeat with Delete in `/dev/shm`.
- Shift+Delete a link to a file link, a link to a folder link, and a file link whose target lives on a stalled NFS mount.
- Shift+Delete 60 items with file links, folder links, and dangling links both before and after the 50th row.
- Press 10xer `d` on 60 file links, then confirm while their rows still show "—".
- Shift+Delete on NFS, SMB, sshfs, virtiofs or 9p, a `fuseblk` drive, and a mergerfs pool; read each title and subtitle.
- Shift+Delete through a symlink alias into an NFS folder.
- In an `admin://` folder, press Delete, Shift+Delete, and 10xer `d` on a file and on a folder. Then drag one item onto the sidebar Trash row.
- In Columns, Shift+Delete the open folder from a column scrolled sideways and from a filtered column, confirming by Enter.
- In each view mode, confirm the `/dev/shm` no-Trash dialog by Right, then Enter, and the "Delete N items without Trash?" dialog on the sshfs mount by Enter; watch the deleted rows.

### operations/trash/restore

- Walk the Manual acceptance list in `docs/trash-restore-testing.md`.
- Restore a non-UTF-8 name under `gvfsd` into a folder holding a similar UTF-8 name; compare bytes with `ls --quoting-style=escape`.
- Restore after the original directory was renamed, deleted, replaced by a file, or replaced by a symlink pointing elsewhere.
- Restore a mixed selection where one original lives on an unmounted volume.
- Restore 200 items at once and cancel midway.
- Restore on the ntfs-3g and sshfs mounts, and from an exFAT stick's Trash into a folder on another disk, cancelling one copy midway.
- On vfat and ext4, Delete `notes.txt`, then create and trash another `notes.txt` from a shell within the same second, and press Ctrl+Z.
- With `GIO_USE_VFS=local`, undo a Replace on a USB stick whose `.Trash-$uid` is a symlink, then one owned by another user.

### operations/trash/empty

- Empty with Trash open in a second window, with a Restore dialog open, and while contents are still being measured; cancel at each stage.
- Empty a Trash holding a non-UTF-8 name and a 10k-entry folder.
- Empty a Trash of 150 files and non-empty folders trashed from an ntfs3 volume.
- Remove one trashed item from a shell while "Emptying Trash" runs.

### operations/trash/animation

- Trash with reduce motion on and off, with the sidebar hidden, and with the Trash row scrolled out of view; the animation must never delay the operation or move focus.
- Move to Trash 15 items, then a folder that takes about 350 ms; switch tabs during a quick one.

### operations/trash/fuse-refusals

- On sshfs without `default_permissions` and on rclone, Delete a file, a read-only file, and a selection spanning both mounts. List the mount roots with `ls -la`.
- After a refusal, open the same folder in a second window and in the file chooser, then reload each way: F5, the pane refresh button, the folder menu, chooser F5.
- Kill the sshfs process mid-delete, then Delete again; remount and Delete again.
- Pre-create an empty `.Trash-$uid` on the sshfs root, then Delete there and list the root.
- On sshfs and rclone, Delete a folder holding a subfolder the user cannot write to, then Delete a plain file in the same folder.

### operations/trash/delete-errors

- With root, make `to-delete/nested` mode `1777` and root-owned, holding a root-owned `blocked.txt`; as the user, Delete, then Shift+Delete, `to-delete`.
- Delete a folder whose blocked entry is reached through a symlinked subfolder, then one opened through a symlinked parent alias.
- Shift+Delete nine or more folders that each hold a blocked file, and read which Show in Folder label appears.
- Click Show in Folder after the blocker's folder was renamed from a shell, and after navigating the tab away during the click.
- Fail a deletion slow enough to dock, then use Show in Folder from its error dialog while another tab is active.
- Fail a delete on a blocker below an NFS folder, then stop the NFS server before the dialog opens.

### operations/delete

- In an `admin://` folder, Shift+Delete a folder holding a nested entry root cannot remove, such as a file made immutable with `chattr +i`.
- Shift+Delete with no selection in each mode, inside a read-only folder, and on a selection mixing Trash and non-Trash items reached through search.
- Delete a 10k-entry folder, cancel at about half, and count what remains.
- Shift+Delete a deep tree on a rotational USB disk while a shell loop renames one of its subfolders.
- Permanently delete one large folder on an SFTP or SMB mount, and one large folder inside Trash; watch the progress until it ends.
- Shift+Delete one folder whose deletion takes 250 to 350 ms.
- Shift+Delete one NFS folder that already holds a `.nfs…` file another process keeps open. While the delete waits, compare the count shown with `find | wc -l` taken beforehand.
- On SMB and NFS, Shift+Delete a tree of 200 siblings where one nested folder holds an open file. Meanwhile, `chmod 000` another sibling from a shell. Read which error the dialog names and list what remains.
- Shift+Delete a selection inside Trash while a shell removes one of its items from `~/.local/share/Trash/files`.
- Move a folder holding a file that cannot be unlinked to another device, and cancel a copy into such a folder; read each error.
- Shift+Delete one large folder on an SFTP mount and read the count until it ends.

### operations/delete/dissolve

- Shift+Delete 15 items, then a folder that takes about 350 ms; switch tabs or view mode during a quick one.
- Shift+Delete 1 to 15 rows above other rows in each mode and watch whether deleted rows vanish and reappear before the dissolve.
- Start a second Shift+Delete while the first dissolve plays, then click a row.
- Shift+Delete the last items of a folder in Columns while a sibling column is open.

### operations/archives

- Compress a selection with hidden files, a symlink, a non-UTF-8 name, and an empty folder in each format. List each result with `unzip -l`, `7z l`, and `tar tvf`; compare entries, modes, and mtimes.
- Extract each format into an empty folder, a folder with a same-named entry, and a read-only folder; the destination must be clean after each refusal.
- Extract a 7Z, a TAR, and a TAR.GZ whose header understates a member's size, and ones that overstate it.
- Fill the small tmpfs and extract into it; compare ZIP, 7Z, and TAR behavior at the boundary.
- Cancel a large extraction at about a third and compare cleanup with `docs/archives.md`.
- Enter a wrong password three times, then the right one, on `content-encrypted.7z`.
- Close the Compress dialog with its X, then press Down.
- Close the conflict prompt opened from a Ctrl+F result, then press Down.
- Cancel the Extract password dialog with Escape after Extract to…, then press Down.
- Extract to… a folder that is deleted or unmounted during extraction, close the error, then extract another archive in List and Columns.
- Extract a multi-root archive, a single-root archive whose name is taken, and a third archive cancelled midway; press Ctrl+Z three times, then Ctrl+Shift+Z once.
- Extract by Enter in List and after a password retry, then press Ctrl+Z from a second window.
- On the ntfs-3g mount, take `name` with a file and `name (2)` with a folder, then extract a single-root folder archive named `name`.
- On local disk and on the ntfs-3g mount, extract a single-root archive whose root is a symlink to a folder, named `v1.2`, where that name is taken.
- On the ntfs-3g mount, extract an archive holding a nested `0555` folder and a symlink member.
- On the ntfs-3g mount, extract a large ZIP built with `zip -D`, so it lists no folder entries. Mid-extraction, chmod one of its nested staging folders to `0000`.
- After that run, list the destination with hidden files shown.
- On tmpfs, compress with Replace over an existing archive, cancel once, then let it finish and press Ctrl+Z.
- On SMB without server inode numbers, cancel a Compress just as it publishes, then list `.strata-copy-*` names.
- Extract into a folder open in a second window that has no monitor, such as an SFTP folder.
- Compress in Columns into the active child column, a parent column, and a column four levels deep.
- Activate a folder named `helper.skill`, a symlink named `x.skill` pointing at a ZIP, and a text file renamed to `notes.Skill`.

### operations/archives/extraction-safety

- Extract a `.skill` holding two top-level entries, by Enter and by Extract to… into another folder.
- Feed the hostile archives as RAR, and as password-protected ZIP and 7Z through the password retry.
- Extract a TAR whose first directory entry is `.\`, and a RAR whose first entry is `.\` or `./`. Build the `.\` TAR with a script, since `tar` writes only `./`.
- Extract a password-protected ZIP that holds a `./` directory marker, through the password prompt.
- On the ntfs-3g mount, extract into a folder reached through a symlink.
- Extract a TAR holding a file, a hard link to it, and a link to that link. Use the real vfat and exFAT sticks and an SMB share; compare `stat -c '%h %i'`.
- Extract that TAR onto a nearly full vfat stick, and cancel one with a 1 GiB hard-linked file while its copy is written.
- Extract into a sshfs folder and onto a vfat stick an archive holding `10:00/` and `10_00/`, a symlink, a hard link to it, and `c:notes`.
- Extract ZIP, 7Z, and RAR archives holding `names/c:notes` and `names/C:/x` onto the vfat and exFAT sticks. Repeat with a TAR holding a hard link to `names/c:notes`.
- Extract archives whose second member is `C:\evil`, `.\c:notes`, or `a/b/../../c:x`, with a third member after it; list what remains with hidden files shown.
- Extract archives whose escaping member sits under two chained extracted links, and under a link whose name holds non-UTF-8 bytes; read the error text.

### operations/archives/rar

- Extract a RAR with a symlink member and a corrupt RAR, then repeat with `bwrap` removed from `PATH` and read each error.

### operations/archives/preview

- Open a 50k-member archive, a password-protected one, and an archive inside an archive; drive the listing with the keyboard only.
- Mix pointer and keys: hover across rows then press Right, and click a row then press Up.
- Shift+click two members, and double-click a folder in a long list scrolled halfway.
- Click a row at its bottom edge.
- With the preview open, hold Down through a mix of plain and password-protected archives in each view and with each key map; then press Right in Icons on a locked archive.
- Type a wrong password, then move the cursor away and back to the archive.
- Dump the tree in an archive preview two folders deep.

### operations/progress

- Copy the large tree and cancel at once, cancel near the end, and let one run finish; compare partial output with what the dialog claimed.
- During a blocking move or extraction, press Escape on the progress dialog mid-operation; repeat and click outside the dialog instead.
- Move the focused large tree to another folder, then press Down once the progress dialog closes.
- Repeat with a move that ends in an error dialog.
- Cancel a 300-file cross-disk move, a Trash delete, and a restore partway; compare the not-attempted count with what is on disk.
- Shift+Delete one 200,000-file folder and cancel while the count runs; then Shift+Delete two folders, one of them that large.
- Shift+Delete a single file, and a single folder that resolves through a symlinked parent.
- Shift+Delete a folder slow enough to dock, then start a copy that fails before the delete ends; repeat with a second Shift+Delete instead of the copy.

### operations/progress/dock

- Run three operations at once from two windows, cancel one from the other window, and eject a device mid-copy.
- Read the footer of a cancelled compression and of a drive format card.
- Cancel a slow deletion on a stalled device with X, then click rows and navigate with the pointer while cancellation is pending.
- Show a Send to success notice and a file provider notice while a copy card runs, and in quick succession with no card.
- Let a notice expire while a card runs, after the card completes, and after the card is pinned; click where the notice sits.
- Trigger a notice with a long device or provider name in a narrow window.
- Press Ctrl++ repeatedly while a transfer report notice shows, then finish two docked copies that both rename items.
- Run two one-folder permanent deletes as docked cards at once in a narrow window, and cancel one with X while both count.

### operations/progress/jobs

- Queue five custom-action invocations on a 100-item selection, cancel from the dashboard, then restart Strata with jobs pending.
- Run a Python Action that sleeps 30 s under each `XDG_RUNTIME_DIR` and `XDG_CACHE_HOME` combination, and list `strata/actions/` while it runs.
- Run a Python Action with `XDG_RUNTIME_DIR` unset and `/tmp/strata/actions` owned by another user.
- Run on 1,000 selected files with newline and non-UTF-8 names in per-item and whole modes; check `STRATA_ACTION_PATHS` bytes, `RUN_DIR` mode and removal, each cwd choice, a forked child, `processed > total`, malformed JSON, and a relative output path.
- Cancel a per-item run at item 3 of 10 with a script ignoring SIGTERM, then close the last window while jobs are queued.

### operations/undo

- Perform ten mixed operations (create, rename, paste, trash, compress, extract), undo all, redo all; the tree must match snapshots taken before and after.
- Change an operation's target from a shell, then undo it; expect a clear failure and an intact history.
- Press Ctrl+Z in a second window and in the file chooser.
- Move the folder built for `operations/filesystem-compatibility` onto vfat, rename one fixed name on the stick, then undo and redo.
- Move a dangling symlink and a link into a stopped sshfs mount, then undo.
- In an `admin://` folder, copy in, New Folder, a copy onto an existing file answered Replace, rename, and move out, pressing Ctrl+Z after each. Then undo a Home rename, copy into the admin folder, and press Ctrl+Shift+Z.
- Move a folder, then put a symlink to a folder, and in a second run a dangling symlink, at its original name; undo, then redo with the same blockers at the destination.
- Move a batch of a file, a folder, and two same-kind items, block every original name with a mix of kinds, then undo answering Replace with Apply to All on the first prompt; repeat as a redo and as a grouped undo with one item deleted meanwhile.
- Move a folder whose only conflict is a file of its name, press Ctrl+Z twice, then remove the file and press Ctrl+Z again; check Ctrl+Shift+Z and older entries on each press.
- Move items onto an SMB and an sshfs share, block the names there with the other kind from the server side, then undo and redo.
- Move a file into a folder, put a folder at its original name, make the destination folder `chmod 000` as a non-root user, then undo.
- Merge-move a folder in a batch with one plain file, then press Ctrl+Z twice.
- Name a New File `plans` and a New Folder `plans 2`, then undo and redo each from a second window. Rename one afterwards and undo once.

### operations/undo/replacing-moves

- Move a file and a folder over namesakes with Replace, delete one staged original from `~/.local/share/Trash`, then undo, redo, and undo again.
- Undo a replacing move of a 500-file folder from a vfat stick, cancel midway, then press Ctrl+Z again. Keep a Trash pane open throughout.

## Hand-offs

- Pointer gestures before a drag starts, marquee, and click modes → `browser`.
- The sidebar Trash row as a navigation target → `browser`.
- Modal dialog shell: blur, Escape, backdrop, focus return → `app`.
- Error dialog button order and stacking in a narrow window when Show in Folder and a retry both show → `app`.
- Rendering of archive members and documents inside the preview panel → `preview`.
- Preview playback stopping, the sandbox wait, and the preview following a renamed item during an operation → `preview`.
- Thumbnails asked for again after an operation stopped them → `browser`.
- Releasing reads under a mount root before an unmount → `devices`.
- Mounting, unmounting, and ejecting the devices Send to lists → `devices`.
- Provider destinations inside Send to… and their protocol → `remote`.
- Folder reloads and monitor events after an operation ends → `browser`.
- 10xer-mode key variants of these operations → `integration`.
- Escape cancelling a file drag → `browser`.
- Item-menu Move to Trash, Permanently delete, Delete without Trash, and Restore entries and their visibility → `browser`.
- File drops and spring-loading onto breadcrumbs → `browser`.
- The pane background menu's Paste with a clipboard another file manager filled → `browser`.
- The footer's Files on clipboard badge with foreign clipboard formats → `app`.
- The Trash pane's Empty Trash header button → `browser`.
- Opening a folder as administrator, the lock icon, the admin notice, and Open as Administrator → `browser`.

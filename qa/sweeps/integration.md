---
title: Integration sweep
reviewed_at: 53fbf4034631a59da34fa904a63e5d319ac5734d
tools: [docs/portal-file-chooser.md, docs/10xer-mode.md, docs/custom-actions.md, scripts/chooser-dev.sh, scripts/portal-test.py, scripts/portal_test_environment.py, scripts/portal-test.html, docs/testing.md, scripts/qa.sh, .agents/skills/qa-scenarios/reference.md, tests/qa/peers.rs, tests/qa/peer_steps.rs, docs/keyboard-shortcuts.md, docs/keymap.md, tests/qa/keyboard.rs, tests/fixtures/harness.json]
---

## Scope

Every seam between Strata and the rest of the desktop. The portal file chooser: request handling, and browsing and accepting in each request kind. Its destination choosers for Move to, Copy to, Extract to, and Send to. Install and restore of the portal and file-manager roles. Name field filenames and URL downloads, PNG conversion of downloads, initial size and placement, and global search inside the chooser. 10xer mode: the saved preference, keymap ownership, movement, selection, Escape, and preview key ownership. Its place chords, letter bookmarks, and folder picker. Its find, filter, and search, and `/` descent from the Ctrl+F field or the `f` prompt. Its file commands and their chords, and the mode inside the chooser. Open With: activation, the Run confirmation, the application chooser, Always use, Recently Used, and Open in Terminal. Custom actions: manifests, matching, invocation, the Settings editor, and the recipe library. The FileManager1 D-Bus interface.

Left to other sweeps: the installer, `.desktop` entries, and single-instance activation, the composition of the context menus, what Move to, Copy to, Extract to, Trash, delete, and Compress do on disk, the Jobs dashboard, views, selection, and tabs inside the chooser, preview rendering, and external file providers.

## Setup

- `mise run chooser-dev`, or `scripts/portal-test.py <case> --binary target/debug/strata`, gives a private bus and backend with disposable settings. Cases: `single`, `multiple`, `directory`, `filters`, `png`, `save`, `savefiles`; `--view`, `--choices`, `--filter-count N`, `--cancel-after S`, and `--folder` vary them. The client prints the response code and URIs. Never run `--install-portal` against the VM's real session.
- A scenario under `tests/qa/scenarios/<folder>/` with `session_bus` and `portal` set in its header, run with `scripts/qa.sh <name>`, serves scripted keyboard probes. `portal_open` sends one OpenFile request; `portal_response` reads the answer.
- `python3 -m http.server 8765 --bind 127.0.0.1` over a folder of download fixtures: JPEG, BMP, static and animated WebP and GIF, APNG, a CMYK JPEG, an EXIF-rotated JPEG, a 17-megapixel JPEG, a 33 MiB BMP, a 301 redirect, and a 404. `scripts/portal-test.html` covers frontend routing only when a portal-aware browser is installed on the VM.
- `busctl --user call org.freedesktop.FileManager1 /org/freedesktop/FileManager1 org.freedesktop.FileManager1 ShowItems ass N <uris> ""` on the private bus. A copy of `data/io.github.lgse.Strata.FileManager1.service` with `Exec=` pointing at the build goes in the throwaway `$XDG_DATA_HOME/dbus-1/services` for activation probes.
- A fake `xdg-terminal-exec` first on `PATH` that appends its argv and cwd to a log; a second `PATH` without it and without any known emulator; fake `kitty` and `$TERMINAL` scripts that exit 127.
- Fake `ghostty` scripts on `PATH` that log argv and cwd and print `Ghostty 1.3.1`, `Ghostty 1.2.3`, `ghostty 1.3`, or nothing for `--version`. Real Ghostty 1.3 with `gtk-single-instance = true`, when the VM has it.
- A fake `.desktop` default handler under `$XDG_DATA_HOME/applications`, without `Path=`, that logs its argv and cwd. Add `%f` and `%u` variants, plus `NoDisplay=true` and `OnlyShowIn=KDE` twins, and an `x-scheme-handler/https` twin that logs the address; `mimeapps.list` in the throwaway `$XDG_CONFIG_HOME`.
- `$XDG_CONFIG_HOME/strata/actions` with a Python action, a Bash action, and a command action: one with `confirm = true`, one per-item, one naming a missing interpreter, one broken manifest, and one that emits progress and output events.
- A folder under `/dev/shm`, whose listing reports no Trash support, a read-only folder, and a regular Home folder.
- A `chmod 000` folder in Home. Administrator probes need GVfs's `admin` backend (`gvfsd-admin`) and a polkit agent; skip them without these and say so. They use a root-owned `0700` folder holding a text file, an executable `.sh`, and a subfolder.
- A vfat loop mount, an ext4 folder with casefold on, an sshfs mount of localhost, and an exfat-fuse or ntfs-3g (`fuseblk`) mount. Typed-name and Trash-refusal probes use them.
- An NTFS loop image attached with `udisksctl loop-setup` and mounted through `ntfs-3g` (`fuseblk`), so it lists under Send to. It holds a link to a folder off the device and a link to a folder on it. A script stops its `ntfs-3g` process with `kill -STOP` and resumes it with `kill -CONT`.
- A silent session bus: a Unix socket that accepts connections and never replies, such as `socat UNIX-LISTEN:<path>,fork EXEC:'sleep infinity'`, named by `DBUS_SESSION_BUS_ADDRESS`.
- 10xer mode toggled through Settings → General → Browsing or `tenxer_mode = true` in `settings.toml`; two windows of the same build.
- Keymap overrides written in `settings.toml` before launch, or added in Settings → Keyboard. Under `[keymap.default]`: keys on `"custom_action.1"` to `"custom_action.10"` (dotted ids quoted), and Ctrl or Super keys on `history_back`, `history_forward`, `parent_folder`, and `home_folder`. Under `[keymap.tenxer]`: keys on `parent_folder`, `home_folder`, `first_item`, `last_item`, `toggle_hidden_files`, and the quoted sort steps. Settings refuses a key another command holds, so such probes hand-edit the file.
- Keyboard layout `fr` from a QA `layout` step or `setxkbmap`; Swiss German needs `setxkbmap -layout ch -variant de`, which the `layouts` list in `tests/fixtures/harness.json` lacks. fcitx5 with pinyin under `GTK_IM_MODULE=fcitx`.
- Cold activation: a private session bus from `dbus-run-session`, with the FileManager1 service copy pointing at the build and xdg-desktop-portal 1.22.1 on that bus. Set `GDK_DEBUG` for activated services with `dbus-update-activation-environment`.
- A local Flatpak build of Strata with `xdg-desktop-portal` and a desktop portal backend on the host, for Flatpak probes; skip them without one and say so.
- A GVfs `smb://` share holding `README.md`, `a.py`, `a.json`, and a file with no extension, plus a writable folder for `rename ›` probes.
- A second build made with `STRATA_INTEGRATIONS=package`, for package-build probes, beside a default build in another directory.
- A keyboard-only session: no pointer input, footer text read over AT-SPI. Window-placement probes need a nested Hyprland with two monitors; skip them under Xvfb and say so.

## Probes

- Run each chooser probe in Columns, Icons, and List through `--view`; the printed response and URIs must not depend on the view.
- Run each 10xer probe with the mode on, then off, in the same window, and read the footer after every key.
- Watch the log while a chooser closes, the backend exits idle after 120 seconds, and a window closes with the mode on.

### integration/portal-file-chooser

- Return a non-UTF-8 name, a 255-byte name, and a name containing a newline from each request kind; compare the URIs byte for byte against `ls -b`.
- Send 17 concurrent requests, reuse a handle, and send a 4,097-byte title; then `--filter-count 33`, `129`, and one filter with 1,025 rules.
- Save into a read-only folder, with an empty name, with `a/b`, and with a suggested name that is an existing folder.
- Run `--cancel-after 1` while a Replace prompt, a download, and an inline rename are open; read the response code and the `strata-download-*` folder.
- In the Icons view, press Left on the first item and at a second-row start. Repeat with the sidebar on the rail and hidden, and Keep arrows on.
- Under `multiple`, fill two files and press Shift+Enter.
- Under `multiple`, fill two files, then press Enter on a focused filter result.
- Under `save`, select a non-UTF-8 file, type a character into Name with real keystrokes, delete it, then Save.
- Open a Space preview and the filter, press Down onto a result, then press Escape three times; read the response code after each.
- Press Tab and Shift+Tab around the file list in each view, in an empty folder, with a filter open, and under `save` with Name present.
- Choose a filter and a choice option by pointer and by keyboard, with a label over 48 characters, then reopen the dropdown.
- Rename the open folder from a shell while Name holds an edited name, then delete it while a download runs; read the location and Name.
- Open Move to… from two windows, invoke Copy to… in each while open, then close an originating window with its chooser's New Folder editor active; in Send to, type a path outside the device with Ctrl+L.
- Step the chooser sidebar to the rail, close the chooser, and send a new request; repeat from hidden. Read a browser window's sidebar and `settings.toml` after each.
- With `sidebar_compact = true` saved, send a request to a narrow chooser and a wide one; step each sidebar through a full cycle.
- Narrow a chooser with no preview until the sidebar rails, step to hidden and to full, then narrow and widen again; open a preview at each step. Read the toggle's tooltip and accessible name.
- With 10xer mode on, arm `g` with focus on a PDF page in the preview, press Ctrl+0, then press `d`; read the chord panel, the page width, and the location.
- In Send to, press Ctrl+Shift+B, and press Ctrl+B with focus in the path entry; in Move to, step the sidebar through a cycle with the New Folder editor open.
- In Send to on the `ntfs-3g` loop device, open the link that leaves the device and the link that stays on it. Then type a `../` path. Repeat with its `ntfs-3g` process stopped while a check runs, and click in the window before resuming it.
- Toggle the mode with the chooser sidebar full, on the rail, and hidden; read the toggle's tooltip after each, then press Ctrl+B and Ctrl+N.
- With 10xer mode on, open F1 in a chooser and turn the mode off from a browser window. Press Ctrl+plus, Ctrl+3, Ctrl+A, and Enter. Press Escape twice and read the response code.
- Select a filter result, then press Shift+Space in Name under `save` and Space while an input method composes. Press Space on a sidebar row and a header button.
- Right-click an item on the sshfs mount, a mix of sshfs and Home items, and an item on a `fuseblk` mount; read the delete entries.
- Under `save` in Columns, move the cursor onto a file with arrow keys, type into Name, then click that file; repeat with a double-click, a Ctrl+click, and a Shift+click. Read Name after each.
- With file clicks at one, then two, and single-click previews on, then off, click a filtered file once and twice. Use Columns recursive results, Icons and List search results, and an in-place filter on Recent. Read the preview, selection, and response code.
- Filter to a non-previewable file and to a folder, and click each once under each click setting.
- Under `save`, right-click and middle-click the highlighted file, and click a file in filter results. Click a file, then immediately double-click a folder. Repeat each with 10xer mode on and read Name after each.
- Send SaveFile with `current_name` set to `.bashrc`, `archive.tar.gz`, `noext`, `a.`, and `résumé.pdf`; read Name's selection after the window settles with 10xer mode off, and after Tab from the header with it on.
- Dump the tree in the file chooser's Save and URL views.
- During a List heading drag, press Escape with 10xer mode on, a Space preview open, the filter open, or focus in Name under `save`. Read the response code, the selection, and `list_column_order` after each.
- In List, press Escape mid-drag with three files selected, then press Escape again.
- Show Duration, Dimensions, and Created from a browser window, open a chooser in List, and resize each of them there. Compare `chooser_list_columns` with `browser_list_columns`.
- In the file view, press F2 and Ctrl+R with two items selected. Press Alt+Enter on a filter result and Shift+F10 with focus in Name. Read what opens.
- With a preview showing, press on its blank chrome and drag out into the file list. Repeat in a multiple-selection request. Read the selection and the marquee.
- Rebind `parent_folder`, `home_folder`, `history_back`, and `history_forward` to Ctrl keys, then to Super keys, in each table. Press each in the file view, in Name under `save`, in the filter, and with 10xer mode on; read the location.
- Hand-edit `parent_folder = ["<Control>h"]` into `settings.toml`, open a chooser, and press Ctrl+H with the file view focused.
- Under `directory` and `single`, open the `chmod 000` folder by click, Enter, and the address bar. Then type `admin:///` into the address bar; read each error.
- Under `savefiles`, send names of which none, one, two, and five exist, plus one whose existing match is a folder and one with a non-UTF-8 name. Read the prompt's title, names, and warning, then Cancel and Replace.
- With 10xer mode on, Tab from Name to the file-type dropdown, open it with Space, then press Tab and Shift+Tab inside it. Close it and Tab on; read focus after each press.
- With 10xer mode on, press Shift+Tab with the files focused and again with the header focused, in a SaveFile and a folder request; read focus.
- With 10xer mode on, Tab and Shift+Tab around a SaveFile request with choices but no filters, an Open request with only the read-only box, and a folder request with no options.
- Focus the Back button with no history, then with history, in Columns, Icons, and List; press Menu and Shift+F10 and read what opens.
- Under `multiple`, start drags 1, 2, and 6 px either side of the sidebar divider with the sidebar full and on the rail, at the smallest and largest text size. Read the sidebar width and the selection.
- Under `single` and `save`, drag from blank space beside the divider; read the sidebar width and the selection.
- Under `multiple` and `directory`, tap a folder once, hold the second tap, move past the drag threshold, and release over another folder. Read the location, the files on disk, and the response code.
- Double-click a file, hold the second click 1 s without moving, then release; repeat with Files set to single-click and to double-click, and with a filter result.
- Press Ctrl+L, type a path without Enter, then click a file row, the sidebar, the preview, the Name field under `save`, and the accept button. Read the location, the selection, and the response code after each. Repeat in Move to and Send to, and read the chosen destination instead of a response code.
- With the path entry open, press inside it, on its buttons, and on a header button. Drag from inside the entry out into the file list; read whether the entry stays open.

### integration/portal-file-chooser/global-search

- Under `save`, type a name, reveal a file with Ctrl+K and read Name; then reveal a folder hit with Alt+Enter, Save, and read the returned path.
- Under `directory`, press Alt+Enter on a folder hit, then Accept; read the returned folder.
- In Send to, press Ctrl+K, then the rebound 10xer search key with the mode on; read the footer and whether anything opens.
- In Move to and Copy to, search a file name and a folder name; press Enter on each and read the location and the action button.
- Press Ctrl+K with the Ctrl+F filter open and during an inline rename.
- Toggle hidden files with Ctrl+H, then search a dotfile; repeat after closing and reopening the palette.
- Change the file-type filter between two Ctrl+K opens and search a name that only the second filter accepts.
- Open the palette, search a file on a mounted local drive, unmount the drive, then activate the hit; read the location and the response code.
- Click outside the palette, then read the response code and the selection.

### integration/portal-file-chooser/setup

- Run `--install-portal` with `portals.conf` already listing `strata;` last, with no `xdg-desktop-portal` on the system, and from a binary path containing a space; diff the config directory and `state.toml` after each.
- Edit `portals.conf` by hand after installing, then `--uninstall-portal`; repeat with the file untouched and with a hand-made config present before install.
- Complete setup with a foreign per-user FileManager1 service present, then Restore default with no Nautilus on `PATH` and no recorded handler; read each message.
- Run Complete setup twice and Restore default twice; diff the data and config directories between the two runs of each.
- On an Omarchy VM, edit the Strata shortcut block by hand before Restore default, and break `bindings.conf` before Complete setup; skip elsewhere.
- Against the silent session bus, run Complete setup, Restore default, `--install-portal`, and `--uninstall-portal`; time each and read the status lines. Check `ps` for leftover `gdbus`, `dbus-send`, or `systemctl`.
- Repeat the silent-bus Complete setup with `XDG_CURRENT_DESKTOP=Hyprland`, so `xdg-mime` takes its `dbus-send` path, then with the bus restored mid-setup.
- On an Omarchy VM, make `bindings.conf` a relative link, a two-link chain, a dangling link, and a link from a read-only directory. Run Complete setup with a target that fails `hyprctl configerrors`. Read the link, target, and backup location.
- Install from a `0775` `~/.local/bin` group-owned by: a gid on two `/etc/group` lines, another user's private group, a memberless gid nobody has as primary. Repeat as an LDAP or sssd account.
- Run `--install-udiskie-unlock` and Complete setup on Omarchy from that `0775` private-group path, then with one ancestor `0757`.
- Install the portal and Complete setup with the default build, then run each refused flag from the package build; diff `~/.config` and `~/.local/share` and `portals.conf` after each.
- Start the package build while a `strata --portal` from a replaced default-build executable runs; check with `ps` whether that backend survives.
- Build with `STRATA_INTEGRATIONS=Package`, a tab-padded `package`, and a non-UTF-8 value; read the build result, then the Settings row of any build that succeeds.
- In the package build, search Settings for "file manager", "portal", and "desktop integration" in English and in another UI language; read the row.

### integration/portal-file-chooser/url-download

- Serve `Content-Disposition` with a percent-encoded `filename*`, a 300-byte name, a name containing `/` and `..`, and no name; read the saved name and extension.
- Paste the 301, the 404, a server that stalls after its headers, `http://user:pw@127.0.0.1:8765/a.txt`, and a `file://` URL; watch the ring and the action bar.
- Paste the same URL twice, delete its folder from a shell, paste again; then backdate a `strata-download-*` folder 25 hours and start a download.
- In a 10k-file fixture, type a folder name, a hidden file's name with hidden files off, and a filter-rejected name before the listing finishes.
- Download under `umask 0000` and under `umask 0077`, then paste the same URL again; `stat` the `strata-download-*` folder and its file as a second local user.

### integration/portal-file-chooser/image-conversion

- Under `png`, download a JPEG named `.png`, a PNG named `.jpg`, a `BM` file with a 64-byte DIB header, an APNG, and an animated WebP. Then the CMYK JPEG with and without its ICC profile, the EXIF-rotated JPEG, the 17-megapixel JPEG, and the 33 MiB BMP.
- Switch the filter to All files, then edit Name, while a conversion is running; press Open again after each.
- Compare the converted PNG with `identify -verbose` and `exiftool`: dimensions, alpha, orientation, and profile.
- Repeat the JPEG download under `filters` with Images, then Text files, selected.
- Under `umask 0000`, convert a JPEG, then download a PNG named `.jpg` under `png` so it is renamed; `stat` both folders and files as a second local user.

### integration/portal-file-chooser/window-placement

- On nested Hyprland, request from a client whose app ID matches two windows, one unmapped window, and a mixed-case class; read the chooser size with `hyprctl clients`.
- Use a 1152×720 monitor with a bar and a 3840×2160 monitor at scale 2; move the chooser between them after a manual resize.
- On nested Hyprland, request from a client whose window is smaller than the monitor, then from one larger than a 1152×720 monitor. Compare the chooser size with `hyprctl clients`.
- Reload the Hyprland config between two requests and count `strata-file-chooser-center` in `hyprctl rules`; then stop the IPC socket and request again.
- Open Move to… from a Strata window resized to 500×400, and from one maximized on the large monitor.
- Under Xvfb, request at `xrandr` sizes 800×600 and 2560×1440 with no parent; measure the window.

### integration/10xer-mode

- On a slow sshfs mount, submit a `rename ›` name, then edit it or press Esc before the check returns; read the folder afterwards.
- Press Ctrl+Shift+M over a modal, in the location field, in an inline rename, in the sidebar, in Settings, and in a chooser; toggle twice within 1.5 seconds.
- Toggle the mode with a pane filter, a subfolder Ctrl+F scope, a `v` range, a folder peek, and an open preview active at once; toggle back and compare each pane.
- In Columns, press `g g` and `G` in a newly opened column before any other key, with type grouping on and with hidden files shown.
- Press `G` in an empty folder, Ctrl+U in a 10k folder, and `h` at `/`. Press `l` on a folder symlink and on a broken symlink, in each view.
- Stack a peek, filter, find highlights, range, preview, and selection; count Esc presses to an empty state from the listing, the sidebar, and the header.
- With fcitx5 pinyin, compose in `rename ›`, `create ›`, `go ›`, and `move to ›`; press Enter mid-composition, then again after the commit.
- In a browser window railed by width, press Ctrl+N three times, then Ctrl+B; repeat with the preview owning the keys and with the sidebar focused by Ctrl+Shift+B.
- Arm `g`, `c`, `,`, `;`, `; .`, `t`, `m`, and `'` in a 640 px window, at 32 px text size, and with the clipboard badge showing. Read where each panel sits and whether focus left the listing. Alt+Tab away while one is armed and back.
- With three windows open, toggle the mode from one. In each window press Ctrl+Shift+K, Ctrl+\, and Ctrl+Alt+T from the file list, a non-menu popover, and the sidebar.

### integration/10xer-mode/preview-keys

- Press `l` on a document with the drawer hidden for lack of width, widen the window; repeat moving the cursor before widening.
- In a 50k-member archive press `G`, `h` at the root, then type `hjkl` into its password prompt before Esc; open a member that is itself an archive.
- Press `<` and `>` at the first and last media file, over `s` hits, and with the sidebar focused; press `m`, then Enter, and read the player's start position.
- From inside the preview press `g 3` with no pin 3, `; 1`, `t n`, F2, and Ctrl+1 to Ctrl+3; then click the listing and press `j`.
- With the drawer closed, press `i` on a locked archive and type `j`; step `j`/`k` across a second locked archive, then press `l`, a wrong password, and Enter.
- Press `/` and keypad `/` in a PDF, an image, an archive tree, and a media preview. Repeat in a CSV table and a loading document. Read which prompt opens and whether the drawer stays.
- Press `l` on `tests/fixtures/documents/password-protected.pdf`, then `j`, Right, Down, `k`, and Tab; read the focus ring and the F1 footer. Repeat in the chooser and after clicking the message.
- In a video press Page Down at 10 seconds, `G` and then Space, `-` past mute and then `+`. Hold Shift on `0` and `G` on a German layout.
- Rebind `first_item` and `last_item` under `[keymap.tenxer]` to a plain letter, then to a Ctrl key. Press each in a PDF, a text document, an archive tree, a media preview, and a password prompt.
- Press `m` then a letter and `'` then a letter in a CSV table, an image, a password prompt, and a loading document preview; read the bookmarks file and which pane owns the keys.
- With `toggle_hidden_files` rebound under `[keymap.tenxer]` to Alt+H, then to a plain letter, press it from a focused document, archive, and media preview. Read the listing and which pane owns the keys.

### integration/10xer-mode/places

- Press `g` then keypad `+` on Trash, on a hidden pin, and as the tenth pin; press `g 9` after unpinning pin 3; press `g -` with a pinned folder open and a file under the cursor.
- In `go ›` submit `~//x`, `/etc//`, `smb:x`, `user@host:` with no network, a pasted path ending in a newline, and a password URI followed by Ctrl+Z.
- Type `~//` alone and `~//.cache` with hidden files off into `go ›`, `move to ›`, and `extract to ›`; read the listed folders and where each acts.
- Type a path under a 50k-folder tree and press Enter before the search settles; Tab on `.alc` with hidden files off; query `10:30` and a path containing `:`.
- Open `z` with an empty history, `Z` with 200 entries, press Up past the last candidate, and press Enter twice while the list is still updating.
- Arm `g`, then open and close Settings from the gear, Alt+Tab to another window, and press F5; read the footer after each.
- With Downloads on the sshfs mount stopped by `kill -STOP`, press `g d`, then `g h` before 2 s pass.
- On `fr` and `ch(de)`, press `g` then the keys that type `+` and `-`, on a pinned folder, an unpinned one, and the tenth pin.
- Press `g +` with the bookmarks file read-only, then on two folders in quick succession, then on the 5th new pin. Read each flash and the bookmarks file.

### integration/10xer-mode/places/letter-bookmarks

- Save with `m` from the second pane of a split in List and Icons, and from a non-last Columns pane; read which folder `'` lists.
- Press `'` then a letter from a tab other than the first, and from a second window while the first still shows its `'` panel.
- With the `'` panel open in one window, hand-edit `letter-bookmarks.json` with an uppercase key, a `smb://` URI, and a trailing comma, then press `'` again in another window.
- Press `m` on a gvfs-mounted SFTP folder and in a folder reached through a symlink; press `'` to a bookmark on the sshfs mount stopped by `kill -STOP`.
- Rebind `bookmark_go` under `[keymap.tenxer]` to another key, then press it, a saved letter, and F1.
- Press `'` then a letter and, before the check returns, press Shift alone, switch tabs, press F5, and Alt+Tab away and back.

### integration/10xer-mode/search

- Find `ß`, `İ`, a regex metacharacter, and a non-UTF-8 name; press `n` after navigating away and `?` from the first row in each view.
- Filter with `!` alone, `'`, `^`, `$`, a 300-character query, with Include subfolders on, and in Trash and Recent; change the theme mid-filter.
- Search from `/`, from a 100k-file tree with navigation mid-stream, over a symlink loop, and to zero hits followed by `g f`; press Ctrl+1 to Ctrl+3 mid-search.
- Create files and rename the cursor file from a shell while an `f` prompt and then an `s` prompt has focus; press Up and Down in each prompt in Icons.
- Delete the cursor file from a shell while the `s` stream is still running. Repeat while an `f` prompt has focus in Columns with a child column open.
- With an `f` filter active press Ctrl+F, Down onto a result, and Escape; with a Ctrl+F filter focused on a result, press `f`.
- Leave the mode with an `f` filter in one window and `s` hits in another; re-enter and press `f` and `s`.
- Type a Ctrl+F filter of `^gam 'report md$`, toggling the mode on and off after each word. Then commit it and toggle twice more.
- Fill two `s` hits, open F1, delete the kept hit from a shell, and close F1; repeat after retyping the same query.
- Fill two `f` hits, rest the cursor on an unfilled hit, then cancel a Shift+Delete dialog, Tab out and back, and close Quick Look; read which hit holds focus and whether the fill changed.
- Rename a folder two levels above an `s` search while its stream is still running. Rename one back before the monitor fires, and rename one while a copy runs into it.

### integration/10xer-mode/search/filter-descent

- In `f`, type a fuzzy two-term query such as `rep md` whose first result is a folder, then `/`; repeat with a query of spaces and with a query ending in a space.
- In the 10xer file chooser with Include subfolders on, press `f`, type a query, Down twice, then `/`; read the chooser's folder and whether the request stays open.
- In Columns, press `f`, a query, and `/` from a non-last column; read which column the new filter belongs to.
- On a 100k-file tree, type a query and `/` while results stream, then press Escape before the first match arrives; read the location after the stream ends.
- With fcitx5 pinyin and with ibus-chewing, select the `f` query with Ctrl+A, then type `/`; read the query and the location.
- Type `/` in `f` on a remote share and in Trash after Up or Down past the last result.
- With 10xer mode off, in Columns, press Ctrl+F in a non-last column, type a query, then `/`; read which column the new filter belongs to.
- Under `save`, focus Name, then press Ctrl+F in the file view, type a query, and `/`; read Name, the folder, and the response code.

### integration/10xer-mode/file-verbs

- Press `y` then `p` across two windows and after a restart; take the clipboard with `xclip` on the private display, then press `Y` and `p`.
- Press `d` in the read-only folder, on `s` hits spanning `/dev/shm` and Home, and on `s` hits spanning the read-only folder and `/dev/shm`.
- Press `d d` on a 10k-item fill, `d` on a range inside Trash, and `D` on `s` hits from several folders. Press `R` on a search selection mixing Trash and non-Trash items.
- In `create ›` type `name/`, `./x`, `../x`, a 256-byte name, a broken link's name, and `.hidden` with hidden files off; `r` on a non-UTF-8 name, in Recent, and on an `s` hit.
- In `move to ›` type a path with trailing spaces, `~user`, a folder symlink, and a child of a target; `C` into a read-only folder; `M` a selection with one item already there.
- Match 11 actions, press `;`, rename an action folder from a shell, then press the digit; `; t` from Network, `; e` on a folder named `x.tar.gz`, `; E` into a typed folder that does not exist.
- Press `, s` in Columns with the same folder open in a second window and a `v` range active. Read both windows' order and the range.
- Press `, u`, then `, U`, `, X`, `, n`, `, l`, and `, c` while the pane stays Unsorted. Read the order, the cursor, and the List sort label after each.
- Press `, b` and `, B` in Recent, in a camera root, on the sshfs mount, and on a vfat mount. Repeat `, x` on names like `.gitignore` and `a.tar.gz`.
- Press `, c` twice, then `, l` and `, n`, in a non-last Columns pane with a `v` range and an `f` result list active. Read each pane's order.
- Rebind `"sort.unsorted"` and `"sort.case_sensitive"` under `[keymap.tenxer]` to `q` and `<Shift>n`, then press `, q`, `, Q`, `, n`, and `, N`.
- Press `, f` in a non-last Columns pane with a second window open, under Unsorted, with a `v` range active, and over `f` results. Read every pane's order and the cursor.
- Press `, f` in Recent, in a camera root, and on the sshfs mount, then restart and read the sort menu's Folders first item.
- On ext4 with casefold and on the sshfs mount, `ln a.txt link.txt`, then `rename ›` `a.txt` to `link.txt` and `Link.txt`.
- On the vfat mount, submit `CON`, `a.`, ` lead`, `x:y`, and a name with U+200B in `create ›` and `rename ›`. On vfat and casefold, `rename ›` `Notes.txt` to `notes.txt`.
- On the sshfs mount, press `d` until Trash is refused, then `d` again before and after F5, and from a second window; read each dialog.
- Press `x` on a file, then `p` into a folder holding the same name, choose the focused button, and press Ctrl+Z.
- On `fr`, press `;` then each digit-row key with and without Shift, with 10 and with 3 matching actions.
- Press `; .` then a digit at `/`, in Recent, over an `f` result list, and over `s` hits spanning folders; read the panel and what the action received.
- In Columns, press `; .` from a non-last column with the cursor on a folder, then a digit; read which folder the action received.
- Press `; .`, switch tabs or windows, return, and press a digit; repeat after a shell renames the open folder.
- Rebind `actions.folder` under `[keymap.tenxer]` to `t`, then bind `actions.terminal` to `.`; read Settings → Keyboard's conflicts, the `;` panel, and F1.
- Press a slot key on a selection where only some items match its action, and on an unselected focused row. Repeat over filter results and with focus in the sidebar.
- Rebind `"sort.size"` under `[keymap.tenxer]` to `5`, then to `<Control>s`, and press each with and without Shift. Repeat on `fr`, rebinding a step to a key whose Shift form types another symbol.
- Press a slot key for a `confirm = true` action, cancel, then press it again with 10xer mode on.
- In Columns, press a slot key and a direct Move to key on an unselected row in a second column. Repeat in Icons.
- In an `admin://` folder, press `O` on one file and on a fill mixing a file and a folder.
- In `rename ›` type `../x` at a mount's root, `a/../b`, a path through a folder symlink, a path into the vfat mount from Home, and `x/y` in an `smb://` folder; press Ctrl+Z after each that succeeds.
- Submit `nested/b.txt` in `rename ›` from an `f` result and an `s` hit, and from a non-last Columns pane; read where the cursor lands.

### integration/10xer-mode/file-chooser

- Toggle the mode from the main window with a chooser open, and from the chooser mid-`create ›`; read footer, chrome, and hints in both.
- Press every refused key under `single`, `multiple`, `directory`, `save`, and `savefiles`; compare each F1 list with what each request refuses.
- Under `savefiles` press `r`, `o` on a file, and Tab around; under `save` press Enter with Name empty, `o` on a folder, and Enter with a Recent file selected.
- Stack a filter, `s` hits, a preview, and a fill, count Esc presses to cancel, and read the response code; repeat with the automatic first row only.
- Press `g t`, `g n`, `g 1` on a remote pin, `g d` with no Downloads, `z` into a folder outside the hint, and `t n`.
- Arm `g` under `single`, `directory`, and `save`; compare the chord panel's steps with the F1 list for each.

### integration/open-with

- Activate a file whose default is the `%u`, `%f`, `NoDisplay`, and `OnlyShowIn=KDE` fake; by Enter, double-click, and Space, in each view; then a type with no handler.
- Run a `.sh` without a shebang, with CRLF endings, with a space in its path, an executable symlink to a non-executable, and an AppImage with a registered type; with no terminal on `PATH`.
- Accept Open With… with Always use unchecked from a file's menu, a folder's menu, and the background menu.
- Install 300 fake `.desktop` files; search by desktop id, clamp Up and Down at list ends, and press Escape twice. Tab into the list with a non-empty search and press Up on the first row to return to search. Select three types sharing one handler, and a broken symlink plus a file.
- Check Always use for two types at once, with `mimeapps.list` at mode 444, and cancel with it checked; compare with `xdg-mime query default`.
- In the Flatpak build, activate a `.sh`, an AppImage, and a file on an exFAT mount; press Open With… on three files of different types and dismiss the second desktop chooser; hand a video from the preview to the player.
- On a GVfs FUSE mount, open with a `%f` handler and a `%u` handler; skip when no mount exists and say so.
- Start Strata from a folder on the sshfs mount. Activate a file and use Open With… with the fake handler and a `Path=/tmp` twin; read each cwd.
- Press Enter twice fast on a file with no handler, once with a modal open, and once in a second window. Count the choosers.
- Open a file, a folder, and three files at once through Open With…, then by activation; read `~/.local/share/recently-used.xbel` after each.
- In an `admin://` folder, activate the text file by Enter, double-click, and the menu's Open, then the executable `.sh`. Check the handler log stays empty.
- With a logging fake as the `x-scheme-handler/https` default, activate `Type=Link` entries: valid, with `Exec` added, with `user:pw@` in `URL`, with `ftp://`, at 65 KiB, executable, and a symlink to a valid one.
- Activate a valid link entry on the sshfs mount, in Recent, in Trash, and in the Flatpak build; then use Open With… on one. Read both handler logs.
- On an SMB share, activate and use Open With… on a `.md`, a `.py`, a `.json`, and a file with no extension, by Enter and by the menu. Skip without a share and say so.
- With a `%f` handler that writes its cwd, use Open With… on a folder, on three files in different folders, and on a GVfs FUSE file. Read each cwd.
- Open a file whose folder lost its search bit (`chmod 600`), and one whose folder is deleted just before launch. Read the handler's cwd and Strata's `/proc/<pid>/cwd`.
- Hand a video on the removable drive from the preview to the fake player, close the player, and unmount the drive with Strata open.

### integration/open-with/recent-apps

- Open `.txt` files with six different applications, count the rows and order, restart, then corrupt `recent-apps.toml` with bad TOML, a future version, and mode 000.
- Delete a listed fake `.desktop` and reopen the chooser; point `XDG_DATA_DIRS` at an empty directory and reopen.
- Build separate histories for `.txt` and `.png`, then open the chooser on a mixed selection and on each type alone after choosing from Other Applications.

### integration/open-with/terminal

- With the fake `xdg-terminal-exec`, trigger from each view with one folder, one file, two folders, nothing, a sidebar place, and a search hit. Repeat in Trash, Network, a hovered Columns column, and a folder named with spaces and non-UTF-8 bytes; read the logged cwd.
- Set `$TERMINAL` to `footerm --title x`, to the failing fake, and to an empty string; then empty `PATH` of emulators, then add the fake `kitty` that exits 127; read each dialog.
- Press Ctrl+Alt+T with Shift and with Super held, in the location field, during an inline rename, in a chooser, and with the mode on.
- Remove `xdg-terminal-exec` from `PATH` mid-session and run a `.sh` file from Run; compare its dialog with Open in Terminal's.
- In Columns, click a folder and press Ctrl+Alt+T with the pointer over a grandparent, and after selecting a second folder in the parent; repeat with the folder opened by keyboard.
- Press Ctrl+Alt+T ten times in one second with a launcher that sleeps 5 seconds, then with one that forks and exits. Count Strata's children and threads with `ps -L` afterwards.
- With each fake `ghostty`, set `$TERMINAL` to `ghostty`, `ghostty --class=x`, a path ending in `/ghostty`, and `ghostty-wrapper`. Press Ctrl+Alt+T, run a `.sh`, press any shown update row, and press a Run in terminal button in Settings; read the argv.
- Swap the fake `ghostty` for one printing another version mid-session, then press Ctrl+Alt+T again.
- With real Ghostty 1.3, press Ctrl+Alt+T on a non-home folder with Ghostty running, then not running. Repeat without `com.mitchellh.ghostty.service`; skip without Ghostty and say so.
- Put the only terminal's `PATH` entry, then the target folder, on the sshfs mount stopped by `kill -STOP`. Press Ctrl+Alt+T and click in the window.

### integration/custom-actions

- Load manifests with `schema_version = 2`, an unknown key, `entrypoint = "../x.py"`, id `A-b`, a 65-character id, and a folder name unlike its id. Add a symlinked folder, a Python script with `#!/bin/bash`, `program = "bin/tool"`, and a missing interpreter; read Problems and each insensitive item's description.
- Match `extensions = ["JPG"]` against `a.jpg`, `a.JPG`, and `a.jpg.bak`; `image/*` against `.svg` and an extensionless PNG; `min_items` and `max_items` at 0, 1, and 50; the background menu in Trash, Recent, a FUSE folder, and over `s` hits spanning folders.
- Hand-edit `prefix-{path}` and `{paths}` in per-item mode into a manifest and reload.
- Open the action editor at corner roundness 0%, 40%, and 200%, under each theme. Hover each tab, focus it by keyboard, and read the Confirm toggle and footer buttons.
- Open the item menu, then from a shell edit the listed action's manifest, add `confirm = true`, or delete its folder. Choose the action, then repeat through `; 1`.
- Put `$XDG_CONFIG_HOME` on the sshfs mount, stop it with `kill -STOP`, and open the item menu, Settings → Actions, and Import….
- Create an action with a two-line Arguments field, reopen it from Settings → Actions, edit Name, and press Escape; diff `action.toml` against the first save.
- Apply the Batch rename recipe with Confirm on to two files selected in reverse order; accept, then read the Jobs dashboard Details.
- Derive Id from `Ünïcode Name!!`, switch runtimes three times with edits, and apply a recipe over an edited draft. Duplicate three times, Export into an existing folder, and Import a folder with extra files and a symlinked entrypoint. Run Batch rename with a colliding target and one created between check and rename.
- Bind keys to slots 1 to 4. Add an action whose folder name sorts first, remove the second action, and rename a folder so it sorts last. After each change, press every slot key and read Settings → Keyboard's slot names.
- Take slot 3's program off `PATH`, and add a broken manifest whose folder name sorts first. Press slots 1 to 4, then read the footer, Jobs, and the slot names.
- Switch the language to Hungarian with the action editor open, then reopen it. Hover each icon in the picker and More icons, and read tooltips and accessible names.

### integration/file-manager-interface

- Call `ShowItems` with three URIs across two folders plus a missing file, and with a percent-encoded non-UTF-8 name beside its lossy twin. Call it with `file:///`, a dotfile with hidden files off, a folder URI, a file URI with a trailing slash, and 200 URIs in one folder.
- Call with argument signature `as` alone, `s` alone, and `StartupId` set to `x`; call while a chooser, a modal, and a Properties dialog are open.
- Install the service copy, call with Strata not running, then twice within one second; run a stub owning the name first and call again; read `busctl --user status org.freedesktop.FileManager1`.
- Call `ShowItemProperties` with two files in one folder, with a folder, and with a Trash URI; call `ShowFolders` on a folder already open in a window and with the mode on.
- Call `ShowItems` on `sftp://localhost/…`, cancel the password, then repeat and accept it; skip without GVfs and say so.
- After an install with only Open file location chosen, read the services directory. Call `ShowItems` with Strata closed.

### integration/file-manager-interface/service-activation

- Activate with an original `GDK_DEBUG` holding non-UTF-8 bytes, then with it unset. Open a terminal and a custom action, and read each child's `GDK_DEBUG` and `STRATA_ORIGINAL_GDK_DEBUG`.
- In the activated process, toggle udiskie unlock in Settings, then read the restarted udiskie's `/proc/<pid>/environ`.
- From the activated process, open a Flatpak GTK app and use its file chooser.

## Hand-offs

- The installer, `.desktop` entries, application ID, single-instance activation, and the modal dialog shell → `app`.
- Composition of the item and background context menus, and views, selection, and tabs inside the chooser → `browser`.
- What Move to, Copy to, Extract to, Trash, delete, and Compress do on disk, and the Jobs dashboard → `operations`.
- Preview rendering, archive and media surfaces, and the player start position handed to the default player → `preview`.
- The preview find bar's matching and navigation → `preview`.
- How a key on any layout, the keypad, or Caps Lock becomes a shortcut, input-method composition, and shortcut label notation → `app`.
- Dead-key layouts and `'` → `app`.
- External file providers, their asynchronous actions and badges, and remote mounts → `remote`.
- Typed `.` and `..` resolution in `go ›`, and where a keyboard sort is saved → `browser`.
- The Settings pages hosting the System file manager, 10xer mode, and Actions rows → `settings`.
- The Devices rows in the chooser sidebar and the Send to device list → `devices`.
- Global search ranking, indexing, exclusions, and the palette's result list → `browser`.
- The browser window's sidebar steps and the rail's row sizing → `browser`.
- The saved `sidebar_compact` state of browser windows → `app`.
- Network-folder change checks, including the pause while a chooser is hidden → `browser`.
- Opening a folder as administrator, the lock icon, and Open as Administrator → `browser`.
- The `GDK_DEBUG` re-exec on service activation and how long a cold activation takes → `app`.

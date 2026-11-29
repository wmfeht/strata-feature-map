---
proposed: {page: reference/keyboard-navigation.md, section: Keyboard layouts}
nodes: [app/keyboard-shortcuts/remapping]
reason: Settings → Keyboard and per-map shortcut remapping under [keymap.default] and [keymap.tenxer] in settings.toml shipped in v1.2.2, and no declared section covers remapping rules, conflict refusals, direct commands, or custom action slots. Add app/keyboard-shortcuts/remapping to pagemap.yaml and promote this to a new "Remapping shortcuts" section (or a dedicated reference page).
release: v1.2.2
---

## Remapping shortcuts

Open **Settings → Keyboard** ("Shortcuts for each mode") to view and customize
shortcuts separately for the **Default** and **10xer mode** maps. The page opens on
the active mode, shows one table at a time with **Search keybinds** below the switch
and **Reset all** on the right, and groups rows in the same sections as the F1
reference. **Search keybinds** filters the shown table by action names and the names
of custom actions assigned to slots (not bound keys). Settings' global search matches
action names, bound keys, and slot action names across both maps, and switches tables
automatically when only the other map matches.

### Editing bindings in Settings

Each bound key appears as a removable chip; an unbound action shows **Not bound**.
Click **Add** (**Press a key…**) to capture a new key: **Escape** cancels,
**Backspace** clears every key on the action, and pressing a key the action already
has ends capture unchanged. Capturing follows the same layout-independent Latin rules
as shortcut dispatch (on Russian, Ctrl and the key that types у record `Ctrl+E`).
Lone Num Lock or Scroll Lock presses keep capture waiting.

Changes save immediately and apply at once in every open window, updating menus,
tooltips, accessible names, the footer, and the F1 reference without a restart. A
row's **Reset** button appears once its bindings differ from the shipped defaults.
**Reset all** (disabled when no entry in the shown table differs) opens a **Reset all
keybinds?** confirmation for the shown mode and leaves unknown hand-edited keys in
`settings.toml` intact.

### Validation, refusals, and warnings

- **Refused keys** keep capture waiting and explain why under the row: duplicates in
  the same map, top-level keys colliding with a 10xer chord trigger, Shift on a 10xer
  Sort step (since Shift reverses sort direction), `Ctrl+Space` or Shift with arrows /
  Home / End / Page Up / Page Down on file-list or chooser commands, `Ctrl+Space` /
  `Super+Space` on commands that run in text fields, fixed tab-digit (`Ctrl+Shift+1–9/0`)
  and `Backspace` keys (with narrow dialog exceptions), `Space` on 10xer file-list or
  media commands, digits on 10xer Go / Action / Tabs steps, `.` on another 10xer
  Action step while `actions.folder` holds `.` (as a duplicate in the Action chord), and `search` on `choose_folder`'s
  key (`Ctrl+Enter`).
- **Saved with a note:** a plain printable key in the default map while **Type to
  search** is on (offers a **Turn off type-to-search** button), a plain key on an
  action that also runs in text fields, a navigation alias on a text-field key such as
  `Ctrl+Backspace`, a key shadowed by another command in some states, `Alt` with a
  letter (which the file chooser may use for its accept button), and a 10xer Sort step
  on a digit or symbol. Keys that cannot fire in the current state appear
  struck through.

### Navigation aliases, direct commands, and custom action slots

Keys added to `escape`, `activate`, `focus_next`, `focus_previous`, `up`, `down`,
`left`, or `right` act as those keys across the file list, sidebar, dialogs, menus,
file chooser, and Settings (physical **Escape** still cancels even if removed from
`escape`). Plain printable aliases still type in focused text fields, popovers, and
active type-to-search, and plain printable arrow aliases do not move through other
dialogs (beyond delete confirmations), Settings, document tables, or the media
timeline. Non-canonical `activate`, `focus_next`, or `focus_previous` aliases do not
insert newlines or tabs in multi-line text boxes.

Neither table binds direct commands by default, but you can bind keys in the default
map to commands such as Open with, Move to, Copy to, Restore, invert selection,
search subfolders, visited/recent folder jump, half-page scrolling, Sort and Copy
steps, and Action steps except **Actions for the focused folder** (`actions.folder`,
which has no path in the default map and does nothing), opening the footer prompts
where applicable (Shift does not reverse a direct Sort step). In the default map,
direct verbs act only on selected items (skipping an unselected focused row): with
nothing selected, Open With, Move to, Copy to, and Copy as name flash **Nothing to
open**, **Nothing to move**, or **Nothing to copy** in the footer. In 10xer mode, you
can bind duplicate, pin, jump to folder, and arrow scope directly, and `copy_path`
only fires on a key that types nothing (such as a Ctrl chord or F-key). Direct
commands never run inside focused text fields or the portal file chooser.

The **Default** table also lists **Custom action 1** through **Custom action 10**
under **Custom actions** (unbound by default), showing each slot's assigned custom
action name (or **No action**). Slot keys run only in the default map while the file
list has focus.

### Storage in `settings.toml`

Settings writes only entries that differ from the shipped defaults under
`[keymap.default]` and `[keymap.tenxer]` in `settings.toml` (omitting `[keymap]` when
nothing differs). Each entry is a list of key strings, primary key first; an empty
list (`duplicate = []`) unbinds the command in that map. Hand edits apply at the next
launch (a save from Settings meanwhile overwrites them), unknown or malformed entries
are logged once and preserved as written, and tables under `[keymap]` other than
`default` and `tenxer` are dropped on save.

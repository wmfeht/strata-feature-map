---
nodes:
  - integration/10xer-mode
  - integration/10xer-mode/file-verbs
  - integration/10xer-mode/places
  - integration/10xer-mode/search
  - integration/10xer-mode/preview-keys
  - integration/10xer-mode/file-chooser
  - app/keyboard-shortcuts
  - app/shortcut-reference
  - browser/tabs
  - browser/context-menu
  - browser/scrolling
  - browser/view-modes/folder-views
  - preview/preview-panel/find
  - preview/preview-panel/media/audio
  - preview/preview-panel/media/video
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# 10xer mode reference

10xer mode is an opt-in Yazi-style browsing map. In **Settings → General → BROWSING** the row is titled **10xer mode** and its subtitle is **Opinionated keyboard-centric mode with Yazi-style navigation. Disables some features. Toggle with Ctrl+Shift+M.** The footer shows a compact **10X** pill in its far right corner, after the item count, while the mode is on. It hides window Search, the pane
Close, filter, refresh, and sort controls, and the List and Icons pane header (back,
forward, and up buttons with the folder title) in interactive browsers, disables
type-to-search, and uses the footer as the typed-command surface. The window's
own close button and the clickable List column headings stay. The portal file chooser follows the same preference:
it hides the same pane chrome, uses this keymap and the footer
prompt, and keeps Accept, Cancel, and the header close control. **Enter** / **o**
confirm a file. **Escape** is the way out: it cancels the dialog after dismissing
a prompt, filter, or preview. The chooser
continues to disallow folder peeking and column mirroring, so **i** does not
open a peek or an extra Miller column there.

Turn it on in **Settings → General → BROWSING → 10xer mode**, or with
**Ctrl+Shift+M**. The choice is saved and live-updates every window. **F1** or
**~** opens the in-app table of commands that currently run; it is the only
in-app keybinding reference. While the mode is on, the reference lists only the
10xer map, in these sections: the current view's navigation (such as **Columns
navigation**), **File chooser** (in the file chooser only), **Places**, **Files
and selection**, **Preview**, **10xer mode** (the keys the default map lacks),
**Search and tools**, and **Preview media**. Turning the mode on or off, in any window, switches
an open reference to the newly active map. While the mode is on, the Settings row shows
**(experimental feature, under active development)** under its subtitle. The
footer shows only the **10X** pill; the experimental note is in its accessible
name and description.

Paste destinations, cursor versus filled selection, and pointer ownership stay
as in [keyboard navigation](keyboard-navigation.md).

The keys work on every keyboard layout. On Russian and other non-Latin layouts a
letter key acts as the Latin letter it carries, so the key that types **о** is
**j**. Digits count by their position on the top row, and Caps Lock never changes
a command. On a German layout, **ö** in the file list arms the **;** chord, as
**;** does. See [keyboard layouts](keyboard-navigation.md#keyboard-layouts) for
the full rules.

## Enter and leave

<!-- node: integration/10xer-mode, Entering and leaving -->
<!-- node: integration/10xer-mode, Chrome and Settings -->
<!-- node: integration/10xer-mode, Leaving the mode -->
<!-- node: app/shortcut-reference, Opening and closing -->
<!-- node: app/shortcut-reference, Contents -->

| Key | Action |
| --- | --- |
| **Ctrl+Shift+M** | Toggle 10xer mode. The only key that leaves the mode. |
| **Q** | Close the current window through the normal close path, so a running custom-action job still blocks closing the last window. Lowercase **q** does nothing. |
| **F1** / **~** | Show or hide the in-app shortcut reference. **~** opens it only outside text fields. |
| **Ctrl+,** | Open Settings, canceling any armed chord |

**Ctrl+Shift+M** also works while a browser text field has focus; modal dialogs
keep their own input handling.
With the Russian layout active and a text field focused, Shift and the **ё**
key type **Ё** rather than toggling the reference.

In the open reference's search field, **~** closes the reference, while
Russian **ё** types itself. In Icons, the reference's navigation section lists
**Increase / decrease thumbnail size** (**+**, **−**, **Ctrl+Alt++**,
**Ctrl+Alt+−**) and **Reset thumbnail size** (**Ctrl+Alt+0**). Outside the
file chooser it lists **Ctrl+Shift+T**, **Reopen the last closed tab**,
**; . 1–9 / ; . 0** for focused-folder custom actions, and **m a–z** /
**' a–z** for letter bookmarks. **Files and selection** also lists
**Tab / Shift+Tab in an inline rename** (**Rename the next / previous item**),
including in the file chooser; **Search and tools** lists **/ in a filter**
(**Enter the highlighted or first matching folder**) and all eleven **,** sort
steps. Every row reflects the active map's current bindings from
**Settings → Keyboard** (and removes commands with no key), updating live when
a shortcut changes.

Turning the mode on in an open window shows a centered 10xer splash for about
1.5 seconds. It takes no focus or clicks, and with reduced motion it appears
without animation. A saved choice applies at launch in every window, before
Settings opens, and launching with the mode already saved shows no splash. The
footer keeps its height when the **10X** pill appears.

Turning the mode on hides an open pane filter bar and re-runs its query with
**f** matching. Turning the mode off shows the bar again and re-runs the query
with default matching.

**Type to search**, **Keep arrows in file list**, and **Include subfolders**
stay saved and editable. While the mode is on they are unused, and those
Settings rows show **Not used in 10xer mode.**
**Mirror columns selection** stays in effect and drives the Columns cursor.

Leaving the mode clears footer prompts (including typed credentials), chords,
find highlights, retained filters/search results, a keyboard folder peek, and
preview keyboard ownership in every open browser window. It leaves the ordinary
listing's filled selection, any Miller column already opened, and any open preview
intact. Default **Ctrl+F** again follows
the saved **Include subfolders** preference; a previous **s** search does not
force it to recurse.

## Navigation

<!-- node: integration/10xer-mode, Movement -->
<!-- node: integration/10xer-mode/preview-keys, Opening and leaving -->
<!-- node: integration/10xer-mode/preview-keys, Surfaces -->
<!-- node: integration/10xer-mode/preview-keys, Handing keys back -->
<!-- node: preview/preview-panel/find, Opening and closing -->
<!-- node: preview/preview-panel/media/audio, Tracks -->
<!-- node: preview/preview-panel/media/video, Stepping and handoff -->
<!-- node: browser/tabs -->

Arrows stay in the file list. In List and Columns, **h** is parent, never the
sidebar. In Icons, **h** / **j** / **k** / **l** and arrows move among tiles.

| Key | Action |
| --- | --- |
| **h** / **Left** | List and Columns: leave the preview, or parent folder, closing the Miller child pane |
| **l** / **Right** | List and Columns: open a directory, or enter a file's preview when possible |
| **h** / **j** / **k** / **l** / arrows | Icons: move spatially among tiles. Do not enter a folder, leave the folder, or open preview. |
| **Enter** | Open the focused item, including files |
| **j** / **k** / **Up** / **Down** | List and Columns: next / previous item in listing order |
| **g g** / **Home** | First item |
| **G** / **End** | Last item |
| **Ctrl+U** / **Ctrl+D** | Half page up / down |
| **Ctrl+B** / **Ctrl+F** / **Page Up** / **Page Down** | Full page up / down |
| **H** / **L** / **Alt+Left** / **Alt+Right** | Back / forward in history |
| **Backspace** / **Alt+Up** | Parent folder |
| **i** | On a file: toggle the preview drawer without moving focus into it. On a directory: in Columns, open the next Miller column without moving focus into it (mirroring usually has already); in List and Icons, toggle the folder-peek popover. |
| **J** / **K** | Scroll the open preview without taking focus |
| **<** / **>** | While the open preview shows audio or video: move to the previous / next file of the same type, still playing if it was playing, without taking focus |
| **+** / **=** / **−** | Icons: one step larger / smaller thumbnails, the same steps as **Ctrl+Alt++** / **Ctrl+Alt+−** |

In Columns, the saved **Mirror columns selection** preference (on by default)
applies to the cursor: shortly after **j** / **k** / arrows land on a directory,
its contents open in the next Miller column without moving focus. On a file the
child column closes, and a previewable file opens the preview drawer when
**Single-click file previews** is also on; focus stays in the listing. With mirroring
off, cursor keys only move the cursor. While a **v** / **V** range is active,
mirroring waits, so walking the range never opens or closes a column. In List and Icons, cursor keys never open
a child column or a preview. **l** / **Right** enters a directory or a file preview.
In Columns, **i** on a directory opens the next column and leaves focus where it
is, even with mirroring off. A second press does not move focus. In List and Icons, **i** toggles
the existing folder-peek popover for the focused directory. That popover is the
directory peek, not the saved Folder peeking switch and not a file preview.
Pressing **i** again, or **Escape**, closes the popover. **Escape** does not close a
Miller column. **i** on a file opens the preview drawer if it is closed and
closes it if it is open; keys stay in the listing, so **j** / **k** keep moving
the cursor and the preview follows it. Use **l** / **Right** (List and Columns) or
**J** / **K** to read it. An unpreviewable file flashes `Nothing to preview`. In
an empty folder **i** does nothing.

In Icons, **+** / **=** / **−** (keypad **+** / **−** too) resize thumbnails while
the listing has focus, along the same 17 steps from 32 px to 256 px as
**Ctrl+Alt++** / **Ctrl+Alt+−**. The size slider follows, the size is saved as
dragging the slider saves it, and the bottom-right corner briefly shows
`Thumbnail size: 72px`, for example. **Ctrl+Alt+0** resets the size. **<** / **>**
skip local files named as video whose first 8 KiB read as text (such as
TypeScript source named `.ts`), and local audio files join those steps only
after a metadata probe finds a duration or their first 8 KiB do not read as text.

In **List** and **Columns**, **l** / **Right** on a previewable file opens the
preview if it is closed and moves keys into that pane. A further **l** / **Right**
stays there and does not open the file. Then **j** / **k** / arrows,
**g g** / **Home**, **G** / **End**, **Ctrl+U** / **Ctrl+D** / **Ctrl+B** / **Ctrl+F**, and
**Page Up** / **Page Down** scroll the document instead of the listing. **h** / **Left**
returns to the miller column or folder without closing the preview or going to
the parent; a following **h** still goes to the parent. Unpreviewable files and
empty folders flash `Nothing to preview`. Icons have no preview-entry key.
While the preview owns keys, an accent bar runs across the top of its header,
like the Miller column destination bar, and no column shows that bar. The listing
keeps its fill and location, and its cursor returns with the keys. Leaving the mode, clicking the listing, or
closing the drawer releases ownership; ownership never outlives the drawer.

### Preview keyboard ownership

Each preview surface owns a fixed set of keys (below). It also swallows the
listing's motion and selection keys (**j** / **k**, arrows, paging, **Space**,
**v** / **V**, **Ctrl+A**, **Ctrl+R**), so they never move or fill the listing
behind the drawer.

Listing commands no surface uses hand the keys back to the listing, with the
drawer still open, and run there on the previewed item:

- Folders: **Backspace**, **H** / **L**, **Alt+Left** / **Alt+Right** / **Alt+Up**, **g** places
  and **g +** / **g −**, **z** / **Z**. In a document or archive **g g** still goes to the top, and
  every other valid **g** step runs from the listing; an unknown second key
  flashes `Unknown chord` and leaves the keys in the preview.
- Prompts: **/** (except in a searchable document, where it opens find), **?**,
  **n** / **N**, **f**, **s**.
- Files: **o** / **Enter** (except where the surface uses **Enter**), **y**,
  **x**, **p** / **P**, **Y** / **X**, **d** / **D** / **Delete**, **a**,
  **r** / **F2**, **c**, **,**, **.**, **;**, **O**, **M** / **C**, **R**,
  **Ctrl+C** / **Ctrl+X** / **Ctrl+V**
  (a document or archive tree keeps **Ctrl+C**), **Ctrl+Shift+N**,
  **Alt+Enter**, and **Menu** / **Shift+F10**.

Window commands (**Q**, **F1**, **~**, **F5**, **Ctrl+K**, **Ctrl+L**, **Ctrl+,**,
**Ctrl+1** / **Ctrl+2** / **Ctrl+3**, **Ctrl+H**, **Ctrl+N**, **Ctrl+Shift+B**,
**Ctrl+Shift+M**, undo / redo, text size, and the Ctrl tab shortcuts) work
without moving the keys, as does any 10xer key bound to jump to folder or arrow
scope. From a focused preview, a non-typing hidden-files key toggles hidden
files only when both keymap tables hold it (like **Ctrl+H**); one held only
under `[keymap.tenxer]` stays in the preview and toggles nothing. A plain letter
added to a 10xer listing command (such as `rename = ["r", "e"]`) returns the
keys from a focused text preview and runs there. The exception is a text or
source preview shown in
SourceView rather than in recycled rows (see
[limits and fallback](document-previews.md#limits-and-fallback)): while it has the
keys, **Ctrl+1** / **Ctrl+2** / **Ctrl+3** and undo / redo do nothing. Return the
keys to the listing first, for example with **Shift+Tab**. Any other key is swallowed. Inside a text field,
**F1**, **Ctrl+Shift+M**, **Escape**, **Shift+Tab**, **F5**, **Ctrl+K**, **Ctrl+,**,
the Ctrl tab shortcuts, and text size still work; every other key is typed or
edits the text.

| Key | Document | Archive tree | Password field | Media |
| --- | --- | --- | --- | --- |
| **j** / **k** / **Up** / **Down** | Scroll | Move the member highlight | Typed / text editing | **Up** / **Down** volume; **j** / **k** swallowed |
| **h** / **Left** | Return to the listing | Archive parent; at the archive root, return to the listing | Typed / caret | **h** returns to the listing; **Left** seeks −5 s, **Shift+Left** −30 s |
| **l** / **Right** | Swallowed | Open the highlighted folder; a member file does nothing | Typed / caret | **Right** seeks +5 s, **Shift+Right** +30 s; **l** swallowed |
| **Enter** | Open the file from the listing | Same as **l** | Unlock | Open the file from the listing. A video opens in the default player; mpv, VLC, Celluloid, and MPlayer start where the preview stopped, unless Strata itself runs as a Flatpak. |
| **Space** | Swallowed | Swallowed | Typed | Play / pause |
| **i** | Close the drawer | Close the drawer | Typed | Close the drawer |
| **Home** / **G** / **End** | Top / bottom | First / last member | Caret (**G** typed) | Seek to the start / the last frame |
| Paging keys | Scroll half / full page | Swallowed | Text editing | **Page Up** / **Page Down** seek +30 / −30 s; **Ctrl+U** / **Ctrl+D** / **Ctrl+B** / **Ctrl+F** swallowed |
| **/** | Find in the document; see [document previews](document-previews.md#text-selection-and-find) | Listing find prompt, as **/** from the listing | Typed | Listing find prompt, as **/** from the listing |
| **0** | Swallowed | Swallowed | Typed | Seek to the start |
| **+** / **=** / **−** | Swallowed | Swallowed | Typed | Volume up / down |
| **m** | Swallowed (arms no bookmark chord) | Swallowed (arms no bookmark chord) | Typed | Mute / unmute (arms no bookmark chord) |
| **'** | Swallowed (arms no bookmark chord) | Swallowed (arms no bookmark chord) | Typed | Swallowed (arms no bookmark chord) |
| **<** / **>** | Swallowed | Swallowed | Typed | Previous / next file of the same type in the listing; playback continues if it was playing |
| **J** / **K** | Scroll | Scroll | Typed | Swallowed |
| **Shift+Tab** | Return to the listing | Return to the listing | Return to the listing | Return to the listing |
| **Escape** | Close find if it is open, otherwise close the drawer | Close the drawer | Close the drawer | Close the drawer |

Returning to the listing keeps the drawer open and lands on the same cursor.
Closing with **Escape** or **i** also returns the keys to the listing, so the
Miller column regains its destination bar. **i** therefore toggles the preview
from either side: open from the listing, closed from the preview. A focused
media timeline takes the Media keys above. A focused preview button or slider
(reached with **Tab** or the pointer) keeps GTK's own **Space** / **Enter** /
arrow handling; **Shift+Tab** and **Escape** still return or close. The volume
slider steps 0.1 with the arrows and 0.2 with **Page Up** / **Page Down**; **Home**
mutes and **End** sets full volume. Browsing archive members never extracts them, opens a listing
file, or changes the listing's cursor or fill. Unlocking a password-protected
archive hands the keys to its member tree. Rebinding `first_item` or `last_item`
under `[keymap.tenxer]` also moves to the top or end of a focused document and
the first or last member of an archive tree. **Ctrl+A** / **Ctrl+C** select all
and copy the document's text, never listing items; with **l** the keys go to the
document itself (text, source, or PDF) once it has rendered. In a document,
**Shift+Left** / **Shift+Right** / **Shift+Up** / **Shift+Down**, **Shift+Home**,
and **Shift+End** select text instead of scrolling, and **Ctrl+Home** /
**Ctrl+End** move the text caret to the start / end of the document. Keypad **/**
opens find like **/**. The find button's tooltip reads
**Find in preview (/)** while the mode is on and **Find in preview (Ctrl+F)**
while it is off; toggling the mode or rebinding `find_in_preview` updates the
tooltip of a preview that is already open. In media, keypad **+** / **−** also step the volume.

A password prompt shown by **i** or cursor movement leaves focus in the
listing, with no owner bar, so the cursor keeps moving; in List and Columns,
**l** / **Right** hands the prompt the keys. A plain archive shown the same way
highlights no member. A focused prompt owns the keys like any other
surface: the header shows the owner bar, the Miller column drops its bar, and
**i**, **h**, **j**, **k**, and **l** are typed into the password until **Escape**,
**Shift+Tab**, or unlocking moves focus. If the drawer is hidden for lack of room
when **l** is pressed, it takes the keys when it reappears for the same file;
moving the cursor first cancels that.

A PDF that needs a password to open shows **Preview unavailable** with
`This PDF is password protected.` and an **Open** button, which opens it in the
default application. In List and Columns, **l** / **Right** from the listing puts the keys on that
button, and with the keys already in the preview, **j** / **l** / **Down** /
**Right** move them to it. On the button, **Enter** presses it,
**h** / **Left** return the keys to the listing, and **j** / **k** / **l** and
the other arrows stay on it. The file chooser shows no **Open** button.

With 10xer mode off the default map is unchanged: an archive tree keeps its
arrow, **k** / **j** / **h** / **l**, **Enter**, **Space**, and **Escape** keys
described in [keyboard navigation](keyboard-navigation.md#navigating-an-archive-preview),
and media keys stay on **Ctrl+Alt**.

In **Icons**, **h** / **j** / **k** / **l** and arrows (including keypad) always
move to the next icon in that direction, including while the icons on screen are
search results. They stay in the current folder. They never open the preview
drawer, dismiss search, or transfer keyboard ownership into a preview. **Enter** /
**o** still open the focused item. **Backspace** / **Alt+Up** still go to the
parent.

**g g** is first item. **g h** is Home. In Columns, **g g** and **G** in a
column with no cursor land on its first and last entry.

## Selection

<!-- node: integration/10xer-mode, Selection -->
<!-- node: integration/10xer-mode, Escape -->
<!-- node: browser/scrolling, Middle-click autoscroll -->
<!-- node: browser/tabs, Drag cancellation -->

**Space** toggles the keyboard cursor, not pointer hover, and does not preview.
**i** toggles a file's preview without moving focus; in List and Columns,
**l** / **Right** enter it. On a directory **i** opens a column or toggles folder
peek.

| Key | Action |
| --- | --- |
| **Space** | Toggle the focused item and move down |
| **v** / **V** | Visual select / visual unset |
| **Ctrl+A** | Select all in the focused pane |
| **Ctrl+R** | Invert the selection |
| **Escape** | Dismiss the current interaction, one step per press; see the precedence below |

On a cursor-only row, **Space** adds that item and moves down; it does not
deselect it. After **Space**, **Ctrl+A**, **Ctrl+R**, or leaving visual,
**j** / **k** / **g g** / **G** / paging move the cursor without rewriting the
fill. **v** then motion starts a new range from the cursor. **V** subtracts the
walked span. In visual mode, **Space** toggles the cursor item without moving it.

A range walks the pane in displayed order, including List type groups, and only
rewrites the fill of that pane. Walking back toward the anchor restores the items
the range had covered; items toggled with **Space** stay toggled. The footer shows
**VISUAL** or **UNSET** while a range is active. Pressing the same key again or
**Escape** leaves visual mode and keeps the fill; the other key starts a new range
at the cursor. Opening another folder, moving to another pane, changing the view,
a pointer selection, **Ctrl+A**, **Ctrl+R**, or leaving 10xer mode also end the
range. In an empty folder **v** / **V**, **Space**, **Ctrl+A**, and **Ctrl+R**
flash `Nothing to select`.

**v** / **V** are the only way to select a range. Shift+arrow keys and
**Shift+Page Up** / **Shift+Page Down** do nothing in the listing; to select while paging,
start a range and use **Page Up** / **Page Down** or **Ctrl+D** / **Ctrl+U** /
**Ctrl+F** / **Ctrl+B**, which extend it like **j** / **k**.

### Escape precedence

During a drag of files, a tab, or a sidebar row (including one held over
another tab until that tab activated), **Escape** cancels the drag
and does nothing else: the selection, an open preview, and any filter stay, and
releasing the button afterwards moves, copies, or opens nothing. The next
**Escape** takes the steps below. Dialogs, the shortcut reference, text editors,
and an open folder-peek popover handle **Escape** before browsing; active autoscroll also stops before listing
dismissal. Closing the peek does not close a Miller column. In a footer prompt it
cancels that prompt: **f** clears its filter, **/** / **?** clear find highlights,
and a nonempty **s** keeps its results. An armed chord is canceled before any
listing action.

With no prompt or chord, each press takes the first applicable step:

- **Recursive `s` results:** leave visual mode (keep the fill), dismiss find
  highlights, close an open preview, then dismiss the results. Dismissal
  restores an earlier committed **f** filter if one existed; otherwise it
  restores the directory listing.
- **Ordinary listing or `f` results:** leave visual mode over the `f` results
  (keep the fill), dismiss the hidden filter, dismiss find highlights, leave
  visual mode (keep the fill), close an open preview, then clear the selection.
  A fill made on the `f` results goes away with them.

While the preview owns keys, **Escape** closes an open find bar, then the drawer,
before any other step, and closing the drawer returns keys to the listing. Unlike **h** while the preview owns keys, the
preview-close step actually closes the drawer. Leaving visual mode or closing a
preview can therefore require an extra **Escape** before retained search results
disappear. Once nothing is left to
dismiss, **Escape** does nothing: it never closes a Miller column or the window.
The sidebar and header controls take the same steps; clearing a filter or
closing the preview from there returns focus to the file list.

## Tabs

<!-- node: browser/tabs, Creating and closing -->
<!-- node: browser/tabs, Reopening -->
<!-- node: browser/tabs, Switching -->
<!-- node: browser/tabs, Reordering -->
<!-- node: browser/tabs, Opening folders in a new tab or window -->
<!-- node: app/keyboard-shortcuts, Matching -->

From the listing, press **t**, then a second key. The footer shows **t-** and
its available commands. **Escape** cancels the chord; text fields, menus, and
file-chooser requests do not arm it.

| Chord | Action |
| --- | --- |
| **t n** | Open a new tab at the current location |
| **t x** | Close the active tab (the last tab closes the window) |
| **t t** | Select the previous tab in strip order, wrapping from first to last |
| **t 1–9** | Select tabs 1–9 in their current order |
| **t 0** | Select tab 10 |

The digit step also accepts Shift with the digit.

The shared Ctrl-based tab shortcuts also remain available: **Ctrl+T** creates a
tab, **Ctrl+W** closes it, **Ctrl+Shift+T** reopens the last closed tab,
**Ctrl+Tab** / **Ctrl+Shift+Tab** cycle tabs, and
**Ctrl+Page Up** / **Ctrl+Page Down** select the previous / next tab, wrapping
at either end. **Ctrl+Shift+Page Up** / **Ctrl+Shift+Page Down** move the
active tab left / right, stopping at either end of the strip.
**Ctrl+Shift+1** to **Ctrl+Shift+9** and **Ctrl+Shift+0** select a tab directly. Hold **Ctrl+Shift** to
show square number badges; **0** identifies the tenth tab. Switching to a tab
restores focus inside its browser view, sidebar, or preview; focus left on the
tab strip, header, or footer is not restored, so returning focuses the listing's
cursor. See [browser tabs](keyboard-navigation.md#browser-tabs).

A tab closed with **t x** or **Ctrl+W** can be reopened with **Ctrl+Shift+T**:
it returns at its location and former position and is selected. Repeated
presses reopen closed tabs newest first, up to 20 per window. A reopened tab
starts with a fresh selection, history, and preview. Closed tabs belong to their
window and are not saved, and **Ctrl+Shift+T** also works from text fields such
as the location bar. With nothing to reopen it does nothing.

**Ctrl+Enter** on a focused folder opens it in a new tab and **Shift+Enter** in
a new window; keypad **Enter** works too. **Ctrl+Shift+Enter** does nothing,
although the default map opens a new tab with it. On a file, **Ctrl+Enter** and
**Shift+Enter** open it like **Enter**. The file chooser opens no tab or window; in a folder request
**Ctrl+Enter** chooses the folder (see [File chooser](#file-chooser)).

## Files

<!-- node: integration/10xer-mode/file-verbs, Targets -->
<!-- node: integration/10xer-mode/file-verbs, Clipboard -->
<!-- node: integration/10xer-mode/file-verbs, Delete and restore -->
<!-- node: integration/10xer-mode/file-verbs, Create and rename -->
<!-- node: integration/10xer-mode/file-verbs, Move and copy -->
<!-- node: integration/10xer-mode/file-verbs, Listing commands -->
<!-- node: integration/10xer-mode/file-verbs, Open With and actions -->
<!-- node: browser/view-modes/folder-views, Remembering values -->
<!-- node: app/keyboard-shortcuts, Matching -->

With an empty fill, **y** / **x** / **d** act on the focused item. Typical flow:
cursor or **v** then motion → **y** / **x** → **h** / **l** / **g h** / **g 1**
→ **p**.

| Key | Action |
| --- | --- |
| **y** / **x** | Yank / cut the selection (or the focused item) |
| **p** | Paste. Keep Both is focused on conflicts when that button is offered, after **x** as after **y**; otherwise Replace is. |
| **P** | Paste. Replace is focused on conflicts. **Ctrl+V** does the same. |
| **Y** / **X** | Clear copy/cut marks and this process's clipboard payload. Does not wipe another application's clipboard. |
| **d** / **Delete** | Move to Trash with confirmation; **d d** confirms |
| **D** / **Shift+Delete** | Delete permanently with confirmation. Its **Permanently delete …** button, or **Delete …** when every item is on a network location, is focused. |
| **r** / **F2** | Rename the focused item in the footer prompt |
| **a** | Create a file. A trailing `/` makes a folder (stripped before validation). Conflicts error instead of uniquifying. |
| **o** / **O** | Open / Open With |
| **M** / **C** | Move / copy the selection (or the focused item) to a folder typed in the footer |
| **R** | Restore the selection (or the focused item) from Trash, with confirmation |
| **c c** / **c n** | Copy path / name. **c c** copies plain, unescaped local paths (with a trailing `/` on folders). |
| **; 1**–**; 9** / **; 0** | Run the first 10 matching custom actions on the selection or focused item |
| **; . 1**–**; . 9** / **; . 0** | Run the first 10 custom actions for the keyboard-focused folder |
| **; t** | Open a terminal in the keyboard-focused folder |
| **; c** | Compress the selection (or the focused item) |
| **; e** / **; E** | Extract the archive here / to a folder typed in the footer |
| **.** / **Ctrl+H** / **Ctrl+.** | Show or hide hidden files |
| **, a** / **, m** / **, s** / **, e** / **, x** / **, b** / **, u** | Sort by name / modified / size / type / extension / created / unsorted. Shift reverses (Unsorted has no direction). |
| **, n** / **, l** / **, c** | Name order: Natural / Alphabetical / toggle case-sensitive names |
| **, f** | Toggle **Folders first** (application-wide) |
| **Ctrl+Z** | Undo the last file operation |

Press **;**, then **1**–**9** or **0** (tenth slot) to run one of the first ten
custom actions that match the focused item, or the filled selection when one
exists; Shift with the digit works too. The panel over the **;-** pill lists them. Matching, order, and
confirmation follow the context-menu catalog: top-level actions come before the
**Actions** submenu's, and disabled or unavailable actions, filter misses,
non-native locations, and an 11th match are omitted. A vacant slot flashes
`No action N` and does not run a different action. The digit checks the catalog
and targets again: if the targets changed since **;**, it flashes
`Selection changed`, and if the slot now holds another action, `Actions changed`;
neither runs anything. A confirming action asks first, and a run shows in Jobs
like one started from the context menu. See [custom actions](custom-actions.md).

**; .** switches the panel to the first ten custom actions offered by the
keyboard-focused folder's background menu (in Columns, the column holding the
cursor), whatever the cursor or selection is on. The pill reads **; .-**, and
**1**–**9** / **0** (Shift with the digit works too) run that action with the
folder as `{paths}` and `{parent}` and `STRATA_ACTION_SOURCE=background`, even
in an empty folder. **;** then a digit still targets the fill or cursor item
with `STRATA_ACTION_SOURCE=selection`. A vacant slot flashes `No action N`, a
focused folder change since **; .** flashes `Folder changed`, and a changed
action flashes `Actions changed`; none runs anything. At `/`, in Trash, or in
another non-local place, **; .** lists only `No matching actions`, and a digit
flashes `No action N`. Any key after **; .** other than a digit (such as **t**)
cancels with `Unknown chord`. Rebinding `actions.folder` under `[keymap.tenxer]`
updates the **;** panel, the pill (for example **; f-**), and its digit steps;
binding a lettered **;** step to `.` runs that step instead of folder actions.

**; t** opens a terminal in the keyboard-focused folder, the pane holding the
cursor, whatever the cursor or selection is on. After the actions, the panel
lists **; .** (**Actions for this folder…**), **; t**, **; c**, **; e**, and
**; E**. In Trash and other non-local places it flashes
`Can’t open a terminal here`. **Ctrl+Alt+T** keeps its own rule and prefers a
single selected folder; see [Not bound](#not-bound) for where it still works in this mode.

**; c** opens the Compress dialog for the fill, or the cursor item when nothing
is filled; items without a local path flash `Can’t compress these items`.
**; e** extracts one archive beside itself, as the context menu's
**Extract here** does, and selects the result: a single top-level entry lands
as-is, and several land in a folder named after the archive. **; E** opens `extract to ›` for
that archive. Both take the one-item fill or the cursor item: a larger fill
flashes `Extract one archive at a time`, and anything that is not a local
archive flashes `Not an archive`. Empty folders flash `Nothing to compress` /
`Nothing to extract`.

**M** (`move to ›`) and **C** (`copy to ›`) fix the fill, or the cursor item
when nothing is filled, when the prompt opens; **Up** / **Down** choose among the
listed folders and never move the cursor away from them. Typing lists
destination folders through the [folder picker](#folder-picker). **Enter**
moves or copies into the chosen folder and keeps you in the current one; a moved
cursor item hands the cursor to its neighbor, as **d** does, without adding the
neighbor to the fill. Conflicts ask as **p** does, with Keep Both focused when it
is offered. Neither prompt lists the folders being sent or anything inside them,
and **M** does not list the folder the items are already in. A typed path is
still checked: a path ending in `/` that does not exist (`No such folder`), a
file (`Not a folder`), a move back into the source folder
(`Already in this folder`), or a folder inside one of the moved or copied
folders (`Can’t put a folder inside itself`) keeps the prompt open with the
reason. Text that names no existing folder, such as `/tmp/newdir` or `nowhere`,
does not show `No such folder`: **Enter** acts on the chosen match from the
list, or shows `No matching folders` when nothing is listed. Empty **Enter**
closes the prompt. **Escape**, focus
leaving the prompt, another prompt, leaving the mode, or closing the window
discard it. Items that cannot be moved flash `Can’t move these items`; an empty
folder flashes `Nothing to move` / `Nothing to copy`. **; E**'s `extract to ›`
uses the same picker and rules and also stays in the current folder.

**R** restores the fill, or the cursor item, from Trash through the same
confirmation as the context menu's **Restore**. Outside Trash it flashes
`Only items in Trash can be restored`; an empty Trash flashes
`Nothing to restore`.

**, a** / **, m** / **, s** / **, e** / **, x** / **, b** / **, u** sort the
focused pane by name, modified time, size, type, extension, creation time, or
Unsorted, ascending; with Shift (**, A** / **, M** / **, S** / **, E** /
**, X** / **, B**) descending (Unsorted has no direction). **, n** and **, l**
set the focused pane's name order to Natural or Alphabetical, and **, c**
toggles case-sensitive names. **, f** toggles the application-wide **Folders
first** setting while keeping the pane's sort field and direction; in Recent,
**, f** closes the chord with no message. **, N**, **, L**, **, C**, and **, F**
cancel with `Unknown chord` and leave the order unchanged. With a sort step
rebound under `[keymap.tenxer]`, Shift with the new key sorts descending; a
hand-edited key bound directly to one step wins over another step's
Shift-reversed key. The pane keeps its cursor and fill, other open Miller
columns keep their order, and the choice (including name order and case
sensitivity) is saved like a sort chosen from the pane menu or a List heading:
for this folder when **Remember sort and icon size per folder** is on (the
default, including local FUSE overlays such as mergerfs, gocryptfs, and bindfs),
otherwise as the default sort. In Trash, Recent, remote shares, and other
unremembered folders, the sort stays with the open column, including across
column-strip rebuilds. List headings show the new sort, so clicking
one afterwards reverses what is actually applied. **.** / **Ctrl+H** /
**Ctrl+.** change the saved hidden-files preference in every window, including
over **f** results; clearing a filter never reveals hidden files on its own.

**y** / **x** / **d** / **c c** / **c n** take the focused pane's fill, or its
cursor item when nothing is filled, including on **f** and **s** results. **c c**
copies plain, unescaped local paths, one per line, with a trailing `/` on
folders; non-UTF-8 local paths fall back to a `file://` URI, and remote
locations copy their display path. A
hovered row, a parent folder, and a Miller column's open-path marker are never
targets. **y** and **Ctrl+C** show the copy icon on those items, and **x** and
**Ctrl+X** show scissors; cut wins when both could apply. The marks follow
view changes and every window, and go away when another application takes the
clipboard. Nothing moves until a paste completes, and a completed cut move
clears its marks.

**p** / **P** / **Ctrl+V** paste into the same directory as the default map's
**Ctrl+V** (see [keyboard navigation](keyboard-navigation.md#input-precedence)),
and pasting never changes pointer or keyboard ownership. Focusing a conflict
button does not choose it: nothing changes until you accept, and Cancel or
**Escape** leaves both items untouched. Keep Both is offered for moves as well
as copies.

**d** / **Delete** show a **Move … to Trash?** confirmation (for example
**Move 3 items to Trash?**) with its confirm button focused; pressing **d** again confirms it, so **d d** trashes. **D** / **Shift+Delete**, and **d** inside Trash, show the permanent
deletion confirmation with its confirm button focused, so **Enter** confirms, and **d**
there does nothing. In a folder whose listing reports no Trash support (such as
a tmpfs, a FUSE mount that already refused Trash, or a folder opened as
administrator), **d** / **Delete** open a permanent confirmation instead, stating
that the location doesn't support Trash, with Cancel focused, so **d d** does
not delete there. Errors appear in
the usual operation dialogs, and **Ctrl+Z** undoes what the default map can undo.
In Columns, **d** with focus in an open folder's empty child column asks to
trash that folder. While **f** or **s** results show no hits, **d** and **D**
flash `Nothing to delete` and leave the open folder alone.

**a** opens `create ›` in the footer. **Enter** creates an empty file with exactly
the typed name in the keyboard-focused folder; spaces and Unicode are kept. A
trailing `/` makes a folder instead and is removed before the name is checked. An
empty name, `.`, `..`, or a name containing `/` keeps the prompt open with the
reason, and so does a name already taken (including by a broken link), which
shows `“…” already exists`, so you can fix it. A name the location would store
as another also keeps the prompt open with the reason, such as
`Names in this location can’t contain “:”` for `x:y` on a FAT drive,
`“CON” is a reserved name in this location`, or `The name is too long` for a
300-character name. Nothing is renumbered, replaced, or followed. The check
runs in the background; editing or dismissing the prompt before it finishes
creates nothing. **Escape**, focus leaving
the prompt, a clicked row, another prompt, leaving the mode, or closing the
window discard the name. **Ctrl+Shift+N** still adds a numbered **new folder**
and renames it in place. Trash and Recent flash `Can’t create items here`.

**r** / **F2** open `rename ›` in the footer for the focused item: the cursor
item, or the focused **f** / **s** hit, never the fill, a hovered row, or an
open-path marker. The current name is filled in with a file's stem (or a
folder's whole name) selected, as inline rename selects it. The item is fixed
when the prompt opens; **Up** / **Down** do not move the cursor while it is open.
**Enter** renames the item to exactly the typed name and keeps its contents; an
unchanged name does nothing. In a local folder, the name may be a relative path
such as `nested/b.txt` or `../b.txt`: missing folders along the path are created
and the item moves into them. Moving into a subfolder such as `nested/b.txt`
lands the cursor on the outermost item in the original folder (`nested`), while
moving up with `../b.txt` selects the moved item in the parent column in Columns
(and simply leaves the original folder in List and Icons). A path component that is already a file or
link keeps the prompt open with `“<name>” is not a folder` (for example
`“b.txt” is not a folder`), and a trailing `/` on an existing file keeps it open
with `An existing file can’t become a folder`, changing nothing on disk. Renaming
a focused filter result keeps it focused and selected under its new name, while
moving it to another folder with a relative path drops it from the filter
results. An invalid name, or one the location would store
as another, keeps the prompt open with the reason, as in `create ›`. A name
already taken, including by another hard link to the same file, shows
`“…” already exists`, such as `“Link.txt” already exists`; nothing is replaced.
On a case-insensitive location, such as a FAT or exFAT drive or an SMB share,
changing only the case of the item's own name renames it. Permission errors
leave the original name and show the usual rename error. Editing or dismissing
the prompt while the name is still being checked renames nothing.
**Escape**, focus leaving the prompt, a clicked row (which keeps its selection),
another prompt, leaving the mode, or closing the window discard the typed name.
Trash items flash `Can’t rename items here`. The context menu's **Rename** and a
new folder from **Ctrl+Shift+N** still edit the name in place.

Empty folder: **y** / **x** / **d** / **r** / **Space** flash
`Nothing to yank` / `cut` / `delete` / `rename` / `select`, and **c c** /
**c n** flash `Nothing to copy`. **i** in an empty
folder does nothing; on an unpreviewable file it flashes `Nothing to preview`. In
List and Columns, empty-folder and unpreviewable-file **l** / **Right** flash
`Nothing to preview`. With an empty clipboard, **p** and **P** flash
`Nothing to paste`. **x** on items that cannot be cut flashes
`Can’t cut these items`.

**O** looks up file types and application choices asynchronously for the fill,
or the focused item, and opens the Open With chooser without launching anything
itself. When any target is in a folder opened as administrator, **O** opens no
chooser and flashes `Other applications can't open files in a folder opened as
administrator. Preview the file here, or copy it to another folder first.`
Unless Strata itself runs as a Flatpak, for a mixed selection,
Recommended Applications contains handlers shared by every selected type; Other
Applications remains available for an explicit choice. When Strata runs as a
Flatpak, **O** shows the desktop's own application chooser instead, one file
after another; dismissing one stops the rest. A new key, selection/focus change, navigation, mode exit, or closed
window prevents an older lookup from opening a chooser over the new interaction.
Unreadable files and broken links flash an error instead of guessing a type from
the first item, and so does a selection no application can open, unless Strata
runs as a Flatpak. An empty
folder flashes `Nothing to open`.

## Places

<!-- node: integration/10xer-mode/places, The `g` chord -->
<!-- node: integration/10xer-mode/places, Pins -->
<!-- node: integration/10xer-mode/places, `go ›` -->
<!-- node: app/keyboard-shortcuts, Matching -->

Press **g**, then a second key. The chord stays armed while the footer **g-**
pill is showing beside the **10X** pill, and a panel over the pill lists the valid second keys; it
never takes focus, so the next key still completes the chord. Pressing **AltGr**
alone or a layout-switch key leaves an armed chord armed. While the sidebar
shows full rows, not the narrow icon rail (whether you chose it or the window
ran short of room), keycaps appear on Home (**h**), Downloads (**d**), Trash (**t**), Network (**n**),
Recent (**r**), Documents (**k**), Music (**m**), Pictures (**p**), Videos (**v**), and
visible PINNED rows (**1**–**9** in display order). All seven chords — **g**,
**c**, **,**, **;** (and **; .**), **t**, **m**, and **'** — share this footer
pill and panel; the panel shows only while the armed chord has rows, filling in
when rows arrive after arming and staying hidden when none exist. The second key completes only that chord: **, a** /
**, m** / **, s** / **, e** sort instead of create / search, and search-result
**j** / **h** cannot steal a pending **g**, **c**, **;**, **t**, **m**, or **'**.
Sort-chord **, q** / **, t** cancel with `Unknown chord`.

| Second key | Destination |
| --- | --- |
| **g** | First item |
| **f** | Follow search result: open the folder holding the hit under the cursor, with that item selected. Ends the search. Without hits: `Nothing to reveal`. |
| **h** | Home |
| **d** | Downloads. Missing: `No Downloads folder`. |
| **c** | Config (`~/.config`). Missing: `No .config folder`. |
| **t** | Trash |
| **n** | Network |
| **r** | Recent |
| **k** | Documents. Missing: `No Documents folder`. |
| **m** | Music. Missing: `No Music folder`. |
| **p** | Pictures. Missing: `No Pictures folder`. |
| **v** | Videos. Missing: `No Videos folder`. |
| **1**–**9** | Visible PINNED rows in sidebar order. Missing: `No pin N`. |
| **+** / **−** | Pin / unpin the folder under the cursor, or the focused pane's folder when the cursor is on a file or the pane is empty |
| **Space** | Footer `go ›` — pick a folder with the [folder picker](#folder-picker), or type a path or URI |
| **Escape** | Cancel |

An unknown second key cancels with `Unknown chord`.

**g c**, **g d**, **g k**, **g m**, **g p**, and **g v** check the folder in the
background before opening it. A
folder counts as missing only when the path is not a folder, or it is gone from
a parent that holds other entries and no mount points; only then does the
`No … folder` message flash. A folder on an unplugged drive therefore opens
and the pane shows its error, and so does one whose check is still running
after 2 seconds. If you navigate elsewhere while the check runs, your
navigation wins. When the requested Downloads, Documents, Music, Pictures, or
Videos folder is not configured, its message flashes at once.

**g +** (also keypad **+**) adds the folder to PINNED, waits for the bookmark
save, and reports its saved **g** digit when it is among the first nine visible
pins, for example `Pinned “Projects” as g 3`; a pin beyond the first nine
flashes `Pinned “Projects”` with no digit, and if the save leaves the folder
unpinned it flashes `Can’t pin “Projects”`. **g −** (also keypad **−**) removes it and
flashes `Unpinned “Projects”`. A folder already pinned flashes
`“Projects” is already pinned`; unpinning one that is not pinned flashes
`“Projects” isn’t pinned`. **g** then Shift+keypad **+** or Shift+keypad **−**
neither pins nor unpins. Where a top-row key types **+** or **−**, as on
AZERTY, **g** then that key pins or unpins instead of opening a pin. The digit
steps also accept Shift with the digit. Home, the standard folders, Trash, and
other places with their own sidebar rows flash `Can’t pin “…”`.

**g Space** opens **go ›** in the footer instead of toggling the selection.
Typing never navigates; it lists matching folders through the
[folder picker](#folder-picker). **Enter**, or a click, opens the chosen folder.
When nothing is listed, such as for a URI or a path no folder matches, or when
the typed path names an existing file or folder, **Enter** submits the text through the same navigation as the location bar
(**Ctrl+L**), including quoted or shell-escaped paths and `file://` URIs. `.` and `..` in a local path resolve as text, without checking the
filesystem. A path naming a file opens its folder with the file selected, and
URI input is submitted unchanged (apart from one pair of surrounding quotes), except that a password typed in the URI moves
into the mount operation instead of the location. A missing or unreachable
destination shows the location bar's error and leaves the current folder open.
Empty **Enter** just closes the prompt. **Escape** cancels without navigating;
clicking a listing row ends the prompt and keeps the clicked selection. The
entry is cleared on submit, **Escape**, focus loss, a replacing prompt, and mode
exit, and it keeps no undo history, so reopening the prompt or another window
cannot recover typed credentials. Anything that looks like a URI (`scheme://`,
a scheme the location bar opens such as `sftp:`, `//host`, `\\host`, or
`user@host:`) lists nothing and is never searched,
mounted, or probed before **Enter**.

### Letter bookmarks

With the file listing focused, press **m** then a lowercase letter **a**–**z**
to save the keyboard-focused pane's current local folder under that letter (a
selected child folder is not saved), and press **'** then the letter to jump
back. **m** shows the **m-** pill and a one-row panel (**a–z** **Save
bookmark**); saving flashes `Saved bookmark <letter>` and replaces any earlier
folder under that letter without changing other letters. A non-local folder such
as Trash or Network flashes `Only local folders can be bookmarked` and saves
nothing. A save is never canceled, so it always reports `Saved bookmark
<letter>` or `Could not access bookmarks: …`, even after later keys or
navigation.

Letter bookmarks are separate from sidebar pins, shared by all windows, and
saved across restarts in `$XDG_DATA_HOME/strata/letter-bookmarks.json` (by
default `~/.local/share/strata/letter-bookmarks.json`) as
`{"entries":{"<letter>":"file://…"}}`. Unknown fields are ignored on read,
non-UTF-8 paths survive unchanged, and a broken JSON file is replaced on the
next save. Each save drops unusable keys or non-local URIs and fails without
touching the target if the file is a symlink.

**'** arms the jump chord with the **'-** pill; once the file is read, the panel
lists each saved letter beside its full folder path, leaving out unused letters
and unusable entries. With no saved bookmarks, **'** shows only the **'-** pill
and no panel. If the file cannot be read or parsed, it flashes `Could not access
bookmarks: …` and cancels the chord. Pressing **Escape** before the panel loads
keeps it from appearing, and pressing **m** right after keeps **m**'s panel.

**'** then a saved letter navigates the focused pane after a folder check
succeeds within 2 seconds; a missing, unreadable, non-local, or timed-out folder
flashes `Bookmark <letter> is unavailable` and leaves the listing unchanged. An
unsaved letter flashes `No bookmark <letter>` without canceling an
already-running **g** folder check. While a jump's folder check runs, any
non-modifier key cancels it and is consumed without running another command;
focus leaving the listing, leaving 10xer mode, a user selection or focus change,
navigation, or a folder load or rescan also cancels the pending jump silently
(an external deletion of the focused item does not).

After **m** or **'**, a digit, Shift+letter (such as **A**), or Ctrl/Alt/Super
with a letter flashes `Unknown chord`. On non-Latin layouts, letter slots read
the Latin fallback, so on Russian, **m** then the key in **z**'s place saves
bookmark `z`. On layouts where **'** is a dead key, such as US International
(`us(intl)`), **'** composes an accent instead of arming the chord and the next
letter runs its own command; rebind `bookmark_go` in **Settings → Keyboard** to
a key that is not dead there. **m** and **'** can be rebound as `bookmark_set`
and `bookmark_go` under `[keymap.tenxer]`, while the **a**–**z** letters stay
fixed. In the default map, **m** and **'** arm nothing; in text fields they type
as text; document and archive previews swallow both; media previews keep **m**
for mute; and the file chooser refuses both with `Not available in the file
chooser`.

## Prompts

<!-- node: integration/10xer-mode/search, Find -->
<!-- node: integration/10xer-mode/search, Filter -->
<!-- node: integration/10xer-mode/search, Search -->
<!-- node: integration/10xer-mode/places, `z` and `Z` -->
<!-- node: integration/10xer-mode/places, Folder picker -->
<!-- node: integration/10xer-mode/file-verbs, Create and rename -->
<!-- node: integration/10xer-mode/file-verbs, Move and copy -->
<!-- node: integration/10xer-mode, Keymap ownership -->
<!-- node: app/shortcut-reference, Opening and closing -->

Typed commands use the footer, never the pane filter revealer or the global
search dialog. **Enter** submits, **Escape** cancels. **Up** / **Down** move the
listing or pick a history candidate without leaving the prompt. Clicking a
listing row closes the prompt and keeps that selection. An **Enter** that an
input method uses while composing does not submit the prompt; one it passes
back does. While a footer prompt or another text field, such as the location
bar, has focus, **~** is typed into it; **F1** still opens the reference. No
command takes a plain digit or punctuation key while a text field has focus, so
the first key of a Zhuyin syllable reaches the input method. Input method
switch keys such as fcitx5's **Ctrl+Space** reach it too. Each prompt's entry is named
for screen readers after the label it shows, such as `filter:` or `go ›`.

| Key | Action |
| --- | --- |
| **/** / **?** | Find next / previous name in this listing. Does not hide rows. Enter keeps matching substring highlights; **Escape** from the listing dismisses them. |
| **n** / **N** | Repeat the last find. **N** reverses. |
| **f** | Fuzzy name filter for this folder (hides non-matches). The footer shows `filter: …` until dismissed. |
| **s** | Fuzzy path search below the current folder (cap 100). The footer shows `search: …` until dismissed. Prompt **Escape** keeps hits; listing **Escape** follows the precedence above. |
| **z** | Jump to a visited folder (name match, then frecency) |
| **Z** | Jump to a recently visited folder (last visit first) |
| **a** | Create |
| **r** | Rename |
| **M** / **C** | Move / copy to a typed folder (`move to ›` / `copy to ›`) |
| **; E** | Extract the archive to a typed folder (`extract to ›`) |
| **Up** / **Down** | Choose a listed folder in the go, jump, recent, move, copy, and extract prompts |
| **Tab** | Write the chosen folder into the go, move, copy, or extract prompt |

**/** is a cursor jump; **f** hides non-matches. The prompt covers the footer and
stays focused while you type. Matching is a case-insensitive substring of the
name, searched in display order from the cursor and wrapping at either end.
Matching substrings stay highlighted in the theme's accent color after Enter in
Columns, Icons, and List. **Escape** from the listing dismisses those highlights without hiding rows.
Empty **/** with Enter closes the prompt and changes nothing. **Escape** from the
prompt cancels without leaving highlights. Pressing **/** again shows the
prompt. **n** repeats the last query, including multi-character input, in its
original direction; **N** reverses it, and either shows the highlights again.
A miss reports `No matches for “…”` and leaves the cursor where it was.
**n** / **N** before any find flashes `No previous find`. Moving
focus out of the prompt (clicking a row, another pane) discards it; the
committed query is kept per tab and forgotten when the mode is left.

**f** filters as you type. Enter on **f** commits the filter, closes the prompt,
and returns keyboard focus to the filtered listing (its first result once the
results arrive) without opening an item. A following **Enter** opens the
focused item. The default map's accent outline on the result **Enter** opens
never appears in this mode, and editing the query keeps the selected result.
Opening **f** again pre-fills the current query. Empty Enter,
**Escape** from the prompt, or **Escape** from the list clears it. Moving focus out of
the prompt keeps what was typed. View rebuilds keep the filter and the funnel
collapsed. While a filter is active, the footer count is the displayed result
count, including zero, with a file/folder breakdown in its accessible description; motion,
**Enter**, and **Ctrl+R** act on the results, never on the hidden directory's
cursor or fill.

While typing in the **f** prompt, typing **/** enters the first displayed match
if it is a folder (including partial or fuzzy matches), clears the query, and
keeps the **f** prompt focused in the new folder with the listing unfiltered, so
`doc` `/` `proj` `/` walks down levels. Once **Up** or **Down** has moved the
result cursor since the query last changed, **/** enters the highlighted result
instead; editing the query or reopening **f** returns to the first result. This
works in Columns, Icons, List, the file chooser (without accepting the request;
**Escape** closes the filter and a second **Escape** cancels the request), and
remote shares filtered in place. An empty or whitespace-only query, no matches,
or a file as that result leaves the folder, query, and focus unchanged without
typing `/`. Typing **/** over a selected query (such as after **Ctrl+A**) enters
the folder without deleting the query first, overwrite mode restores the
overwritten character, and layouts where `/` needs Shift (such as German
**Shift+7**) work too. Input methods whose code starts with `/` (Zhuyin,
Array30, Boshiamy) still compose: only a lone committed `/` (or pasting a lone
`/`, not `/Projects`) enters a folder. While indexed results are pending, **/**
waits for the first match or for indexing to end (a file arriving first ends the
wait without navigating); while a folder is still listing, **/** waits until a
folder is the first match or listing ends. Editing the
query, **Escape**, focus leaving the prompt (even if it returns before closing),
or navigating elsewhere cancels the wait. In **s**, **/**, and **?** prompts,
`/` is plain text.

**s** always searches the current folder tree, not every indexed root, and
matches paths below it the way fzf does: each space-separated term must match
somewhere in a hit's path, in any order, as a fuzzy subsequence, so
`git trading readme` finds `git/trading/README.md`. Each term is tried
against the hit's name first, then against its whole path. A term written
`'term` must appear as one unbroken run of characters, `^term` must start the
hit's name or its path, `term$` must end it, and `!term` excludes paths that
contain it. Terms ignore case. Hits whose names match more terms rank
first, then closer matches; among similar matches, folders visited often and
recently, and files inside them, rank higher. The characters a hit's name
matched stay highlighted in the theme's accent color; while find highlights
show, they replace them. Find, **f**, and **s** highlights recolor at once
when the theme changes. **f** uses the same terms and highlights, but never
recurses: it ignores **Include subfolders** and matches only the names of the
folder's own items, so `rep md` keeps `gamma-report.md`. Wildcard filter
patterns do not apply in either. **S** is unbound; there is no content search.
**Enter** on **s** applies the query, closes the prompt, and returns keyboard focus to the results,
on the first hit when there is one. It does not open that hit. A following
**Enter** opens it through ordinary item activation, not **Open search results
directly**. **Ctrl+K** global search is unchanged. **Escape** from the prompt keeps
the hits so **v** / **V** / Space / **i** can use them (and **Right** in List and
Columns). From those results, **Escape** dismisses visual mode, find highlights, and an open
preview before dismissing search, as described above. In List and Columns, **h** dismisses
search directly unless the preview owns keys, in which case it first returns to
the hits without closing the preview. In Icons, **h** / **j** / **k** / **l** and
arrows move among the result icons and do not dismiss search or open an item.
Search dismissal restores a previously committed **f** filter, or the unfiltered
directory otherwise. Empty **Escape** cancels without retaining search results.
The footer count is the displayed hit count, not the hidden directory's fill.
If another program deletes the cursor's file while the **f** or **s** prompt has
focus, focus stays in the prompt. If another program renames or moves the
searched folder, the **s** search ends; a search in a shallower Columns column
stays.
At its left end, the footer shows the search hit under the cursor as a path
relative to the searched folder. When space is short, an ellipsis replaces the
end of its folder part so the file name stays readable; the accessible name has
the full path. While focus is outside the hits, such as in a menu, the sidebar, or **F1**, the
footer keeps the last hit the cursor rested on. **f** filters show no path. Pressing **s** again while hits are showing
pre-fills their query. A new query,
navigation (including opening a directory hit), leaving the mode, or closing the
window discards the previous query's pending hits; a view change keeps the
search. A folder without a local path, such as Network, flashes
`Nothing to search`.

**z** (`jump ›`) and **Z** (`recent ›`) pick from the folders Strata has
opened, the same saved history as the default map's **Ctrl+Shift+K**, not a
zoxide database. They match each folder's full path with the same terms as
**s**: space-separated fuzzy terms in any order, `'term`, `^term`,
`term$`, and `!term`, so `z dev str` finds `~/dev/strata`. **z** ranks
folders whose names match more terms first, a name typed exactly first among
those, then by how often and how recently each folder was opened; **Z** keeps
matching folders in last-visit order. The folder already open is left out. Candidates list above the footer
as you type, including for empty input, with the first one chosen. **Up** /
**Down** choose another row (wrapping) while the entry keeps focus, and the
footer shows the position, such as `2 of 5`. **Enter** or a click opens the
chosen folder once. Editing the text lists
fresh candidates and chooses the first again. A miss shows
`No matching folders`, and **Enter** then leaves the prompt open without
navigating. **Escape**, focus loss, a replacing prompt, and leaving the mode close
the prompt without opening a candidate.

### Folder picker

**g Space**, **M**, **C**, and **; E** pick a folder from a list above the
footer, like **z**. Typed text is matched against the paths of folders below the
open folder with the same terms and ranking as **s**, but only folders are
listed (up to 100). Folders that `.gitignore` or `.ignore` files exclude, and
generated trees such as `node_modules/`, `target/`, and `.cache/`, are not
listed; type their path to choose them. A folder the whole query names outright comes first: one at
exactly that path below the searched folder, then any with exactly that name,
however often other folders were visited. Hidden folders are listed when the
listing shows them or a term starts with `.`. Searches from `/` skip `/proc`,
`/sys`, and `/dev`, and a search below a typed path starts once typing pauses.
Other text with a colon, such as `10:30`, is an ordinary query.

Text that starts as a path (`/`, `~`, `~/`, `./`, `../`, or just `..`) moves the
search: everything through its last `/` names the folder to search below, and
the rest is the query, so `/etc/ss` searches below `/etc` for `ss` and
`~/dev/ str` searches `~/dev`. Extra slashes after `~/` collapse, so `~//x`
searches below home rather than `/`. `.` and `..` resolve as text. With
nothing after the last `/`, as in `/etc/`, the list starts with that folder
itself (unless a move or copy would refuse it), then the listed folders below
it, the most visited first and then the shallowest. Without an open local folder, such
as in Trash, only absolute paths and `~` / `~/` paths work. Other text,
including `./` and `../`, shows `Type a full path here`. Another user's home (`~name`)
shows `Only ~ and ~/ are supported`, and **M**, **C**, and **; E** show
`Only local folders can be chosen` for a URI.

The first folder is chosen. **Up** / **Down** choose another (wrapping) and the
footer shows the position (`2 of 5`); results that arrive later keep that
choice while it is still listed. **Tab** writes the chosen folder into the
prompt as `./…/` below the open folder, `~/…/` below home, or an absolute path,
always ending in `/`. That lists the folder first and searches inside it as you
type more; **Tab** never acts on it. **Enter** or a click acts on the chosen
folder. When the typed path names an existing item, **Enter** acts on it at once
unless another folder was chosen with **Up** / **Down**. Otherwise **Enter**
before the search finishes waits for it, so a better match found late still
wins. While nothing is found yet the footer shows `Searching…`,
and a finished search with no folder shows `No matching folders`. Editing the
text, **Escape**, focus loss, a replacing prompt, leaving the mode, and closing the
window cancel a search, and a late result never changes the list.

## Search results

<!-- node: integration/10xer-mode/search, Search results -->

While **s** results are showing:

| Key | Action |
| --- | --- |
| **j** / **k** | List and Columns: move the result list. Icons: move to the next result icon in that direction. |
| **l** / **Right** | List and Columns: open a directory hit, or enter a file hit's preview when possible. Icons: move to the next result icon. |
| **Enter** | With focus already on the results, activate the focused hit once through ordinary open. **Enter** in the **f** or **s** prompt only applies that prompt. |
| **i** | Directory hit: open an unfocused Miller column, or toggle folder peek. File hit: toggle the preview. Neither takes preview ownership. |
| **h** | List and Columns: leave preview keyboard ownership, or dismiss search (restoring an earlier **f** filter if present). Icons: move to the next result icon. |
| **g f** | Follow search result: open the folder holding the focused hit and select it there. Ends the search without restoring an **f** filter, so the item is visible; **H** returns. |

**Space** does not preview search rows. Use **g g** / **G** to reach the first /
last result; **Home** / **End** and paging keys are swallowed on result lists
rather than moving the hidden directory cursor. **Ctrl+R** inverts **f** matches,
but is inactive for recursive **s** hits. Once the preview owns keys, its scrolling
map takes precedence.

When a dialog or overlay opened from the **f** or **s** results closes,
or you **Tab** back into the pane, focus returns to the hit under the cursor in
Columns, Icons, and List, and the fill is unchanged. With hits filled by
**Space** or **v** / **V**, that is the cursor's hit even when it is not filled.
A hit being renamed keeps focus in its rename field.

## Sidebar and surrounding controls

<!-- node: integration/10xer-mode, Sidebar and header -->
<!-- node: integration/10xer-mode, Keymap ownership -->
<!-- node: browser/context-menu, Opening -->
<!-- node: browser/context-menu, Placement -->

Arrows and **h** / **j** / **k** / **l** stay in the Columns, List, and Icons
panes. **Tab** moves from the file list to the window header. **Shift+Tab**
stays with the files. From the footer or other chrome outside the header and
sidebar, the next **Tab** or arrow key returns to the file list.

**Ctrl+N** steps the sidebar from full rows to its icon rail, then to hidden,
then back to full, like the header toggle, and passes through while the preview
owns the keys. Each step is saved and followed by every window. **Ctrl+B**
pages up instead of stepping the sidebar. **Ctrl+Shift+B** focuses the sidebar
when it is visible; a hidden sidebar stays hidden. Pressing **Ctrl+Shift+B**
again returns to the files. The sidebar toggle's tooltip names the next step
and its key, such as **Compact sidebar (Ctrl+N)**, **Hide sidebar (Ctrl+N)**, or
**Show sidebar (Ctrl+N)** while the mode is on, and the same with **Ctrl+B**
while it is off, in windows and in the file chooser. Its accessible name stays
**Toggle sidebar (Ctrl+N)** or **Toggle sidebar (Ctrl+B)**.

In the sidebar, **j** / **k** and **Up** / **Down** move between places and
device controls. **l**, **Enter**, and **Space** activate the focused place or
device control. **h**, **Left**, and **Backspace** return to the files. Returning
without activating keeps the file selection. After a place opens another folder,
focus is on that listing. **Menu** or **Shift+F10** on a focused sidebar place,
Trash, or drive row opens that row's context menu. In a window, a place's menu
starts with **Open in New Tab**, which opens it in a new tab and leaves the
current tab where it was; a middle-click on the row does the same. Context
menus, including ones opened with **Menu** or **Shift+F10**, stay at least
8 px inside each window edge — opening below or above, or sliding up to show
whole — and scroll only when taller than the window less 8 px at the top and
bottom.

On a header control, **Enter** and **Space** activate it. **h** and **j** return
to the files and do not change directory or run a file operation.

After you return from another window, **g**, **f**, and **s** act on the
listing without first clicking a row.

**Ctrl+L** still edits the location bar. Menus, dialogs, text fields, and the
shortcut reference keep their own keys. The file chooser uses these same
round trips.

## File chooser

<!-- node: integration/10xer-mode/file-chooser, Following the mode -->
<!-- node: integration/10xer-mode/file-chooser, Choosing -->
<!-- node: integration/10xer-mode/file-chooser, Save requests -->
<!-- node: integration/10xer-mode/file-chooser, Refused commands -->

The portal file chooser follows the saved preference, and live changes to it,
without opening Settings. While the mode is on, a footer under the files carries
the same prompts, chords, and feedback, and the pane chrome hides as in a window.
Accept, Cancel, the header close control, and List headings stay.
**Ctrl+Shift+M** works in the chooser, even from the name or location field.
**Ctrl+N** steps the chooser's sidebar through full, rail, and hidden as in a
window, but for that dialog only.
Turning the mode off there keeps the request open, hides the footer, and
restores the chooser's own keys. Lowercase **q** neither ends the request nor
leaves the mode.

The chooser uses this map within the request's limits. A key the request does not
allow is refused when it is pressed, not only hidden:

| Key | In the chooser |
| --- | --- |
| **Enter** / **o** on a file | Choose the file instead of opening it. In a multiple-file request with a fill, choose the fill. |
| **Enter** / **o** on a folder | Open it. **Ctrl+Enter** or **Accept** chooses a folder in a folder request. |
| **Enter** in a Save request | Save in the current folder, whatever the cursor is on. In Recent, save in the folder of the filled or cursor file. An existing file asks first. |
| **o** on a file in a single-file Save request | Save over that file. It asks first. |
| **r** / **F2** in a single-file Save request | Edit the name, with the part before the extension selected. **Enter** saves; **Escape** returns to the files and keeps the edit. |
| **Escape** | Take one dismissal step from [Escape precedence](#escape-precedence), then cancel the request. The automatic first-row selection is not a step. |
| **Space**, **v** / **V**, **Ctrl+A**, **Ctrl+R** | Only in requests that let you choose several files or folders. Otherwise, Save requests included, `Only one item can be chosen`. |
| **a**, **r** / **F2**, **d** / **D** / **Delete**, **,** sorts, **.**, **c c** / **c n**, Icons **+** / **−** and **Ctrl+Alt++** / **Ctrl+Alt+−** / **Ctrl+Alt+0** | As in a window, except **r** / **F2** in a single-file Save request. |
| **g** places, **g Space**, **z** / **Z** | Local folders and Recent only. Trash, Network, and remote pins flash `Only local folders can be opened here`; a typed remote location shows the unsupported-location error. |
| **y**, **x**, **p** / **P**, **Y** / **X**, **M** / **C**, **R**, **g +** / **g −**, **m**, **'**, **Ctrl+C** / **Ctrl+X** / **Ctrl+V**, **O**, **;**, **i**, **Q** | `Not available in the file chooser`. The chooser does not copy, move, or restore files, change pins, save or open letter bookmarks, open files with an application, run custom actions, peek folders, or open an extra Miller column, and **Q** does not close the chooser: cancel with **Escape**, Cancel, or the close control. |
| **Ctrl+K** | Open the global search palette over the chooser (even from the **Name** or location field, unless a popover is open; follows a rebound 10xer search key). **Enter** opens a folder result or reveals a file in its folder without launching it or submitting the request (even with **Open search results directly** on); **Alt+Enter** or **Open containing folder** reveals a file or folder in its parent; in a Save request, entering a folder keeps the typed **Name**. **Escape** or **Ctrl+K** closes only the palette. Unavailable in device-confined destination choosers. |
| **Ctrl+Shift+K**, **Ctrl+,**, **Ctrl+Z** | Unbound. |

The request takes the fill, or the cursor item when nothing is filled; the
automatic first-row selection never counts. A Save request saves in the current
folder; in Recent, which has no folder of its own, it saves in the folder of the
filled or cursor file. Outside Recent, moving the cursor changes neither the
name nor the destination. While the name or location field has focus, every key
but **F1**, **Ctrl+K**, **Ctrl+Shift+M**, and **Escape** is left to the field,
except that **Tab** and **Shift+Tab** leave the **Name** field; **Ctrl+A**
selects the text. Every request starts with focus in the files. **Tab** goes
from the files to the header, from the header to the **Name** field when the
request has one (a single-file Save request or a file Open request), then
through the request's options (file type, choices the application offers, and
**Open files read-only**) and back to the files (or straight back to the files
when there are no options). A request without a **Name** field goes from the
header to its options, then back to the files. **Shift+Tab** steps back through
the options to the **Name** field, and from the **Name** field returns to the
files; **Escape** from the **Name** field also returns to the files with the
edit kept.
Saving over an existing file asks first with Cancel focused. Beside Cancel and
Save, a Save request shows hints for **Enter**, plus **r** and **o** when it
saves one named file.

**f** and **s** hits follow the request's folder-only and file-type limits.
As in a window, **Enter** in the **f** or **s** prompt only applies it, and no
top result is outlined; the next **Enter** acts on the focused hit as the table
above describes.
**F1** shows a reference listing only the keys the request allows (including
**Open global search** and **Open containing folder (global search)** outside
device-confined choosers, and **Tab / Shift+Tab in an inline rename**, while
leaving out letter-bookmark rows); **Escape** closes it without canceling the
request. The **g** panel leaves out **g t**, **g n**, **g +**, and **g −**.

## Still bound

<!-- node: integration/10xer-mode, Keymap ownership -->
<!-- node: browser/context-menu, Contents and grouping -->
<!-- node: app/shortcut-reference, Menu hints -->

These GUI conventions stay available alongside the Yazi verbs:

| Key | Action |
| --- | --- |
| **Ctrl+C** / **Ctrl+X** / **Ctrl+V** | Copy / cut / paste the selection as in the default map. **Ctrl+V** focuses Replace on conflicts, like **P**. |
| **Delete** / **Shift+Delete** | Trash / permanent delete (same as **d** / **D**, with confirmation) |
| **F2** | Footer rename (same as **r**) |
| **F5** | Refresh |
| **Ctrl+L** | Edit the location bar |
| **Ctrl+K** | Global search |
| **Ctrl+1** / **Ctrl+2** / **Ctrl+3** | Columns / Icons / List |
| **Ctrl+Shift+N** | New folder |
| **Ctrl+Alt+N** | New folder containing the fill. With nothing filled it creates an empty new folder; the cursor item never moves. |
| **Alt+Enter** | Properties |
| **Menu** / **Shift+F10** | Context menu |
| **Ctrl++** / **Ctrl+−** / **Ctrl+0** | Text size |
| **Ctrl+Alt++** / **Ctrl+Alt+−** / **Ctrl+Alt+0** | Icons thumbnail size: larger / smaller / reset |
| **Ctrl+Shift+T** | Reopen the last closed tab |

Context-menu shortcut hints follow this map (**x** cut, **y** yank, **p** paste,
**d** / **D** trash / delete, with **D** also beside **Delete without Trash**, **r** rename, **M** / **C** move / copy to, **R**
restore, **i** quick preview, next column, or folder peek, and **Ctrl+Shift+N**
beside **New Folder**). The file chooser has no **i** preview, so its Quick preview item
shows no hint. **Duplicate**, **Copy path**, **Pin to sidebar**, and **Open in
Terminal** show no hint, because their default keys (**Ctrl+D**, **y**, **p**,
**Ctrl+Alt+T**) are remapped or not part of this map; **Space** for preview and **Ctrl+R**
for rename are hidden too. Use **c c** to copy a path and **g +** to pin.
Properties keeps **Alt+Enter**. Rebinding or unbinding a hinted command in
**Settings → Keyboard** updates its context-menu hint and accelerator live
(**Duplicate**, **Copy path**, **Pin to sidebar**, and **Open in Terminal**
continue to show no hint in 10xer mode even when bound).

## Not bound

<!-- node: integration/10xer-mode, Keymap ownership -->

These default-map shortcuts are unbound or remapped while the mode is on:

| Default-map key | In 10xer mode |
| --- | --- |
| **Ctrl+Shift+K** | Unbound. Use **z** / **Z**. |
| **Ctrl+Alt+T** | Does nothing while a text field such as the location bar has focus, or while search results are listed. From the file list or the sidebar it still opens a terminal, as in regular mode. Use **; t** or the context menu. |
| **Ctrl+\\** | Unbound. Arrows never leave the file list. |
| **Ctrl+D** | Half page down. Duplicate has no key; use **Duplicate** in the context menu. |
| **Ctrl+F** | Full page down. Filter is **f**. |
| **Ctrl+B** | Full page up. Sidebar toggle is **Ctrl+N**. |
| **Ctrl+R** | Invert selection. Rename is **r** / **F2**. |
| **y** / **p** (default map) | Yank / paste. Path copy is **c c**; pin with **g +** and jump to a pin with **g** then a digit. |
| **Space** | Toggle selection. Preview is **i** on a file; in List and Columns, **l** / **Right** also open it and move the keys into it. |

Both maps can be customized separately in **Settings → Keyboard** (or under
`[keymap.default]` and `[keymap.tenxer]` in `settings.toml`). In the **10xer
mode** table, commands with no shipped key show **Not bound**; binding a key
there to duplicate, pin, jump to folder, arrow scope, or copy path (on a key
that types nothing, such as one with Ctrl or an F key) runs it in 10xer mode.
In the **Default** table, direct file verbs bound there — such as Open With,
Move to, Copy to, Copy as name, Compress, and Extract to — act only on the
selection, never on an unselected cursor item (in Columns, with nothing selected
in the deepest non-root column, they target the folder that column descends from, as Copy
does). In List view with the focused row unselected, they open no prompt or
dialog and leave the clipboard unchanged, flashing `Nothing to open` for Open
With, `Nothing to move` for Move to, `Nothing to copy` for Copy to and Copy as
name, `Nothing to compress` for Compress, and `Nothing to extract` for Extract
to.

---
nodes: [browser/view-modes, browser/view-modes/columns, browser/view-modes/icons, browser/view-modes/list, browser/view-modes/sorting, browser/view-modes/folder-views, browser/view-modes/text-size, browser/view-modes/position-restore]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Views

Show any folder as Columns, Icons, or List, and switch with one key. Sort each
folder its own way, and set the text size for the whole app.

## Switch between Columns, Icons, and List

<!-- node: browser/view-modes, Switching -->
<!-- node: browser/view-modes/columns -->
<!-- node: browser/view-modes/icons -->
<!-- node: browser/view-modes/list -->
<!-- node: browser/view-modes/list, Table -->

| Press | View | What you get |
| --- | --- | --- |
| Ctrl+1 | Columns | One column per open folder, so the whole path stays visible. The default. |
| Ctrl+2 | Icons | A grid of thumbnails, with size, dimensions, duration, or item count under each name. |
| Ctrl+3 | List | A table with Name, Mode, Size, Type, and Modified by default, plus optional Duration, Dimensions, and Created columns. Reorder any column and hide any except Name. |

Or click **Appearance** in the window header and pick a view under **VIEW**.
Switching keeps your folder, selection, and filter.

In Columns, click a folder to open it as the next column. Drag a column's right
edge to resize all open and future columns; double-click the edge to fit one
column to its contents.

In Icons, click **Thumbnail size** in the pane header and drag between 32 and
256 px, or press Ctrl+Alt++ / Ctrl+Alt+−, or Ctrl+Shift+wheel. Ctrl+Alt+0
resets it.

In List, click **Columns** in the pane header, or **Appearance → Customize
columns…**, to show or hide any column except Name, or **Reset to default
columns**. Drag a heading to reorder it; every window shares the layout.

## Sort a folder

<!-- node: browser/view-modes/sorting, Controls -->
<!-- node: browser/view-modes/sorting, List label -->
<!-- node: browser/view-modes/sorting, Order -->
<!-- node: browser/view-modes/list, Headings -->

Click **Choose sort field** in any pane header to pick **Name**, **Size**,
**Modified**, **Type**, **Extension**, **Created**, **Duration**, or
**Dimensions**; pick the checked field again for **Unsorted**. The menu stays
open as you adjust options:

- **Direction:** use the arrow button beside the menu in Columns and Icons, or
  **Ascending** / **Descending** in List's menu. In List, click any sortable
  heading (**Name**, **Size**, **Type**, **Modified**, **Duration**,
  **Dimensions**, or **Created**) and click again to reverse.
- **NAME ORDER:** pick **Natural** (default, so `File 2` precedes `File 10`) or
  **Alphabetical**, and toggle **Case-sensitive names**.
- **Folders first:** on by default; keeps folders ahead of files in both
  directions, in every view.

## Keep settings per folder

<!-- node: browser/view-modes/folder-views, Remembering values -->
<!-- node: browser/view-modes/folder-views, Settings -->
<!-- node: browser/view-modes/folder-views, Pane menus -->

Each local folder remembers its sort (including name order) and Icons thumbnail
size; remote shares, Trash, and Recent do not. Sort `~/Downloads` by
**Modified**, descending, and only `~/Downloads` changes, even after a restart.

Once a folder's sort differs from the default, its sort menu offers **Make
default** and **Reset to default sort**. Once its thumbnail slider moves off the
default, the popover offers **Make this the default size** and **Reset to
default size**. Subfolders do not inherit a parent's sort or size.

Press Ctrl+, and open **General**. Under **BROWSING** you find:

- **Remember sort and icon size per folder**, on by default. Turn it off and the
  last sort you choose becomes the default for later folders.
- **Default sort**, a field and direction (Name ascending at first).
- **Forget all folder settings**, whose **Clear** button resets every folder.

## Change the text size

<!-- node: browser/view-modes/text-size, Changing the size -->
<!-- node: browser/view-modes/text-size, Applying the size -->

| Press | Effect |
| --- | --- |
| Ctrl++ or Ctrl+= | 1 px larger |
| Ctrl+− | 1 px smaller |
| Ctrl+0 | Back to 13 px |
| Ctrl+wheel | 1 px per notch |

The **Appearance** menu has the same buttons under **TEXT SIZE**; the middle
one shows the current size and resets it. To type a size from 8 to 48, use
**Text size** in **Settings → Appearance**. Every window follows at once.

## Good to know

<!-- node: browser/view-modes/position-restore, Returning to a folder -->
<!-- node: browser/view-modes/columns, Returning to an ancestor -->
<!-- node: browser/view-modes/list, Grouping -->
<!-- node: browser/view-modes/folder-views, Storage file -->
<!-- node: browser/view-modes/text-size, Applying the size -->
<!-- node: browser/view-modes, Content density -->

- In Icons and List, going back to a folder restores its selection and scroll
  position. In Columns, going back up selects the folder you came from.
- **Group by file type** in the **Appearance** menu groups List rows under
  headings such as Folder and JSON document. It works only in List.
- Per-folder values live in `~/.local/state/strata/folder-views.toml`, not in
  `settings.toml` or in the folders themselves.
- The **Appearance** menu's **DENSITY** sliders set spacing: **Frame** for the
  header and bars, **Content** for file rows and icons.
- Ctrl+wheel over a PDF preview zooms the PDF instead of the text. Text size
  never changes thumbnail size or preview zoom.

**Full detail:** [Returning to a visited directory](../reference/keyboard-navigation.md#returning-to-a-visited-directory)
in the Keyboard navigation reference.

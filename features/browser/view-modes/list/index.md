---
title: List view
status: shipped
origin: {issue: lgse/strata#188, pr: lgse/strata#191}
branch: null
reviewed_at: 53fbf4034631a59da34fa904a63e5d319ac5734d
review: draft
code: [src/ui/browser_modes/list_factory.rs, src/ui/browser_modes/grouped_model.rs, src/ui/browser_modes/list_headings.rs, src/ui/browser_modes/list_pane.rs, crates/strata-fs/src/app/navigation/type_groups.rs, src/ui/browser_modes/type_groups.rs]
tests: [tests/qa/scenarios/view_switching/list-column-resize-tracks-pointer.jsonl, src/ui/browser_modes/grouped_model/tests.rs, tests/qa/scenarios/search_filter_sort/grouped-list-keeps-file-targets.jsonl, tests/qa/scenarios/search_filter_sort/grouped-list-first-visit-starts-at-first-row.jsonl]
related: [browser/navigation, browser/view-modes/entry-tooltips, browser/search/filter, app/accessibility]
---

## Summary

A single-pane table of the current folder with sortable headings and optional file-type groups. Its columns are Name, Mode, Size, Type, and Modified, plus optional Duration, Dimensions, and Created. Formerly called Explorer. Child: `browser/view-modes/list/column-layout` (column order and visibility). Restoring a folder's position on return or refresh is shared with Icons and belongs to `browser/view-modes/position-restore`.

## Behavior

### Table

- By default List shows Name, Mode, Size, Type, and Modified columns, in that order. lgse/strata#308, lgse/strata#1651
- Name takes the width left after the metadata columns until it is resized by hand; below the minimum widths the table scrolls horizontally. lgse/strata#191
- Mode shows a type character, symbolic permissions, and the octal value, such as `drwxrwxrwx  777`, in full at its default 160 px width. lgse/strata#308, lgse/strata#492
- A folder's Size cell shows "No items" or its item count, such as "4 items"; files show their size. lgse/strata#1564
- The count covers the folder's immediate entries, hidden ones included, and not deeper contents. lgse/strata#1564
- A folder that cannot be read, or one without a local path, leaves its Size cell blank. lgse/strata#1564 (unverified)
- Type shows the description of the MIME type guessed from the filename, such as "JSON document"; folders show "Folder" and unrecognized files "Other". lgse/strata#946

### Optional columns

- Cells of Duration, Dimensions, and Created show a value only where it applies and is known; the others stay blank. lgse/strata#2603
- Duration shows an audio or video file's length as `m:ss` under an hour and `h:mm:ss` from an hour, such as `3:07` or `1:02:03`. Folders show nothing. lgse/strata#2603 (unverified)
- Dimensions shows an image's or video's size as width×height, such as `1920×1080`. Folders and other files show nothing. lgse/strata#2603 (unverified)
- Created shows a file's or folder's birth time. lgse/strata#2603
- An entry without a known birth time leaves Created blank, where Modified shows `—`. lgse/strata#2603 (unverified)
- Showing Duration or Dimensions fills the rows already in view without scrolling. lgse/strata#2603 (unverified)
- Media details load only for supported local files. lgse/strata#2603
- In an `sftp://` folder, Duration and Dimensions stay blank. lgse/strata#2603 (unverified)

### Headings

- Clicking the Name, Size, Type, or Modified heading sorts by that field ascending; clicking the current sort heading reverses it, and an arrow marks it. lgse/strata#877
- A shown Duration, Dimensions, or Created heading sorts and shows the arrow the same way. lgse/strata#2603 (unverified)
- Clicking the Mode heading does not sort. lgse/strata#308
- Sorted by Extension or Unsorted, no heading shows an arrow, since no column matches. lgse/strata#2029
- Outside 10xer mode, the List header always has the sort menu button, first among its actions and before Refresh, with a 12 px gap after it. lgse/strata#2029
- In Recent, the List header adds the direction button after Refresh, before the Columns menu. lgse/strata#1083, lgse/strata#2029 (unverified)
- The List header's Columns menu button is named "Columns". lgse/strata#1895
- The List Ctrl+F filter field is named "Filter list (Ctrl+F)". lgse/strata#1896 (unverified)
- Dragging a heading's right edge resizes that column and follows the pointer without an initial jump. lgse/strata#931
- Double-clicking a heading's right edge fits the column to its widest content. lgse/strata#1116
- Resized widths are saved as `[browser_list_columns]`, or `[chooser_list_columns]` in the file chooser, and new List panes open with them; Name is saved only after it is resized itself. lgse/strata#1339

### Grouping

- Appearance → Group by file type is sensitive only in List. lgse/strata#510
- With grouping on, folders form a Folder group first, then files group under their MIME descriptions A–Z with Other last, keeping the pane's sort inside each group. lgse/strata#235, lgse/strata#946
- While sorted by Type, groups follow the sort: Descending reverses them with Other first, and Folder leads only when Folders first is on. lgse/strata#946 (unverified)
- The setting is saved across restarts. lgse/strata#235
- Grouping is not applied in Recent or in a Camera Photos library while it loads or uses Device order. lgse/strata#1029 (unverified)
- With grouping on, a 100,000-entry folder of mixed file types finishes loading with its files and previews, without repeated whole-list stalls. lgse/strata#1913, lgse/strata#1928

### First row on a first visit

- In grouped List, type a folder holding `alpha.txt`, `beta.csv`, and `gamma.md` after Ctrl+L. Rows show `beta.csv`, `gamma.md`, `alpha.txt`, and `beta.csv` is selected and focused. lgse/strata#2070
- Any route that asks for an automatic cursor starts a grouped List on the first row shown, not the first name. Typed paths and Enter on a sidebar place do. lgse/strata#2070
- Under any sort but Type, the first row shown is the first visible folder when one is listed. Otherwise it is the earliest-listed file of the first group. lgse/strata#2070
- Sorted by Type, and in Recent, the first row shown is the first visible entry in listing order. lgse/strata#2070
- A typed first visit to a grouped folder of 300 `a*.txt` and 300 `b*.csv` files selects and focuses `b000.csv`, and the list stays at its top. lgse/strata#2070

### Rows

- A click selects the row whose hover highlight is shown; no strip between rows highlights one row but selects another. lgse/strata#327
- Hovered and selected rows use the same rounded highlight as Columns, dimmed when the list loses focus. lgse/strata#554
- The Name cell's entry tooltip never carries a date, even with the Modified column hidden. `browser/view-modes/entry-tooltips` sets the text and the rest delay. lgse/strata#2533 (unverified)
- The Mode, Size, Type, Modified, Duration, Dimensions, and Created cells show no name tooltip. lgse/strata#2533, lgse/strata#2603 (unverified)
- While a row is being renamed, its Name cell shows no tooltip. lgse/strata#2533
- Rows bound while scrolling show their text, icon, and static Modified and Created dates at once. Cut styling and live-updating dates apply once scrolling settles. lgse/strata#371, lgse/strata#1081, lgse/strata#1673, lgse/strata#2603 (unverified)

## Design

Explorer's Name column started at a fixed 600 px and pushed metadata out of narrow windows. Name now absorbs the leftover space; a smaller fixed width and relying on horizontal scrolling were rejected (lgse/strata#188).

- Grouping uses list-view sections, so one selection, keyboard navigation, and marquee span every group (lgse/strata#235). Icons lost grouping because grouped grids inflated cards and could abort GTK (lgse/strata#372, lgse/strata#509).
- The group order and the rules for which listings group now live in the app. Recent never groups, and a camera folder groups only once complete and not in Device order. The view's sorter and the automatic cursor share these rules. The view reports grouping as on only in a mode that supports it (lgse/strata#2070, commit ecf271ac).
- The first-row pick avoids type lookups where it can. A Type sort already lists entries in group order, and under any other sort the Folder group leads. Only a folder-free listing not sorted by Type reads MIME types (lgse/strata#2070, commit 06fccd38).
- Grouping projects the pane's sorted rows into type buckets with the existing type comparator, replacing GTK's sort model and section sorter. Arrivals are binary-searched into their group, so mixed-type batches emit narrow changes instead of regrouping the whole list (lgse/strata#1913, lgse/strata#1928).
- A background MIME-preparation and notification-batching experiment reached sub-second loads but was left out of lgse/strata#1928 ([comment](https://github.com/lgse/strata/pull/1928#issuecomment-6478299896)).
- Autofit measures each cell with its fixed width and one-character label cap lifted; with them in place the measurement returned the current width (lgse/strata#1115).
- Scroll deferral began as the Icons 80 ms settle (lgse/strata#368, lgse/strata#371). lgse/strata#1081 replaced the fixed wait with the next GTK frame, so continuous scrolling does not postpone updates. lgse/strata#1673 returned to a quiet period, recorded on `browser/view-modes`.
- List, Icons, and Columns format folder counts with one shared function, so the three views match (lgse/strata#1564).
- Mode's default width is 160 px so the octal value fits at every text size (lgse/strata#435).
- Saved widths are unscaled by text size, and browser and chooser widths are independent (lgse/strata#1338).
- Hidden Duration, Dimensions, and Created labels stay bound and updated on every bind, to keep toggling instant ([review](https://github.com/lgse/strata/pull/2603#issuecomment-7000394397)).

## History

| Date | PR | Type | Change |
| --- | --- | --- | --- |
| 2026-11-06 | lgse/strata#2070 | fix | Started grouped List first visits on the first row shown, by any route, so the cursor no longer lands mid-list by name order. |
| 2026-11-01 | lgse/strata#1928 | perf | Grouped List by type buckets and a lazy index, so mixed-type arrivals no longer regroup the whole list. |
| 2026-10-11 | lgse/strata#1564 | feat | Showed folder item counts in the Size column, matching Icons. |
| 2026-09-19 | lgse/strata#1116 | fix | Made double-click autofit work on List heading resize edges. |
| 2026-09-12 | lgse/strata#893 | feat | Restored selection, cursor, and scroll position when returning to a List folder. |
| 2026-09-08 | lgse/strata#608 | refactor | Moved List item setup, binding, and thumbnail cancellation into a factory module. |
| 2026-09-07 | lgse/strata#554 | fix | Matched List row hover and selection styling to Columns. |
| 2026-09-07 | lgse/strata#492 | fix | Widened the default Mode column to 160 px so octal permissions show. |
| 2026-09-05 | lgse/strata#371 | perf | Deferred List icon, metadata, and date work until scrolling settles. |
| 2026-09-05 | lgse/strata#327 | fix | Removed row padding so hover and click share the same bounds. |
| 2026-09-04 | lgse/strata#308 | feat | Added a non-sortable Mode column with file permissions. |
| 2026-09-04 | lgse/strata#235 | feat | Added Group by file type for Explorer and Grid. |
| 2026-09-03 | lgse/strata#191 | feat | Let the Name column absorb the space left after the metadata columns. |

## Known gaps

- List cannot expand folders in place as a tree; a PR is open. lgse/strata#1495, lgse/strata#1496
- Grouped loads of very large folders are not sub-second: a 100,000-entry mixed-type folder takes about 2 s to publish. lgse/strata#1928
- On a remote grouped first visit opened by keyboard, the first-row pick lands when the load finishes. It can scroll a user who scrolled during the load back to the top. From code reading, not reproduced. lgse/strata#2070
- A camera folder picks its cursor while still ungrouped, so once grouping applies the cursor may not be on the first row shown. From code reading, not reproduced. lgse/strata#2070
- In a folder-free listing not sorted by Type, the first-row pick reads every file's type on the main thread: about 140 ms per 100,000 names in a debug build. lgse/strata#2070
- A hidden Created column still registers a live date binding per row, doubling per-row date work. lgse/strata#2603

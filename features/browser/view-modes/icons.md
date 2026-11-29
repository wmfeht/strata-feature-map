---
title: Icons view
status: shipped
origin: {issue: lgse/strata#322, pr: lgse/strata#328}
branch: null
reviewed_at: 53fbf4034631a59da34fa904a63e5d319ac5734d
review: draft
code: [src/ui/icons_cell.rs, src/ui/icons_cell/**, crates/strata-fs/src/adapters/local_files/icon_cache.rs, src/ui/browser_modes/icons_card.rs, src/ui/browser_modes/icons_controls.rs, src/ui/browser_modes/icons_pane.rs, src/ui/browser_modes/icons_view.rs]
tests: [src/ui/icons_cell/tests.rs, crates/strata-fs/src/adapters/local_files/tests/icon_details.rs]
related: [browser/thumbnails, operations/rename, browser/view-modes/folder-views, browser/view-modes/density, browser/view-modes/entry-tooltips, browser/search/filter, app/accessibility, settings/preferences/date-format]
---

## Summary

A single-pane grid of thumbnail tiles for the current folder, with a per-tile details line and an adjustable thumbnail size. Per-folder sizes belong to `browser/view-modes/folder-views`. Formerly called Grid.

## Behavior

### Grid

- Icons shows one grid with no file-type groups. lgse/strata#510
- The number of tile columns follows the viewport width and reflows when the window, sidebar, or preview panel changes width. lgse/strata#510
- Icons shows at most 20 columns at Content Compact and at most 16 at Airy. lgse/strata#1776
- A Custom Content value below 8 px caps Icons at 20 columns; 8 px or more caps it at 16. lgse/strata#1776 (unverified)
- Each tile has a fixed-size thumbnail slot, a two-line filename, and one details line. lgse/strata#328, lgse/strata#1148
- Filenames start directly below the thumbnail, top-aligned in their two-line area. lgse/strata#747
- Hover feedback appears only over a tile's thumbnail and caption, not the gutters between tiles. lgse/strata#998

### Details line

- Folders show "No items" or their item count, audio and video show their duration, images show width×height, and other files show their size. lgse/strata#998
- Details stream into visible tiles after the folder renders, and revisiting an unchanged folder shows them from cache. lgse/strata#998
- Details arriving do not change tile size or move the grid. lgse/strata#1148
- After a fast scroll stops, visible tiles fill their thumbnails and details without further input. lgse/strata#1148

### Thumbnail size

- The pane header's Thumbnail size popover holds a slider from 32 to 256 px, default 64, labelled with the current value, such as "64 px". lgse/strata#328, lgse/strata#805, lgse/strata#1133
- The Thumbnail size slider is named "Thumbnail size", and the Icons Ctrl+F filter field is named "Filter icons (Ctrl+F)". lgse/strata#1896
- A wheel notch over the slider moves it 1 px; a wheel tick over the listing closes the popover and scrolls the grid, and over the sidebar or other chrome it only closes. lgse/strata#328
- Moving the slider scales existing thumbnails in place without flashing generic icons. lgse/strata#328
- The default size is saved as `icons_thumbnail_size` and used from the first frame after restart. lgse/strata#1133, lgse/strata#1565
- With Remember sort and icon size per folder off, the slider sets the default size, and other windows' Icons panes follow it. lgse/strata#1133, lgse/strata#1565
- In a remembered folder whose slider differs from the default size, the popover shows "Make this the default size" and "Reset to default size". lgse/strata#1563, lgse/strata#1565
- Both are hidden otherwise, including while Remember sort and icon size per folder is off. lgse/strata#1563, lgse/strata#1565
- Either size action closes the popover. lgse/strata#1565

### Name tooltip

- A card's entry tooltip carries its name and, once known, its modified date. `browser/view-modes/entry-tooltips` sets the text and the rest delay. lgse/strata#1553, lgse/strata#2533
- A name counts as truncated when it is middle-ellipsized in its two caption lines. lgse/strata#1553
- The tooltip appears only over the card's thumbnail or caption, not its padding. lgse/strata#1553
- Over the caption, only the name's text box and the details text count, not blank space beside a short centered name. lgse/strata#1553 (unverified)
- After a rename commits, the tooltip shows the new name; while the rename field is open, none appears. lgse/strata#1553
- Ctrl+F results shown in Icons use the same cards and show the same tooltip. lgse/strata#1553

### Scrolling

- Tiles bound mid-scroll set their name and request thumbnail and details at once; cut styling and accessible descriptions refresh once scrolling settles. lgse/strata#328, lgse/strata#1081, lgse/strata#1673 (unverified)

## Design

GTK's GridView estimates layout from cell sizes, so flexible image and label cards made large folders hitch. Tiles therefore use a fixed `ThumbnailSlot` and a `GtkInscription` caption (lgse/strata#322, lgse/strata#509). Cards are built without a rename field, but the grid factory adds a hidden one at setup (lgse/strata#1174).

- The column cap is pinned on the next idle, because GridView ignores a resize queued during its own allocation, so a grow would keep the old cap (lgse/strata#510).
- Grouping per file type first stacked one GridView per type, which made rows viewport-tall and could abort GTK (lgse/strata#372). One GridView with a sticky heading followed (lgse/strata#373), then grouping became List-only (lgse/strata#509).
- Details come from bounded workers and an in-memory LRU validated by mtime and ctime. A persistent disk cache was rejected as unnecessary for small values (lgse/strata#996).
- Visible requests displace queued offscreen work in the 1,024-entry metadata backlog instead of raising the limit (lgse/strata#1146).
- The slider's long-press fine-tune is removed because it snapped the thumb to 64 and 256 (lgse/strata#328).
- Tile proportions follow Finder and Windows Explorer: compact by default, Airy modestly roomier (lgse/strata#737).
- Middle ellipsis hides the part of names like `2026-10-07-release-candidate-build-final-v3.tar.gz` that tells them apart. Wider cards, a smaller font, end ellipsis, and a status-bar name were rejected (lgse/strata#1522). lgse/strata#2533 later put the selected name in the footer, for every view (lgse/strata#2462).
- Cards first ran their own rest timer, because GTK4's hover delay drops to 60 ms once any tooltip shows (lgse/strata#1553). lgse/strata#2533 moved it to `browser/view-modes/entry-tooltips`, shared with Columns and List.
- Upstream AGENTS.md allows tooltips only on icon-only buttons. The owner approved this exception for Icons names on condition of a longer delay than GTK's default (lgse/strata#1553). It later covered List and Columns rows too ([comment](https://github.com/lgse/strata/issues/2462#issuecomment-6908936616)).
- The tooltip reads the caption when GTK asks for it, so it follows a pending rename (lgse/strata#1553). The date comes from a hidden label on the card, filled with the details (lgse/strata#2533, commit 916e2ab8).
- A caption's measured extent is kept between measure and allocate. It is keyed by Pango context serial, insets, attributes, text, and width, so Text size changes and renames remeasure it. The reserved two-line height is cached the same way (lgse/strata#1675).

## History

| Date | PR | Type | Change |
| --- | --- | --- | --- |
| 2026-10-15 | lgse/strata#1675 | perf | Reused caption measurements between measure and allocate, and cached the reserved two-line height, to cut Icons scrolling cost. |
| 2026-10-10 | lgse/strata#1553 | feat | Showed the full name in a tooltip after the pointer rests on a card whose name is truncated. |
| 2026-09-19 | lgse/strata#1133 | feat | Saved the thumbnail size across restarts and synced it between windows. |
| 2026-09-19 | lgse/strata#1148 | fix | Reserved the details line, resumed fills after fast scrolls, and kept focus on renamed items. |
| 2026-09-15 | lgse/strata#998 | feat | Streamed size, dimensions, duration, and item counts into tiles and limited hover to tile content. |
| 2026-09-10 | lgse/strata#747 | fix | Narrowed tiles and placed filenames directly below thumbnails. |
| 2026-09-08 | lgse/strata#610 | fix | Balanced vertical padding inside hovered tiles. |
| 2026-09-07 | lgse/strata#510 | perf | Gave tiles fixed sizes, pinned the column count, and removed Icons type grouping. |
| 2026-09-06 | lgse/strata#373 | fix | Rendered grouped Grid as one virtualized grid with a sticky heading. |
| 2026-09-06 | lgse/strata#425 | fix | Let arrow keys cross grouped Grid sections that hold only hidden entries. |
| 2026-09-05 | lgse/strata#328 | perf | Deferred tile work during thumb drags and steadied the thumbnail-size slider. |

## Known gaps

None known.

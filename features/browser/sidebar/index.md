---
title: Sidebar
status: shipped
origin: {issue: lgse/strata#104, pr: lgse/strata#106}
branch: null
reviewed_at: 53fbf4034631a59da34fa904a63e5d319ac5734d
review: draft
code: [src/ui/window/sidebar.rs, data/icons/scalable/actions/strata-chevron-down.svg, src/ui/window/sidebar_drop_feedback.rs, src/ui/window/keyboard/sidebar.rs, src/ui/preferences/sidebar_settings.rs, src/ui/window/places.rs, src/ui/window/sidebar_context_menu.rs, src/ui/window/sidebar_file_drop.rs, src/ui/window/sidebar_places.rs, src/ui/window/sidebar_popover.rs, src/ui/window/sidebar_reorder.rs, src/ui/window/sidebar_rows.rs, src/ui/window/sidebar_sections.rs, src/ui/window/sidebar_view.rs]
tests: [src/ui/window/tests/bookmarks.rs, src/ui/window/tests/sidebar.rs, src/ui/window/sidebar_drop_feedback/tests.rs, src/ui/window/tests/keyboard_dispatch/sidebar_sections.rs, tests/qa/scenarios/sidebar_reordering/builtin-places-reorder-survive-restart.jsonl, tests/qa/scenarios/locations/sidebar-place-navigates.jsonl, tests/qa/scenarios/sidebar_pinning/empty-pinned-section-stays-hidden.jsonl, tests/qa/scenarios/sidebar_file_drops]
docs: [docs/preferences.md, site/src/reference/keyboard-navigation.md]
related: [operations/trash, operations/trash/empty, devices/volumes, devices/volumes/drive-order, devices/volumes/drive-dialogs, operations/drag-and-drop, remote/file-providers/network-locations, preview/preview-panel, preview/preview-panel/layout, integration/10xer-mode, integration/portal-file-chooser, settings/preferences, app/updates, app/window, browser/tabs]
---

## Summary

The left panel of every browser window and the file chooser: built-in places, the PINNED section, and the DEVICES section. PINNED and DEVICES collapse from their headings. Users reorder and hide places and open them in new tabs. They reach it from the keyboard. Children: `browser/sidebar/pins` (pinned folders in the GTK bookmarks file, with drag-to-pin as its child) and `browser/sidebar/rail` (full, icon rail, or hidden). A third child, `browser/sidebar/connect-to-server`, is the Network row's Connect to server dialog. Which devices DEVICES lists, and when, belongs to `devices/volumes`; their order and grouping by drive belong to `devices/volumes/drive-order`.

## Behavior

### Places

- By default the sidebar lists Home, Trash, Network, Recent, Desktop, Documents, Downloads, Music, Pictures, and Videos in one block, followed by PINNED and DEVICES. lgse/strata#1161, lgse/strata#1342
- Desktop, Documents, Downloads, Music, Pictures, and Videos open the folders set in `user-dirs.dirs`; Music follows `XDG_MUSIC_DIR`. lgse/strata#1342
- Network opens `network:///`, which lists the hosts and shares GVfs discovers. lgse/strata#31, lgse/strata#62
- The row for the current location shows an 18% accent tint and an accent-coloured icon. lgse/strata#106
- Hovering a place row that is not the current location shows a neutral 6% text-colour fill, not an accent tint. lgse/strata#1909
- After Alt+Up, Back, or location-bar navigation with the pointer left on the old row, only the new current row keeps the accent tint. lgse/strata#1909
- Clicking a place that fails to open, such as Network with `GIO_USE_VFS=local`, and dismissing the error leaves the pane and the highlight on the open place. lgse/strata#1605
- While a place mounts before opening, the highlight stays on the open place; a failed or cancelled mount leaves it there. lgse/strata#1605
- Home, standard folders, and local pins show the folder's saved colour and custom icon, and update in every open window when it changes. lgse/strata#1370
- Right-clicking a local folder row offers Customize…; clearing the customization restores the place's default icon. lgse/strata#1370
- After shrinking the text size from 20 to 10 with Ctrl+-, Home, the standard folders, and pins share Trash's icon and label columns. lgse/strata#2062
- Full-width rows have no fixed minimum height; their height follows the theme-sized icon box. lgse/strata#2062
- In 10xer mode, pressing `g` then Escape changes no row's height or spacing while the place and pin keycaps show and hide, also at larger text sizes. lgse/strata#2089, lgse/strata#2100
- In the file chooser, the sidebar omits Trash and Network. lgse/strata#1025 (unverified)
- In the file chooser, built-in place rows offer the same context menus as in a browser window and can be reordered by drag. lgse/strata#1713
- Unpinning Home or a standard folder in the file chooser hides it in every window, and a reorder there is saved for every window. lgse/strata#1713

### Visibility

- The sidebar shows Recent only when GTK recent files are enabled, GIO supports `recent://`, and "Show Recent in sidebar" is on. lgse/strata#1083
- Settings → General → Sidebar has one chip per built-in place; turning a chip off hides that place in every open window and survives a restart. lgse/strata#1025, lgse/strata#1342
- Hiding a built-in place leaves pins and devices unchanged. lgse/strata#1025
- Right-clicking Home, Network, or a standard folder offers Unpin and Properties; Unpin hides the place and turns its chip off. lgse/strata#1025
- Right-clicking Recent offers Open in New Tab, Unpin, and Properties; Unpin hides Recent and turns its chip off. lgse/strata#1831 (unverified)
- With nothing pinned, the sidebar shows no PINNED heading, separator, or gap, in a browser window and in the file chooser. lgse/strata#1726
- With nothing pinned, the PINNED section stays hidden after every rail sync: first paint, and switching between full, rail, and hidden. lgse/strata#2026
- With nothing pinned, dragging files or folders over the sidebar shows the empty PINNED section; leaving the sidebar hides it again. lgse/strata#1726, lgse/strata#2026
- In the icon rail, that drag shows the empty PINNED section's header row with only its chevron, plus the pin gap. lgse/strata#2062 (unverified)

### Opening in a new tab

- Middle-clicking a place, a pin, or a mounted device row opens its location in a new tab. The original tab keeps its location and selection. lgse/strata#1831
- Each place, pin, and mounted device row menu offers Open in New Tab, which opens that location in a new tab. lgse/strata#1831
- Open in New Tab is the first menu item, followed by a separator. lgse/strata#1831 (unverified)
- An unmounted device row offers no Open in New Tab, and middle-clicking it opens nothing. lgse/strata#1831 (unverified)
- In the file chooser, rows offer no Open in New Tab, and middle-click opens nothing. lgse/strata#1831
- Dragging a sidebar row shows the row's icon and name as the drag image. lgse/strata#1831 (unverified)

### Reordering

- Dragging a row and releasing it on the upper half of another row places it before that row; the lower half places it after. lgse/strata#202, lgse/strata#1161
- Home, Trash, Network, Recent, and the standard folders can be dragged into any order, which is saved and restored after a restart. lgse/strata#1161
- A reorder in one window reorders the sidebar in every other open window. lgse/strata#589
- A plain click on a row navigates and never reorders. lgse/strata#1161
- Dropping a built-in place on a pinned row, or a pinned row on a built-in place, changes nothing and shows no insertion line. lgse/strata#202, lgse/strata#1713
- While a built-in place is dragged over the upper or lower half of another built-in row, an accent line shows in the gap before or after that row. lgse/strata#1713
- Dropping a built-in place on the gap just before or after another built-in row moves it to that side; dropping a row on its own adjacent gap changes nothing. lgse/strata#1713
- A saved order that lacks a newer place gains it beside its default neighbour, so Music appears after Downloads. lgse/strata#1161, lgse/strata#1342

### Spacing and drag feedback

- Pinned rows have the same 2 px spacing as built-in places and devices, in the full sidebar and the icon rail. lgse/strata#1707, lgse/strata#1713, lgse/strata#1390
- Dragging files over a pinned folder's row body shows a highlight and an accent outline, and dropping still moves or copies into that folder. lgse/strata#1692, lgse/strata#1713
- The row-body highlight does not scale the row. lgse/strata#1713 (unverified)
- While a pin insertion line shows, other rows and devices show no hover background; the focus outline is hidden during any drag over the sidebar. lgse/strata#1713
- Only one sidebar drop site shows an indicator at a time, and moving from a folder row onto a gap cancels that row's spring-load. lgse/strata#1713
- Sidebar Home, standard places, pinned folders, and mounted native devices accept file drops from every view; Network and other URI locations except Trash do not. lgse/strata#350, lgse/strata#626

### Devices

- A divider between DEVICES groups is a 1 px line in the theme's border colour at 24% opacity, with 4 px above and below. lgse/strata#2075 (unverified)
- The divider is inset 10 px from each side in the full sidebar and 2 px in the icon rail. lgse/strata#2075 (unverified)

### Collapsible sections

- Clicking the PINNED or DEVICES heading in the full sidebar folds that section's rows away; clicking it again shows them. lgse/strata#1389, lgse/strata#1390
- In the full sidebar, a heading shows its title, a rule filling the width, the count while collapsed, and a chevron at the right edge. lgse/strata#1992
- The heading's chevron points down while the section is expanded and right while it is collapsed. It swaps icons instead of rotating. lgse/strata#1390, lgse/strata#1992
- The heading's title starts in line with the row icons. lgse/strata#1992
- Hovering the PINNED or DEVICES heading shows a gap right of the chevron that matches the gap left of the title, within 1 px. lgse/strata#2060
- A collapsed heading with at least one row shows a count before the chevron. An expanded heading, or a collapsed DEVICES with no rows, shows none. lgse/strata#1390, lgse/strata#1992
- The heading has no padding and is at least 24 px tall; its chevron is at least round(24 × text size / 13) px tall. lgse/strata#1992, lgse/strata#2060 (unverified)
- Hovering a heading fills it with the same width and 6 px rounding as a row's hover fill. lgse/strata#1992
- In the full sidebar, no separator line shows above PINNED or DEVICES; the heading's rule takes its place. The icon rail still draws the separator. lgse/strata#1992
- Clicking a heading toggles its section without taking focus or showing an accent outline, so keyboard focus stays in the file listing. lgse/strata#1992
- A heading focused from the keyboard shows its accent outline. lgse/strata#1992
- The badge counts every row in the section: with 3 pins and the open pin still shown, it reads `3`. lgse/strata#1390 (unverified)
- A collapsed DEVICES badge counts device rows only, not the dividers between drives: two partitions plus one other drive read `3`. lgse/strata#2075
- Collapsing PINNED with a first, middle, or last pin open folds the other pins and leaves the open pin directly under the heading. lgse/strata#1389, lgse/strata#1390
- Expanding PINNED returns the open pin to its original slot, and the pin stays visible throughout the animation. lgse/strata#1390
- With PINNED collapsed, navigating to a pin shows only that pin's row; navigating away from every pin hides it again. lgse/strata#1390 (unverified)
- Collapsing DEVICES hides every device row, including the row of the open device. lgse/strata#1390 (unverified)
- The collapsed states are saved as `sidebar_pinned_collapsed` and `sidebar_devices_collapsed`, both `false` by default, and survive a restart. lgse/strata#1390
- Toggling a section in one window folds or unfolds it in every open window. lgse/strata#1390
- In the icon rail, the PINNED and DEVICES headings keep their row and show only a centred chevron, with no title, rule, or count. lgse/strata#2062
- In the icon rail, a heading's tooltip is its section name, such as "PINNED"; in the full sidebar it has no tooltip. lgse/strata#2062
- The icon rail keeps each section's saved collapsed state. Clicking the rail chevron of a collapsed PINNED unfolds it and clears `sidebar_pinned_collapsed`; clicking again folds it. lgse/strata#2062
- Stepping between the full sidebar and the rail with a section collapsed leaves its rows hidden and moves no row. lgse/strata#2062
- With PINNED collapsed, `g 1` to `g 9` open pins by their full-list number, and pin keycaps keep their numbers. lgse/strata#1390
- With no pins, the PINNED section that appears during a file drag is expanded even when saved collapsed, so drag-to-pin still has a target. lgse/strata#1390 (unverified)
- Drop gaps stay between the pins after a collapse, an expand, or a navigation, so drag-to-pin and reorder targets sit between rows. lgse/strata#1390
- The heading is a button named PINNED or DEVICES with an expanded state. Its accessible description gives the count, such as "3 items". lgse/strata#1390
- The fold animates for 200 ms, or not at all with animations disabled. lgse/strata#1390 (unverified)
- In 10xer mode, `j`/`k` stop on the PINNED and DEVICES headings, and `l`, Enter, or Space on a heading toggles its section. Collapsed rows are skipped. lgse/strata#1390 (unverified)
- In the icon rail, 10xer `j`/`k` and Tab also stop on the chevron-only headings. lgse/strata#2062 (unverified)

### Keyboard

- Outside 10xer mode, Enter on a focused row opens the place with its first item selected; a pointer click opens it with nothing selected. lgse/strata#715
- In 10xer mode, in the sidebar, `j`/`k` and Up/Down move between places, `l`/Enter/Space activate, and `h`/Left/Backspace return to the files with the selection kept. lgse/strata#1284
- In 10xer mode, Down on the last row and Up on the first keep focus on that row. lgse/strata#1284 (unverified)

### Update notice

- When a check finds an update, every open window shows "Update available" over "vX", with a download icon, at the foot of its sidebar. lgse/strata#26, lgse/strata#944, lgse/strata#1581
- The headline follows the interface language, such as "Update verfügbar" in German and "Nouvelle version" in French. lgse/strata#1581
- A prerelease and a stable offer show the same headline; only the version line, such as `v0.5.0-rc.1`, marks a prerelease. lgse/strata#1581 (unverified)
- In a sidebar too narrow for either line, that line stays on one line and is ellipsized at its end. lgse/strata#1581 (unverified)
- In the collapsed sidebar rail the notice shows only its download icon; expanding the sidebar restores both lines. lgse/strata#1581
- The notice keeps the same height in the rail as in the full sidebar. lgse/strata#2062
- In both modes the notice's download icon comes first, in the row icon column, and its dot sits last, at the right end. The rail hides the dot and text. lgse/strata#2062
- The two-line notice row is at least 38 px tall. lgse/strata#1581 (unverified)
- The sidebar update notice and the separator above it span the full sidebar width with no horizontal inset, like the sidebar rows above. lgse/strata#1068

## Design

[docs/preferences.md](https://github.com/lgse/strata/blob/b8938864dc95d2e041a0a442b3b7a63755681f4e/docs/preferences.md) carries the sidebar order, place visibility, folder customization, and device label preferences.

- The sidebar is a list of buttons rebuilt wholesale from preferences, pins, and the volume monitor. Monitor events are coalesced into one idle rebuild that restores the scroll position (lgse/strata#589).
- Trash, Recent, and standard folders navigate directly. Other rows go through `navigate_location`, which validates only non-local locations such as Network and SMB pins, mounting them first when needed (lgse/strata#67, lgse/strata#589). Volume rows mount an unmounted volume on click.
- Built-in places share one saved `sidebar_order` list of ids. Unknown ids are dropped, and a missing id is inserted after its nearest earlier default neighbour so upgraded sidebars look unchanged (lgse/strata#1161).
- Specials and standard folders became one block once both were reorderable; the separator between them was removed (lgse/strata#1161).
- Built-in places are not pins, so their Unpin writes the visibility preference rather than the bookmarks file (lgse/strata#1024, lgse/strata#1025).
- DEVICES shows exactly what GIO reports. A raw `/proc/self/mountinfo` fallback surfaced mounts the backend hides on purpose, so it was removed; visibility policy stays with GIO, GVfs, and udisks2, as in Nautilus (lgse/strata#532, lgse/strata#536).
- Device discovery waits until after first paint so a window never blocks on D-Bus, GVfs, or udisks2 before appearing (lgse/strata#1070).
- A row highlights on click, before its location is validated. A rejected navigation resyncs the highlight to the open location rather than deferring it until validation (lgse/strata#860, lgse/strata#1605).
- Pin gaps supply the spacing between rows, so each row boundary has one spacer. The sidebar box's own 2 px spacing had doubled it around every pin gap (lgse/strata#1707, lgse/strata#1713).
- One drop-feedback owner per sidebar decides which site shows an indicator, so a late validation or a stale leave cannot restore or clear another site's line. The general file-drop outline no longer overrides the row indicator (lgse/strata#1707, lgse/strata#1713).
- The file chooser shares the browser's place reordering, menus, and drag-to-pin. Its sidebar visibility and compact state stay local to the dialog ([docs/portal-file-chooser.md](https://github.com/lgse/strata/blob/e0f73973926ff67e77c2c56cf288b7b7617bb2e5/docs/portal-file-chooser.md), lgse/strata#1713).
- Sidebar rows open new tabs through the window action `win.open-tab-at`, the same path as folders in a listing (lgse/strata#1831).
- PINNED puts the rows above and below the open pin in two revealers, so collapsing keeps that pin in view (lgse/strata#1389, lgse/strata#1390).
- A heading click only writes the preference. The shared preference binding applies it to every sidebar and never calls the setter back ([comment](https://github.com/lgse/strata/pull/1390#issuecomment-6548977252)).
- Collapsing does not renumber `g 1..9` or pin keycaps, matching a sidebar hidden with Ctrl+B. Renumbering visible pins mislabelled keycaps ([comment](https://github.com/lgse/strata/pull/1390#issuecomment-6548977252)).
- The icon rail keeps each heading's row with only its chevron, so a collapsed section can still be expanded there. Hiding headings, or expanding collapsed sections in the rail, moved every row below on Ctrl+B (lgse/strata#2061, lgse/strata#2062). This reverses the rail rule from [comment](https://github.com/lgse/strata/pull/1390#issuecomment-6548977252).
- Headings carry no tooltip in the full sidebar because tooltips are kept for icon-only buttons; the count is the accessible description instead ([comment](https://github.com/lgse/strata/pull/1390#issuecomment-6548977252)). The rail heading is icon-only, so it names its section in a tooltip (lgse/strata#2062).
- Section chevrons swap between a down and a right icon instead of rotating. A CSS-rotated icon is not pixel-snapped, so under GL rendering and fractional scaling it drifted off the eject column (lgse/strata#1992).
- Each heading's rule replaces the separator above its section, following the inline-divider direction in [comment](https://github.com/lgse/strata/issues/1991#issuecomment-6565416607). The rail hides each heading's title and rule, so it keeps the separator (lgse/strata#1992, lgse/strata#2062).
- The chevron's right gap matches the title's left gap; its built-in side bearing supplies most of the inset. This replaces lgse/strata#1992's centring above the eject column, which sat further in from the edge (lgse/strata#2059, lgse/strata#2060).
- The notice text shares a height-homogeneous stack with an empty page. The rail shows the empty page, which drops the width but keeps the height (lgse/strata#2062).
- Row images follow the live interface scale instead of a size request taken at build time, which outlived later text-size changes (lgse/strata#2061, lgse/strata#2062).
- The selected row uses a direct accent tint because tinting the existing highlight token stayed too faint on dark themes (lgse/strata#104, lgse/strata#106).

## History

| Date | PR | Type | Change |
| --- | --- | --- | --- |
| 2026-11-16 | lgse/strata#2449 | fix | Listed each volume-less mount once per location, so gvfs-daemon restarts no longer stack duplicate network-share rows in Devices. |
| 2026-11-09 | lgse/strata#2100 | fix | Reserved the replaced icon's height and width for `g` place keycaps, so sidebar rows no longer shrink while hints show. |
| 2026-11-07 | lgse/strata#2075 | feat | Grouped DEVICES rows by physical drive in the system's drive order, with a divider between drives, so partitions of different disks no longer mix. |
| 2026-11-05 | lgse/strata#2064 | fix | Dropped redundant rail CSS that zeroed label fonts, so row labels return after moving the window off a monitor that railed the sidebar. |
| 2026-11-05 | lgse/strata#2060 | fix | Matched the chevron's right gap to the title's left gap and lined device action icons up with it, replacing lgse/strata#1992's centring. |
| 2026-11-02 | lgse/strata#2026 | fix | Re-hid the empty PINNED section after each rail sync, so no heading shows when nothing is pinned. |
| 2026-11-02 | lgse/strata#1992 | fix | Restyled PINNED and DEVICES headers as row-height inline dividers with a trailing chevron, and stopped clicks taking focus. |
| 2026-10-31 | lgse/strata#1390 | feat | Made PINNED and DEVICES collapsible, saved across windows, with the open pin kept under PINNED. |
| 2026-10-29 | lgse/strata#1909 | fix | Made sidebar hover a neutral tint, so a hovered old place no longer looks like a second selected row. |
| 2026-10-17 | lgse/strata#1726 | feat | Added Connect to server… to the Network row's menu, with an address field and an optional pin, so network locations can be added without typing in the location bar. |
| 2026-10-15 | lgse/strata#1605 | fix | Returned the highlight to the open place after a rejected place click. |
| 2026-10-13 | lgse/strata#1606 | fix | Made the header toggle step full, rail, hidden, saved the rail as `sidebar_compact`, and made the automatic rail edge-triggered under one fit rule. |
| 2026-10-12 | lgse/strata#1581 | fix | Split the update notice into an "Update available" headline over the version, so it fits the default width in every language. |
| 2026-10-11 | lgse/strata#1564 | feat | Kept the update notice on one line, middle-ellipsized, with a prerelease kind before the version. |
| 2026-10-02 | lgse/strata#1370 | fix | Showed saved folder colours and custom icons on sidebar rows and added Customize… to local rows. |
| 2026-10-02 | lgse/strata#1350 | feat | Persisted the collapsed state and synchronized it across windows so new windows open as last left. |
| 2026-09-30 | lgse/strata#1342 | feat | Added XDG Music as a standard place with its own visibility chip. |
| 2026-09-23 | lgse/strata#1161 | feat | Made Home, Trash, Network, and Recent reorderable with the standard folders in one saved order. |
| 2026-09-22 | lgse/strata#1176 | fix | Clamped the reopen width to the measured minimum so icons are not clipped at small text sizes. |
| 2026-09-15 | lgse/strata#1025 | feat | Added per-place visibility chips and Unpin and Properties menus on built-in places. |
| 2026-09-08 | lgse/strata#589 | refactor | Separated sidebar assembly from window policy and shared place-row bindings. |
| 2026-09-01 | lgse/strata#106 | fix | Raised the selected-row contrast with a direct accent tint and accent icon. |

## Known gaps

- NAS shares mounted by the system at native paths do not appear unless GIO reports them. lgse/strata#1209
- In the icon rail, a section chevron cannot keep its full-width x position, which lies past the rail's edge; it recentres instead. lgse/strata#2062

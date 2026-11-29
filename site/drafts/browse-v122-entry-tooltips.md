---
proposed: {page: reference/keyboard-navigation.md, section: "Arrows, the header, and the sidebar"}
nodes: [browser/view-modes/entry-tooltips]
reason: Entry hover tooltips across Icons cards, Columns rows, and List Name cells shipped in v1.2.2 as browser/view-modes/entry-tooltips, which is not yet in pagemap.yaml. Add browser/view-modes/entry-tooltips to pagemap.yaml (on the Keyboard navigation reference or a future Views reference) and keep this full timing and formatting specification.
release: v1.2.2
---

### Entry hover tooltips

Resting the pointer on an Icons card, a Columns row (including its icon, size badge,
or chevron), or a List **Name** cell for **900 ms** shows an entry tooltip:

- **Icons and Columns:** shows the entry's full name over its modified date (formatted
  according to **Settings → General → DATE & TIME → Modified date format**) whenever the modified date is
  known, whether or not the name is truncated. When no modified date is available, a
  truncated name shows alone and an untruncated name shows no tooltip.
- **List:** only the **Name** cell shows a tooltip, and only when the name is
  truncated (never a modified date, even with the Modified column hidden). Mode, Size,
  Type, Modified, Duration, Dimensions, and Created cells show no entry tooltip.

Moving the pointer more than 4 px on either axis, or leaving the card, row, or cell,
restarts the 900 ms wait so sweeping across items never flashes tooltips. Pressing any
mouse button cancels the wait until the pointer moves again. Keyboard focus (including
10xer `j`/`k` and arrow navigation) and rows being renamed inline never show an entry
tooltip.

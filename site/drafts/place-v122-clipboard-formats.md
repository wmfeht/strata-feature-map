---
proposed: {page: new}
nodes: [operations/clipboard/file-manager-formats]
reason: Cross-file-manager clipboard format exchange (x-special/gnome-copied-files, application/x-kde-cutselection, text/uri-list, and GDK FileList) shipped in v1.2.2 and has no reference page. Promote into an Everyday operations reference page (and summarize in guide/operations.md under "Copy, move, and paste") after adding operations/clipboard/file-manager-formats to site/pagemap.yaml and dropping it from site/unguided.yaml.
release: v1.2.2
---

## Clipboard exchange with other file managers

When you copy (`Ctrl+C`) or cut (`Ctrl+X`) files in Strata, Strata publishes
four clipboard representations together so files paste cleanly across Linux
desktops and file managers:

- a GTK/GDK file list;
- `text/uri-list` with one URI per CRLF-terminated line;
- `x-special/gnome-copied-files` starting with `copy` (`Ctrl+C`) or `cut`
  (`Ctrl+X`), followed by one URI per line with no trailing newline;
- `application/x-kde-cutselection` set to `0` for copy or `1` for cut.

Files copied in Strata paste in Nautilus, Nemo, Caja, Thunar, Dolphin, and the
GNOME Desktop Icons NG extension, and files cut in Strata move (rather than
copy) when pasted in Nautilus or Dolphin. If a paste consumes only part of a
cut selection, the clipboard retains the remaining items marked as `cut` with
the KDE cut flag set to `1`.

### Pasting from other file managers

When you press `Ctrl+V` in Strata:

- If `x-special/gnome-copied-files` is present and starts with `cut` or `copy`
  (with LF or CRLF line endings and optional trailing newline) and names at
  least one file, Strata uses it to decide move vs. copy regardless of the KDE
  flag. A clipboard offering only `x-special/gnome-copied-files` (without a
  file list or `text/uri-list`) still pastes.
- Otherwise Strata reads the file list / `text/uri-list` and treats the paste as
  a move when `application/x-kde-cutselection` starts with `1`, or as a copy
  when it is `0` or absent.
- A cut made in the same Strata process still pastes as a move even when the
  clipboard carries no cut marker, because Strata also checks its process-wide
  cut list. A cut made in another running Strata process pastes as a move
  through the cut markers Strata publishes on the clipboard.

---
proposed: {page: new}
nodes: [operations/drag-and-drop/content-drops]
reason: Saving images, selected text, and web addresses dragged from web browsers and other applications shipped in v1.2.2 and has no reference page or section. Promote to a new Everyday operations reference page (or a standalone "Content drops" reference page) and summarize in guide/operations.md under "Drag and drop" after adding operations/drag-and-drop/content-drops to site/pagemap.yaml and dropping it from site/unguided.yaml.
release: v1.2.2
---

## Dropping content from other applications

Besides files, Strata accepts an image, selected text, or an HTTP/HTTPS address
dragged from a web browser or another application and saves it as a new file in
the target local folder.

| Dropped content | Saved as |
| --- | --- |
| Image data (such as from Firefox) | PNG file, `image.png` |
| Image file contents (such as from Chromium-based browsers) | Original bytes under the browser's stem, with the extension of the detected format (PNG, JPEG, GIF, WebP, AVIF, BMP, TIFF, or ICO) |
| Selected text | UTF-8 text file, `dropped text.txt` |
| Credential-free HTTP or HTTPS address | Freedesktop link file, `<host>.desktop` (dropping any leading `www.`, so `https://www.example.com/` saves as `example.com.desktop`) |

Default filenames follow the interface language (`image.png` and `dropped
text.txt` in English).

### Choosing between offers

- A drag offering real files together with image data (such as from a screenshot
  tool or image viewer) copies or moves the files and saves no image.
- A drag offering an image together with web addresses only saves the image. If
  the image cannot be read or is not a recognized format, the offered address or
  text is saved instead. If the drop lands before Strata finishes reading the
  hovered address list, the address's `.desktop` link is saved instead.
- Dropped plain text that is exactly one credential-free HTTP or HTTPS address
  saves as a `.desktop` link rather than text.
- An address offered in multiple formats at once saves one link. A URI list
  containing several valid web addresses saves one `.desktop` file per address.
- An address with embedded credentials, a scheme other than `http`/`https`, or a
  length over 16 KiB is not treated as a web link. A URI list that contains at
  least one HTTP/HTTPS address is refused whole if any entry cannot become a
  link (for example, a list mixing web addresses with local files); a URI list
  with no web address transfers as files.
- Strata's own tab and sidebar reorder drags are never saved as text.

### Web links

Dropping a web address never contacts the network, and an image URL is never
downloaded. Strata writes a non-executable `Type=Link` desktop entry containing
`Name`, `URL`, and `Icon=text-html`, with no `Exec` key so it cannot run a
program. Opening that `.desktop` file in Strata opens the address in your
default browser.

### Targets, naming, and atomic saves

- **Accepted targets:** folder rows in Columns, List, and Icons, pane
  backgrounds, parent breadcrumbs, sidebar folders, and tabs. Content drags
  highlight rows, spring-load folders, and auto-scroll views just like file
  drags. Remote folders, Trash, and Recent do not accept content drops.
- **No overwrites:** a name already in use receives a numeric suffix, such as
  `dropped text (1).txt`. Existing entries — including dangling symbolic links —
  are never replaced.
- **Atomic publishing:** files are written to a temporary file and published
  only once complete. On filesystems that support neither no-replace renames nor
  hard links (such as some FUSE mounts), the file is written in place and
  removed if writing fails. Pasting an image from the clipboard uses the same
  atomic save path.
- **After saving:** with **Open folder after dropping files** enabled, the saved
  file is selected in the destination folder unless you navigated away
  meanwhile.

### Failures

- Dropping onto a read-only folder writes nothing and shows **Unable to save
  dropped content**.
- When nothing else was offered, an unreadable image shows **Unable to save
  dropped content** with the read error message, an unrecognized format shows
  **Unsupported image format**, and an image larger than 64 MiB shows **The
  dropped content is too large**.
- If saving one link in a multi-address drop fails, earlier saved links remain
  and the error is shown.

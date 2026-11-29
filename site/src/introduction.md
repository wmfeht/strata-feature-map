---
nodes: [app/packaging/installer]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Start here

Strata is a fast, keyboard-first GTK file manager for Linux, built for Arch
Linux and Omarchy. It may also run on other x86_64 or aarch64 Linux systems with
GTK 4.12+ and glibc 2.39+.

## Install

<!-- node: app/packaging/installer, System checks -->
<!-- node: app/packaging/installer, Setup menu -->
<!-- node: app/packaging/installer, Dependencies -->
<!-- node: app/packaging/installer, Download and verification -->
<!-- node: app/packaging/installer, Install -->
<!-- node: app/packaging/installer, Desktop integrations -->

Run this as your normal user, not root:

```bash
curl -fsSL https://raw.githubusercontent.com/lgse/strata/main/install.sh | bash
```

The installer runs five steps:

1. It checks your machine (x86_64 or aarch64, glibc 2.39+) and prints your
   distribution and architecture, such as `Arch Linux · x86_64`.
2. Under **Choose your setup**, pick **Install Strata (recommended)** for every
   integration your system supports: application launcher, default file manager,
   "Open file location", and Open and Save dialogs. On Arch-based systems it
   adds missing SMB share and camera RAW support, on Omarchy the file-manager
   shortcuts, and with udiskie encrypted-drive unlock. Pick **Customize
   installation** to uncheck any option. On other distributions, it lists
   required libraries and stops unless you confirm they are installed.
3. It downloads the latest stable release's signed manifest, verifies its
   signature, and checks the archive's size and SHA-256 before extracting. It
   needs no GitHub account or `gh`.
4. On Arch-based systems, including Omarchy, it installs missing packages in one
   `sudo pacman` transaction with pacman's confirmation.
5. It installs `~/.local/bin/strata`, then sets up your chosen integrations.

Press `q` in a menu to cancel without changing anything (Escape also works in
the arrow-key menu). If the summary warns that `~/.local/bin` is not on `PATH`,
add it in your shell configuration, or start Strata from your launcher.

## First launch

<!-- node: app/packaging/installer, Install -->

Start Strata from your launcher, or run:

```bash
strata
```

<!-- Screenshot: introduction-first-launch.png. Strata just after first launch:
Home open in Columns view, sidebar on the left with inline PINNED/DEVICES
dividers, footer showing "F1 Shortcuts" at the left and the selected item's name
and modified date (or item count) at the right. Window buttons depend on desktop
(hidden on Hyprland, Sway, i3, and niri; Minimize, Maximize, and Close shown on
GNOME, KDE, and other desktops). -->

Strata opens your home folder in Columns view. Each folder you open adds a
column to the right, so the path you took stays visible. The sidebar lists Home,
Trash, Network, and your standard folders. Folders you pin appear under
**PINNED**, and drives under **DEVICES**. On Omarchy Quattro, Strata follows your
desktop theme; otherwise it starts in Tokyo Night.

Try these three things first:

1. **Switch views.** Press Ctrl+1 for Columns, Ctrl+2 for Icons, and Ctrl+3 for
   List. Strata remembers your choice.
2. **Preview a file.** Click an image or text file, or select it and press
   Space. Press Space again to close the preview. Double-click opens it.
3. **Search everywhere.** Press Ctrl+K and type part of a name. Search covers
   your home folder and mounted local drives, wherever you are.

Forgot a key? Press F1, or click **F1 Shortcuts** in the footer, to search every
shortcut. Ctrl+, opens **Settings**.

## Where to go next

<!-- node: app/packaging/installer -->

- [Install and integrate](guide/install.md): unattended installs, default file
  manager, system file chooser, and updates.
- [Views](guide/views.md): Columns, Icons, and List, sorting, and per-folder
  settings.
- [Keyboard](guide/keyboard.md): the shortcuts worth learning and how to look up
  the rest.
- [Find files](guide/search.md): filter a folder or search everywhere.
- [Previews](guide/previews.md): the preview panel, quick looks, media, and
  documents.
- [Everyday operations](guide/operations.md): copy, move, rename, trash, undo,
  archives, and jobs.
- [Custom actions](guide/actions.md): add your own scripts to the right-click
  menu.
- [Themes](guide/themes.md): bundled themes, Omarchy, and your own colors.
- [Settings](guide/settings.md): where settings live and which to change.
- [Remote and devices](guide/remote.md): SMB, SFTP, phones, cameras, and drives.
- [10xer mode](guide/10xer.md): a Yazi-style key map for keyboard-only work.

**Full detail:** [Installation and desktop integration](reference/install.md)
covers every installer option, manual installation, and uninstalling.

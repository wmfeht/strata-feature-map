---
nodes: [settings/preferences, settings/preferences/storage, settings/preferences/date-format, settings/preferences/language]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Settings

Change how Strata looks and behaves from one panel, and keep most settings in
one TOML file you can track in your dotfiles.

## Open Settings

<!-- node: settings/preferences, Opening and closing -->
<!-- node: settings/preferences, Settings search -->

Press Ctrl+, or click **Settings** in the header. The panel opens immediately at
the browser's text size (capped at 1250×800 px), starting on **General**; the
other pages are **Appearance**, **Actions**, **Keyboard**, **Integrations**,
**Updates** (hidden on builds without the in-app updater), **Diagnostics**, and
**About**.

Type in **Search settings** to jump to a row ("font size" finds **Text size**).
Press Escape to clear the search; press it again or click outside to close. To
check preview and device dependencies, open **Diagnostics** and click **Run**
(**Copy report** copies the output).

## Find settings.toml

<!-- node: settings/preferences/storage, Saving -->
<!-- node: settings/preferences/storage, Loading and recovery -->

Changes save immediately to `~/.config/strata/settings.toml` (or
`$XDG_CONFIG_HOME/strata/settings.toml`). Fresh installs create the file on the
first change.

To edit by hand, close every Strata window, edit in place (duplicate keys make
the file invalid), and reopen Strata:

```toml
language = "fr"
date_format = "iso"
show_hidden = true
```

## Keep settings in your dotfiles

<!-- node: settings/preferences/storage, Symlinked settings file -->
<!-- node: settings/preferences/storage, Loading and recovery -->
<!-- node: settings/preferences/storage, Saves from several processes -->

Change any setting once so the file exists, close Strata, move it into your
dotfiles, and symlink it back:

```sh
mkdir -p ~/dotfiles/strata
mv ~/.config/strata/settings.toml ~/dotfiles/strata/settings.toml
ln -s ~/dotfiles/strata/settings.toml ~/.config/strata/settings.toml
```

On another machine, close Strata, remove any existing `settings.toml`, run
`mkdir -p ~/.config/strata`, and run the same `ln -s` command. Strata writes
through your symlink and preserves permissions, provided you own both link and
existing target.

Restart Strata after pulling updates; each save updates only changed keys so
pulled edits to other keys survive. Link `settings.toml` and `themes/` (not
`~/.config/strata`, where `tabs.toml` churns); copy custom actions into
`actions/` instead of linking it.

## Settings worth changing

<!-- node: settings/preferences/language, Language setting -->
<!-- node: settings/preferences, Units -->
<!-- node: settings/preferences/date-format, Choosing a format -->
<!-- node: settings/preferences/date-format, Relative labels -->
<!-- node: settings/preferences, Video preview start -->
<!-- node: settings/preferences, Default directory -->
<!-- node: settings/preferences, Hidden files -->

### Language

Under **General → LANGUAGE & UNITS**, **Language** offers **Auto-detect** and 13
languages by their own names, such as **Français**, **Magyar**, or **正體中文**.
Click **Restart now** to apply. Japanese, Korean, and Chinese need a CJK font
like Noto Sans CJK.

In `settings.toml`, use `"auto"` or `en`, `fr`, `hu`, `de`, `es`, `it`, `pt-BR`,
`ru`, `vi`, `ja`, `ko`, `zh-CN`, or `zh-TW`.

### Units

In the same **LANGUAGE & UNITS** group, **Units** picks **Metric** (default) or
**Imperial** for distances, heights, and volumes, such as in route previews.

### Modified date format

**General → Modified date format** sets file times in lists (including the
optional **Created** column), tooltips, and previews.

| Choice | Looks like | `date_format =` |
| --- | --- | --- |
| **Relative** (default) | "Just now", "5m ago", "Monday", "2w ago" | `"relative"` |
| **ISO 8601** | `2026-09-17 14:30` | `"iso"` |
| **Long** | "September 17, 2026, 14:30" | `"long"` |

### Video preview start

Under **General → BROWSING → Video preview start**, pick 0–99% (steps of 5) to
open videos partway in. Videos already previewed this session resume where you
left off.

### Window buttons

Under **General → WINDOW BUTTONS**, use **Show minimize button**, **Show
maximize button**, and **Show close button** to toggle top-bar buttons. Without
a saved choice, Strata hides all three on Hyprland, Sway, i3, and niri, and
shows them elsewhere.

### Where new windows open

Under **General → Default directory**, click **Home directory** to pick a
folder; turn off **Restore open tabs** to always open there. **Reset** restores
home.

### Hidden files

Press Ctrl+H or Ctrl+. to toggle hidden files across all windows.

## Good to know

<!-- node: settings/preferences/storage, Synchronization -->
<!-- node: settings/preferences/storage, Loading and recovery -->
<!-- node: settings/preferences/storage, Save notices -->
<!-- node: settings/preferences/storage, Saving -->

- Changes apply to every open window at once, except **Language** and
  **Appearance → Interface renderer**, which apply on restart.
- Opening Settings never writes to `settings.toml`.
- One bad value falls back to its default alone; a list with one bad entry keeps
  the rest.
- Invalid TOML loads defaults and disables saving; your first change shows
  **Settings file can't be read**.
- Failed saves show **Settings can't be saved** and retry on each change.

**Full detail:** the [Themes reference](../reference/themes.md) covers
**Appearance**; [Browser tabs](../reference/keyboard-navigation.md#browser-tabs)
covers **Restore open tabs**.

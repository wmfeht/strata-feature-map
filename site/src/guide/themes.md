---
nodes: [settings/themes, settings/themes/omarchy, settings/themes/icons]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Themes

Strata ships 95 themes, follows your desktop's light/dark mode or Omarchy theme,
and reads your own theme files. Changes restyle every open window at once.

## Pick a bundled theme

<!-- node: settings/themes, Theme library -->
<!-- node: settings/themes/omarchy, Following -->

Press Ctrl+, and open **Appearance**. On Omarchy, turn off **Follow Omarchy**
under **THEME** first. In **THEME LIBRARY**, filter with **Search themes**,
**Light**, or **Dark**, then click a card. A fresh install without Omarchy
Quattro starts with Tokyo Night.

To switch light and dark themes automatically with your desktop, turn on
**Follow system light/dark mode** under **THEME**, then pick any card from a
paired family (such as Catppuccin, One, Rosé Pine, or Solarized). Strata follows
your desktop's light/dark preference live across 28 curated pairs without
loading your desktop GTK theme; unpaired themes such as Tokyo Night keep one
palette. Enabling it turns **Follow Omarchy** off.

## Follow Omarchy

<!-- node: settings/themes/omarchy, Following -->
<!-- node: settings/themes/omarchy, Variants -->
<!-- node: settings/themes/omarchy, Per-theme memory -->

On Omarchy Quattro, a fresh install follows your desktop theme. **Follow
Omarchy** sits under **THEME** and turns off **Follow system light/dark mode**
when enabled. Switching Omarchy themes or editing `colors.toml` restyles open
windows without a restart.

**Omarchy variant** sets how Strata lays out the palette and is remembered per
Omarchy theme:

- **Lighter** puts file columns on the background and other panes on the darker
  pane color.
- **Darker** (default) puts the whole window on the darker pane color.
- **Contrast** keeps Darker and raises text, accent, and border contrast.

## Write your own theme

<!-- node: settings/themes, Custom themes -->

Create `~/.config/strata/themes` and save a TOML file with a name and nine
colors (`danger` is optional):

```sh
mkdir -p ~/.config/strata/themes
```

Save `~/.config/strata/themes/ocean-blue.toml`:

```toml
name = "Ocean Blue"
background = "#0c1a2b"
surface = "#122438"
text = "#c9deed"
accent = "#4fd6ff"
danger = "#ff6b7a"
muted = "#1e3a52"
highlight = "#244d68"
border = "#315b75"
dim_text = "#6f8da3"
```

Restart Strata if the folder did not exist at startup, then click your theme in
the library (turn off **Follow Omarchy** first). Colors accept hex (`#rgb`,
`#rrggbb`, `#rrggbbaa`), `rgb()`, or color names; invalid files are skipped.
Once selected, saving the file—even through a dotfiles symlink—recolors every
window live, so generators like matugen work.

Or click **Add theme** below the library to open **Add a theme**, seeded from
your current theme. Edits preview live, **Cancel** reverts, and **Add theme**
saves and selects the new file.

## Syntax colors for code previews

<!-- node: settings/themes, Syntax colors -->
<!-- node: settings/themes/omarchy, Following -->

Add any of these five keys to tune code previews (saving recolors open previews
at once):

```toml
syntax_keyword = "#ff7b72"
syntax_string = "#7ee787"
syntax_constant = "#79c0ff"
syntax_type = "#ffa657"
syntax_preprocessor = "#d2a8ff"
```

Omitted keys derive from `accent` and `text`; comments use `dim_text` and
Markdown headings use `accent`. **Add a theme** includes pickers for all five.
Bundled themes and Omarchy bring their own syntax colors.

## Good to know

<!-- node: settings/themes, Custom themes -->
<!-- node: settings/themes/icons, Color -->
<!-- node: settings/themes, Styling and effects -->
<!-- node: settings/themes, User stylesheet -->

- Naming a file after a bundled theme id, such as `dracula.toml`, replaces it;
  saving from **Add a theme** picks a free name like `dracula-2.toml`.
- Code and config files keep their own icon colors; set **File icon colors** to
  **Theme colors** to tint them in the accent.
- Desktop GTK themes and `~/.config/gtk-4.0/gtk.css` do not affect Strata; put
  live overrides in `~/.config/strata/style.css` using `@strata_*` colors.
- **Corner roundness** scales corners from 0 to 200 (default 60). **Interface
  font** sets the typeface outside file previews.
- **Reduce motion** disables interface and toolkit animations across windows and
  restores your desktop setting when turned off.

**Full detail:** the [Themes reference](../reference/themes.md) covers system
light/dark pairs, Base16 mapping, desktop isolation, the user stylesheet, live
updates, a matugen template, and Omarchy colors.

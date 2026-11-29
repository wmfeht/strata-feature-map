---
title: Themes and appearance
status: shipped
origin: {issue: lgse/strata#82, pr: lgse/strata#96}
branch: null
reviewed_at: 53fbf4034631a59da34fa904a63e5d319ac5734d
review: draft
code: [src/ui/theme.rs, src/ui/theme/color.rs, src/ui/theme/document_style.rs, src/ui/theme/generated_css.rs, src/ui/theme/gtk_settings.rs, src/ui/theme/library.rs, src/ui/theme/listeners.rs, src/ui/theme/source_style.rs, src/ui/theme/watch.rs, src/ui/theme/weak_registry.rs, src/ui/settings/theme.rs, src/ui/settings/theme/editor.rs, data/themes/catalog.toml, data/theme-empty.css, src/util/gresource.rs]
tests: [src/ui/theme/tests.rs, src/ui/theme/tests/catalog.rs, src/ui/theme/tests/custom.rs, src/ui/theme/tests/live.rs, src/ui/theme/tests/syntax.rs, src/ui/theme/tests/density.rs, src/ui/settings/theme/tests.rs, src/ui/settings/theme/editor/tests.rs, src/ui/settings/tests/dismissal.rs, src/util/gresource/tests.rs, src/ui/preferences/tests/preferences/themes.rs]
docs: [site/src/reference/themes.md, docs/preferences.md, docs/themes.md]
related: [browser/view-modes/text-size, preview/preview-panel, browser/view-modes/density, settings/themes/corner-roundness, settings/themes/interface-font, settings/themes/omarchy, settings/themes/portal-text-scaling, settings/themes/follow-system]
---

## Summary

The Settings → Appearance page and the color system behind it. It covers 95 bundled themes, custom theme files and their editor, syntax palettes, file icon colors, element glow, the interface renderer, font rendering, an optional user stylesheet, the uncomposited popup fallback, and Frame density bar spacing. Children: `settings/themes/omarchy` (following the Omarchy Quattro theme), `settings/themes/follow-system` (following the desktop light/dark mode), `settings/themes/icons` (bundled Lucide and Catppuccin icons), and `settings/themes/corner-roundness` (the corner radius scale). Further children: `settings/themes/interface-font` (the interface typeface) and `settings/themes/portal-text-scaling` (desktop text scaling in a process Strata restarts without GTK portals). Text size, also on this page, is `browser/view-modes/text-size`. The density sliders are `browser/view-modes/density`.

## Behavior

### Theme library

- Settings → Appearance lists 95 bundled themes in alphabetical order in a scrolling library. lgse/strata#96
- Typing in "Search themes" hides cards whose names do not contain the query, ignoring case. lgse/strata#96
- While Settings row controls sit beside their descriptions, the "Search themes" field is at least 180 px wide; while they stack, it has no minimum. lgse/strata#849, lgse/strata#2233 (unverified)
- The All, Light, and Dark filter combines with the search query. lgse/strata#96
- A theme is filed under Light when its background's relative luminance exceeds 0.4, including backgrounds written as `rgb()` or `#fff`. lgse/strata#742
- Every bundled theme's text has at least 4.5:1 contrast on its background and 3:1 on its surface. lgse/strata#1570, lgse/strata#1459
- Every bundled theme's dim text, as loaded, has at least 4.5:1 contrast on its background and 3:1 on its surface. lgse/strata#1724
- Loading a bundled theme whose catalog dim text misses those floors blends it toward its text color in 1/255 steps, stopping at the first that passes. Tokyo Night's #737aa2 loads as #767da6. lgse/strata#1724 (unverified)
- A custom theme file keeps its dim text as written, even below those floors. lgse/strata#1724
- Material Lighter draws text in #455A64, 6.94:1 on its background, and dim text in #5c7785, lifted from its catalog #607D8B. lgse/strata#1570, lgse/strata#1459, lgse/strata#1724 (unverified)
- Material Vivid draws text in #9e9e9e, 6.01:1 on its background. lgse/strata#1570, lgse/strata#1459
- Clicking a card applies that theme immediately and marks the card with a check. With Follow system light/dark mode on, the click picks the family instead (`settings/themes/follow-system`). lgse/strata#96, lgse/strata#2094
- A fresh install without Omarchy starts with Tokyo Night; a saved selection survives restart. lgse/strata#542
- A saved theme id that matches no bundled or custom theme falls back to Azure Glow at startup. lgse/strata#542, lgse/strata#1794

### Custom themes

- Valid `.toml` files in `~/.config/strata/themes` load at startup, are re-read when one changes, and appear after the bundled themes, keyed by file stem. lgse/strata#96, lgse/strata#1620 (unverified)
- A custom file whose stem matches a bundled theme id replaces that bundled theme. lgse/strata#96
- An invalid custom `.toml` file is always skipped at startup, falling back to Azure Glow if selected. On live re-read it is skipped too, keeping the previous in-memory palette only when that id is absent from the merged list. lgse/strata#762, lgse/strata#1620 (unverified)
- A custom file with a GTK-only color form, such as 9-digit hex, loads with colors as `#rrggbb`, or `#rrggbbaa` when translucent; the file is not rewritten. lgse/strata#1554, lgse/strata#1429
- With a custom theme selected, rewriting its `.toml` file, such as changing `accent`, re-applies the new colors in every open window without a restart. lgse/strata#1620
- A selected custom theme's `.toml` file may be a symlink, such as into `~/dotfiles`. Rewriting the link's target re-applies its colors in every open window without a restart. lgse/strata#1887
- A `.toml` link whose target does not exist yet stays watched. Once the target is written, the theme appears in the list, and later rewrites re-apply live. lgse/strata#1887
- Each re-read recomputes the watched link targets, so links added, removed, or repointed in the themes directory take effect from the next re-read. lgse/strata#1887
- A dangling `.toml` link whose target's folder does not exist is not watched until a later re-read finds that folder. lgse/strata#1887 (unverified)
- A live re-apply also recolors interface icons and code-preview syntax colors. lgse/strata#1620
- `.toml` changes in the themes directory less than 75 ms apart trigger one re-read, 75 ms after the last. lgse/strata#1620
- When a selected file whose stem matches no bundled theme is caught mid-write, invalid, or deleted, its colors stay until the next valid write. lgse/strata#1620
- While such a file is unreadable, its theme stays in the theme list. lgse/strata#1620
- Only `.toml` files directly in `~/.config/strata/themes`, and the resolved target of each `.toml` symlink there, trigger a re-read. Other extensions, subdirectories, and files beside a link target do not. lgse/strata#1620, lgse/strata#1887 (unverified)
- Saving a theme from the editor re-arms the watch, so a themes directory that the save creates is watched. lgse/strata#1620
- When `~/.config/strata/themes` is missing at startup, files and links created there later are not re-read until an editor save or a restart. lgse/strata#1620, lgse/strata#1887
- While following Omarchy, rewriting a custom theme file changes no colors. lgse/strata#1620 (unverified)
- During an editor preview, rewriting the selected file keeps the preview applied. lgse/strata#1620 (unverified)
- Deleting or breaking a selected custom `tokyo-night.toml` applies the bundled theme's colors at once, and the bundled theme replaces it in the list. lgse/strata#1620 (unverified)
- With a bundled theme selected, creating a custom file with its id, such as `dracula.toml`, applies that file's colors without a restart. lgse/strata#1620 (unverified)
- In an open Settings page, a re-read never redraws existing theme cards; a new file's card appears when a re-read changes the selected colors, or at the next theme or preference change. lgse/strata#1620 (unverified)
- Add theme opens an "Add a theme" panel with a name field and 14 color pickers seeded from the theme in use. lgse/strata#762, lgse/strata#2094
- In that panel the name field is named "Theme name", and each color picker is named after its row label. lgse/strata#1896 (unverified)
- Each color field's grid cell in that panel is named once after its field, such as "Background", not "Background Background". lgse/strata#2012, lgse/strata#2030
- Each picker change previews across the interface and open code previews; Cancel restores the theme in use. lgse/strata#762, lgse/strata#2094
- Reopening Add theme after Cancel or after Settings closes starts from the colors of the theme in use, with an empty name and no error. lgse/strata#1457, lgse/strata#1533 (unverified)
- Pressing Add theme while the editor is open keeps the current draft. lgse/strata#1533 (unverified)
- Closing Settings by Escape, Close settings, a click outside the panel, or closing the window discards an unsaved preview and collapses the editor. lgse/strata#1457, lgse/strata#1533
- Discarding a preview this way re-applies the saved theme in every open window and in windows opened later. lgse/strata#1457, lgse/strata#1533
- While a preview is active, changing text size, toggling Element glow, or an Omarchy theme change while following Omarchy keeps the preview applied. lgse/strata#1457, lgse/strata#1533
- Cancel, or closing Settings, in one window leaves a preview started later in another window applied. lgse/strata#1533
- Clicking a theme card or toggling Follow Omarchy during a preview ends the preview. lgse/strata#1457, lgse/strata#1533
- When followed Omarchy state disappears during a preview, the preview ends and the selected built-in theme applies. lgse/strata#1457, lgse/strata#1533
- Add theme saves the name and all 14 colors to a TOML file in `~/.config/strata/themes` and selects the new theme. lgse/strata#762
- Saving never overwrites a file in `~/.config/strata/themes`. When `<id>.toml` exists, even invalid or a dangling link, the theme saves as the next free `<id>-N.toml`. lgse/strata#1455, lgse/strata#1544
- A new theme file is created owner-only, mode 0600. lgse/strata#39, lgse/strata#1544
- The editor saves a theme under its lowercased name's ASCII letters and digits joined by `-`, so `Ocean Blue` becomes `ocean-blue.toml`. lgse/strata#762
- Saving a theme named `Dracula` creates `dracula-2.toml` and leaves the bundled Dracula in place. lgse/strata#1544, lgse/strata#1570
- A name with no ASCII letters or digits, such as `日本語` or `!!!`, saves as `custom-theme.toml` and is listed under its typed name. lgse/strata#1570, lgse/strata#1458
- A second such name saves as `custom-theme-2.toml`, the next as `custom-theme-3.toml`. lgse/strata#1570, lgse/strata#1458
- Saving with an empty or whitespace-only name shows "Enter a theme name" and writes nothing. lgse/strata#762, lgse/strata#1570 (unverified)
- A swatch's color chooser draws its Cancel and Select buttons, hex entry, sliders, and value popups in the active theme, following live theme changes. lgse/strata#1570, lgse/strata#1460
- A keyboard-focused Select button in a swatch's color chooser shows a 3 px accent halo at 28% opacity and no outline. lgse/strata#2049
- Editor color swatches keep rounded corners with no square fragments when normal, hovered, focused, or pressed. lgse/strata#582

### Syntax colors

- Code previews color keywords, strings, constants, types, and preprocessor directives from the active theme; all 95 bundled themes define these five colors. lgse/strata#762
- In a custom file, each `syntax_*` key overrides one role; an omitted key keeps its color derived from accent and text. lgse/strata#762
- Comments use the dim text color and Markdown headings use the accent color. lgse/strata#762
- A custom theme whose colors are written as `rgb()`, short hex, or color names keeps syntax colors in code previews. lgse/strata#742
- The editor saves each picked color as `#rrggbb`. lgse/strata#742 (unverified)
- A style scheme named `strata-current` in the user's GtkSourceView styles folder does not change code-preview colors. lgse/strata#1729
- Code previews keep syntax colors when `~/.cache/strata` cannot be written. lgse/strata#1729
- A language definition in the user's `gtksourceview-5` folder, under the data or home folder, is never read; code previews use GtkSourceView's bundled and system languages. lgse/strata#1729

### File icons

- Settings → Appearance has a File icons group with a File icon colors menu: Brand colors, the default, and Theme colors. lgse/strata#1588
- The File icons heading follows the interface language, so under Magyar it reads "FÁJLIKONOK", not "FILE ICONS". lgse/strata#2014, lgse/strata#2027
- A File icon colors choice applies in every open window at once. lgse/strata#1588
- The choice is saved as `file_icon_colors = "brand"` or `"theme"`; a missing key reads as Brand colors. lgse/strata#1588 (unverified)
- A theme gets Mocha file icons when its background's (299R + 587G + 114B) ÷ 1000 is below 128, otherwise Latte. lgse/strata#1588 (unverified)
- A background that cannot be parsed gets Mocha file icons. lgse/strata#1588 (unverified)
- The File icons group has a Show thumbnails switch after File icon colors, on by default; its choice is saved as `show_thumbnails` and survives restart. lgse/strata#1651
- The File icons group has an STL model thumbnails switch, off by default. Its subtitle reads "Render local STL models as file thumbnails, one at a time. Requires Show thumbnails." lgse/strata#1789
- The STL model thumbnails switch sits after Show thumbnails. Its choice is saved as `stl_thumbnails`, and a missing key reads as off. lgse/strata#1789 (unverified)

### Styling and effects

- Settings navigation, close, and search icons, and the About and release-notes icons, draw in the accent color at 0.65 opacity, without desaturation. lgse/strata#1724 (unverified)
- The active page's navigation icon draws at full opacity. lgse/strata#1724 (unverified)
- Strata's stylesheet reads the nine tokens as `@strata_bg`, `@strata_surface`, `@strata_text`, `@strata_accent`, `@strata_danger`, `@strata_muted`, `@strata_highlight`, `@strata_border`, and `@strata_dim_text`. lgse/strata#1412
- User CSS that redefines the former `@theme_*` names no longer changes Strata's colors. lgse/strata#1412
- A rule in `~/.config/gtk-4.0/gtk.css` changes no property of Strata's widgets. Examples are `label { color: red }`, `button { min-width: 60px }`, and `* { outline: 3px solid red }`. lgse/strata#1680, lgse/strata#1682
- The user `gtk.css` stays without effect after switching between a light and a dark Strata theme. lgse/strata#1682
- A desktop GTK theme chosen through the settings portal or `settings.ini` does not style Strata; `gtk-theme-name` reads `StrataEmpty` once Strata starts. lgse/strata#1680, lgse/strata#1773
- A user theme folder named `StrataEmpty`, such as `~/.local/share/themes/StrataEmpty/gtk-4.0/gtk.css`, does not style Strata. lgse/strata#1773
- Launching with `GTK_THEME` set, such as `GTK_THEME=Adwaita:dark`, restarts Strata without that variable, as a browser or as the portal chooser. lgse/strata#1680
- GTK's high-contrast variant is never used, whatever the desktop's contrast setting. lgse/strata#1680
- GTK's built-in dark variant applies when the Strata theme's background (299R + 587G + 114B) ÷ 1000 is below 128 or unparseable. lgse/strata#1680, lgse/strata#1682 (unverified)
- Otherwise the light variant applies. The desktop color scheme changes the variant only through Follow system light/dark mode, which picks the Strata theme. lgse/strata#1680, lgse/strata#1682, lgse/strata#2094
- Element glow, on by default, adds accent glow to dialogs, menus, theme cards, and animated feedback. lgse/strata#920
- Turning Element glow off removes that glow in every window at once, keeps focus outlines and depth shadows, and persists across restart. lgse/strata#920
- With Element glow off, the path completion and folder peek popovers draw no shadow, so no white halo shows on light themes. With it on, each shows only the accent glow. lgse/strata#1891
- The 10xer footer's candidates popover draws the same shadow as the path completion popover, with Element glow on or off. lgse/strata#1891 (unverified)
- Interface renderer offers GTK default and Cairo; choosing a value other than the startup one shows Restart now. lgse/strata#1218
- After restart, Cairo renders the interface; an explicit `GSK_RENDERER` environment variable overrides the saved choice. lgse/strata#1218
- On GTK 4.16 or later, Strata sets `gtk-font-rendering` to manual for its own process at startup; the desktop's setting is unchanged. lgse/strata#1601
- Under GL or Vulkan at text size 10, `text-scaling-factor` 1.1818, and a 1.25× monitor, `T`, `E`, and `I` keep their top pixel row. "Trash" does not read "Irash". lgse/strata#1600, lgse/strata#1601
- Manual font rendering follows the desktop's antialiasing and hint style. lgse/strata#1601
- On GTK older than 4.16, Strata skips the font rendering pin. lgse/strata#1601
- With Reduce motion on, sidebar, column, and preview animations do not play. lgse/strata#458
- With Reduce motion on, Strata holds GTK's `gtk-enable-animations` off in every window. lgse/strata#2116
- With Reduce motion on, hover and press fades, column entry, toast slides, trash effects, and Settings page crossfades change state immediately. lgse/strata#2115, lgse/strata#2116
- With Reduce motion on, stack and revealer transitions and animated scrolling do not play. lgse/strata#2116
- With Reduce motion on, a spinner, such as during a long folder load, draws as a static icon. lgse/strata#2116
- Turning Reduce motion off restores the desktop's `gtk-enable-animations` value in every window without a restart. lgse/strata#2116
- With `reduce_motion = true` saved, toolkit animations are off from the first window. lgse/strata#2116 (unverified)
- With Reduce motion already off, saving it off again leaves a `gtk-enable-animations` value set in the GTK Inspector unchanged. lgse/strata#2116 (unverified)
- Strata's stylesheet has no `prefers-reduced-motion` rule, so that desktop media preference does not shorten CSS transitions. lgse/strata#458
- With GTK's `gtk-enable-animations` set to false, the same animations do not play even when Reduce motion is off. lgse/strata#458 (unverified)

### User stylesheet

- With `~/.config/strata/style.css` present at startup, its rules apply in every window and override Strata's own rules and the active theme. lgse/strata#1758
- The file follows `$XDG_CONFIG_HOME`, so with `XDG_CONFIG_HOME=/tmp/cfg` it is read from `/tmp/cfg/strata/style.css`. lgse/strata#1758 (unverified)
- Rules in the file may use the active theme's `@strata_*` colors; switching themes keeps the override and updates those colors. lgse/strata#1758
- Creating, editing, or deleting the file while Strata runs re-applies it in every open window without a restart. lgse/strata#1758
- Changes to the file less than 75 ms apart trigger one reload, 75 ms after the last. lgse/strata#1758 (unverified)
- Deleting the file, or making it unreadable, restores Strata's default appearance; an unreadable file logs "cannot read user stylesheet". lgse/strata#1758
- A rule GTK cannot parse, such as `label { color: nope; }`, is skipped with an "invalid rule in user stylesheet" warning. Valid rules in the same file still apply. lgse/strata#1758
- Without the file, Strata's appearance is unchanged. lgse/strata#1758
- Corner roundness does not scale radii set in the user stylesheet. lgse/strata#1758 (unverified)

### Uncomposited displays

- On an uncomposited display, such as bare Xvfb, context menus, popovers, and tooltips draw square corners and no shadow. lgse/strata#1912
- On that display, a context menu shows no black frame or black corner tips around it. lgse/strata#1912
- On a composited display, popovers, menus, and tooltips keep their shadows and corner radii. lgse/strata#1912 (unverified)
- Starting or stopping a compositing manager while Strata runs squares or restores popup corners and shadows without a restart. lgse/strata#1912
- Without a compositor, a `popover contents { border-radius: 12px; box-shadow: 0 0 8px black; }` rule in `style.css` still applies. lgse/strata#1912
- Without a compositor, Corner roundness leaves popover, menu, and tooltip corners square at every value, 200 included. lgse/strata#1912
- Without a compositor, the folder peek card keeps its shadow and rounded corners. lgse/strata#1912

### Frame density

- Frame N above 0 adds N px top and bottom padding to the browser header, tab strip, Icons and List pane header, and preview header. lgse/strata#1776
- Frame N above 0 adds N px top and bottom padding to sidebar rows. lgse/strata#1776
- Frame N above 0 gives Miller column headers N px top and N+2 px bottom padding. lgse/strata#1776
- Frame N above 0 adds an N px left margin to action buttons in the browser header, tab strip, Miller column headers, pane header, and preview header. lgse/strata#1776
- Frame N above 0 adds an N px left margin to List navigation buttons. lgse/strata#1776
- The sidebar toggle stays aligned with the sidebar icons at every Frame value. lgse/strata#1776 (unverified)
- Frame 0, Compact, adds no style, leaving the bars as before the setting existed. lgse/strata#1776

## Design

[docs/themes.md](https://github.com/lgse/strata/blob/73b3258ff9da7fd5f8b279e442e4fbf576850deb/docs/themes.md) carries the token model, custom file format, Base16 mapping, and Omarchy integration. Its Live updates section covers re-reading custom files and symlink targets on change, with a matugen template. Its User stylesheet section covers `style.css`, and its isolation list covers the uncomposited popup fallback. [docs/preferences.md](https://github.com/lgse/strata/blob/c94eeb0020fa1154e11c741888f1b56d92ce70d6/docs/preferences.md) covers File icon colors, the interface renderer, and the font rendering pin.

- Every color comes from nine semantic tokens: background, surface, text, accent, danger, muted, highlight, border, and dim text. Bundled themes are the fallback on any Linux desktop.
- lgse/strata#82 weighed a curated catalog, Base16 file import, terminal theme import, and a downloadable catalog. lgse/strata#96 chose an offline curated catalog of Tinted Theming Base16 palettes, recording upstream revision and MIT attribution.
- Base16 slots map `base00` background, `base01` surface, `base05` text, `base0D` accent, `base08` danger, `base02` muted and highlight, `base03` border, `base04` dim text (lgse/strata#96).
- Syntax palettes map `base0E` keywords, `base0B` strings, `base09` constants, `base0A` types, and `base0C` preprocessor. Catppuccin and Tokyo Night use the pinned `catppuccin-mocha` and `tokyo-night-dark` palettes. Azure Glow and Omarchy Light use curated palettes (lgse/strata#762, lgse/strata#1104).
- Colors are parsed through `gdk::RGBA`, so hex, short hex, `rgb()`, and names all work. Hand-rolled hex parsing had misfiled light themes and dropped syntax colors (lgse/strata#655, lgse/strata#742).
- GDK also accepts 9- and 12-digit hex, which GTK CSS and SVG strokes reject. Custom and Omarchy colors are canonicalized on load, in memory only, so dotfiles are never rewritten (lgse/strata#1429, lgse/strata#1554).
- Base16 `base05` maps to text unchanged, except a few catalog entries whose foreground overrides are commented in place for readability. The owner chose the Material Lighter and Material Vivid values and left other weak pairs to lgse/strata#1566 (lgse/strata#1459, lgse/strata#1570).
- Dim text is lifted at load rather than overridden in the catalog. It takes the same floors as body text, and the lift stops at the first passing step so it stays dimmer than text. The lift reuses the Omarchy readability helper (lgse/strata#1711, lgse/strata#1724).
- Settings icons lost their desaturation because their fixed gray differed from the text's and looked the same in every theme (lgse/strata#1711, lgse/strata#1724).
- A name without ASCII letters or digits takes the fallback id `custom-theme`. A Unicode slug would change existing ids and give non-ASCII file names; transliteration adds a dependency (lgse/strata#1458, lgse/strata#1570).
- The `@strata_*` namespace hardens against name collisions; the trigger reported in lgse/strata#1096 was not reproduced (lgse/strata#1412).
- Strata no longer leaves user CSS at GTK's higher user priority, as lgse/strata#1412 did. Desktop themes changed padding, row heights, and spacing, and user `gtk.css` could recolor or resize widgets. Documenting that user stylesheets win was rejected (lgse/strata#1679, lgse/strata#1680).
- An opt-in `~/.config/strata/style.css` restores layout overrides beyond the nine tokens, which `gtk.css` could no longer reach. Unlike `gtk.css`, it exists only when the user creates it, so default isolation stays intact (lgse/strata#1710, lgse/strata#1758).
- The user stylesheet loads above the token provider and the uncomposited fallback, so its rules win over every Strata stylesheet. A missing or unreadable file clears it, and its watch debounces 75 ms, as custom themes do (lgse/strata#1758, lgse/strata#1912).
- Without an X11 compositing manager, a popup's transparent shadow and corner pixels render black, so the fallback removes them (lgse/strata#1911, lgse/strata#1912).
- The fallback is its own CSS provider, loaded or emptied from the display's `composited` property and its change notification, not a static rule (lgse/strata#1912).
- It sits one priority above the token provider, so it overrides Strata's scaled radii and token rules. It sits one below the user stylesheet, so a user rule can override it (lgse/strata#1912).
- It selects only popup surfaces: `tooltip`, `popover`, and `popover contents`. The folder peek card is an in-window revealer that renders fine uncomposited, so squaring it was dropped as a regression (lgse/strata#1912).
- A Floating sidebar toggle in Settings and patching Strata's stylesheet before each build were the alternatives in lgse/strata#1710. Class names are not a stable interface and may change between releases (docs/themes.md).
- GTK's theme setting and regular contrast are set as application values, which outrank the settings portal and `settings.ini`. They are set even when they match, because only application values survive later portal updates (lgse/strata#1680).
- The pinned theme is `StrataEmpty`, an empty stylesheet bundled as `gtk.css` and `gtk-dark.css` resources. `Default` is still restated above the reset (lgse/strata#1697, lgse/strata#1773).
- GTK matches selectors for every style provider, even one fully overridden. A full `Default` below the reset cost matching with no effect; dropping it cut Columns arrow-key cost by 6.0% (lgse/strata#1697, lgse/strata#1773).
- GTK falls back to `Default` for an unknown theme name, so a test checks the bundled resources exist. GTK reads registered resources before user theme folders (lgse/strata#1773).
- lgse/strata#1697 rejected a property list in place of `all: unset`, a short hand-picked reset, dropping isolation, and redirecting `XDG_CONFIG_HOME`. The last moves settings and leaks into launched apps.
- `GTK_THEME` bypasses GTK's settings, so startup re-execs without it, through the same path as the Cairo renderer. Editing the environment after threads start was avoided (lgse/strata#1680).
- Stylesheets above user priority win only for properties they set. A reset provider unsets every property just above user priority; the built-in theme, Strata's stylesheet, and its tokens follow in rising priority (lgse/strata#1681, lgse/strata#1682).
- Generated density CSS has its own provider between Strata's stylesheet and the tokens. It reloads only when a density changes, so dragging a density slider never re-applies the theme (lgse/strata#1776).
- The source-preview style scheme is built in memory as a one-file resource, and the style manager searches only that resource folder. Saving it to the cache and rescanning listed the user's folders on the UI thread (lgse/strata#1729).
- Language lookups keep GtkSourceView's bundled and system folders and drop those under the user's data and home folders. The first preview had listed them on the UI thread (lgse/strata#1729).
- Tokyo Night became the default at the maintainer's request; Azure Glow stayed the missing-theme fallback (lgse/strata#541, lgse/strata#542).
- The editor preview is process-wide: one style provider serves every window. The manager stores the preview tokens, so appearance refreshes re-apply the preview rather than the saved theme (lgse/strata#1457, lgse/strata#1533).
- Every Settings close route, and the layer unrealizing, runs a hook that discards the preview. A closed window never runs `hide` (lgse/strata#1457, lgse/strata#1533).
- Each preview carries a generation number, so an editor cancels only the preview it started, never a newer one from another window (lgse/strata#1533).
- Custom files are re-read on change so theme generators such as matugen work without a restart. lgse/strata#1619 rejected restarting, which loses session state, and re-saving, which is manual and easy to forget. Re-reading on window focus was heavier and still delayed; a built-in matugen integration was too opinionated (lgse/strata#1619). lgse/strata#1868 offered a matugen template as docs or a bundled example. It shipped as docs only (lgse/strata#1892).
- The directory watch uses a 75 ms debounce, the pattern of the Omarchy state watcher (lgse/strata#1620).
- A write through a symlink fires no event on the themes directory, only on the target's. Strata also watches each link target's directory, feeding the same debounced re-read (lgse/strata#1886, lgse/strata#1887).
- A dangling link resolves through its canonical parent folder, so that folder stays watched until the file appears. Resolving with `canonicalize` alone dropped such links, so themes linked before the generator first wrote them never reloaded (lgse/strata#1887).
- A refresh keeps the selected theme's last valid entry while its file is unreadable. Dropping it would leave the saved selection pointing at no theme, so appearance changes such as text size would stop applying (lgse/strata#1620).
- Theme files may be dotfile symlinks. A file that failed to load may be a broken dotfile the user still wants, so saving never replaces an existing file (lgse/strata#1455, lgse/strata#1544).
- Glow got its own switch because changing themes could not tone down dialog glow (lgse/strata#919).
- The path completion and folder peek popovers had a second shadow in `@strata_bg`, which the glow switch never controlled. They now match the breadcrumb popover's glow-only shadow (lgse/strata#1883, lgse/strata#1891).
- GTK's GL and Vulkan renderers lose a top glyph pixel at some scales (GTK issue 8395). Cairo avoids it but costs CPU and is inherited by launched apps, so it stays opt-in (lgse/strata#1216, lgse/strata#1218). The manual font rendering pin fixes it on GTK 4.16 and later (lgse/strata#1601).
- GTK's automatic font rendering hints glyphs slightly but not their metrics. GSK sizes GPU atlas slots from the unhinted extents, so the hinted top row lands in padding the quad never samples. Cairo draws glyphs directly (lgse/strata#1600, lgse/strata#1601).
- Manual mode hints metrics too, so the extents match the raster. Application-set GTK settings outrank the settings portal, which on Wayland overrides `settings.ini` (lgse/strata#1310, lgse/strata#1600, lgse/strata#1601).
- lgse/strata#1310 proposed this pin and was closed as not fixable in Strata; lgse/strata#1601 reverses that. The property is looked up by name to keep the GTK 4.12 floor (lgse/strata#1601).
- The `@media (prefers-reduced-motion)` rule was removed because GTK before 4.20 rejects `@media`. Reduced motion now flows through Strata's setting, not a CSS media query (lgse/strata#436, lgse/strata#458).
- Stylesheet transitions and GTK widget animations follow the toolkit setting, not Strata's helpers, so Reduce motion holds `gtk-enable-animations` off. Clearing resets the property to the desktop's value; preferences can load before GTK, so the theme re-applies it once a display exists (lgse/strata#2115, lgse/strata#2116).

## History

| Date | PR | Type | Change |
| --- | --- | --- | --- |
| 2026-11-12 | lgse/strata#2116 | fix | Held GTK's `gtk-enable-animations` off under Reduce motion so stylesheet and toolkit animations stop too. |
| 2026-11-03 | lgse/strata#2045 | fix | Read the desktop text-scaling factor from the settings portal in D-Bus-activated Strata, where `no-portals` left `gtk-xft-dpi` at 96 DPI and dropped the desktop factor. |
| 2026-11-02 | lgse/strata#2030 | fix | Named each theme editor color cell once after its field, and gave `.tbz`, `.tbz2`, `.txz`, and `.tzst` the archive icon. |
| 2026-10-29 | lgse/strata#1909 | fix | Watched the resolved Omarchy theme folder and rebound it after a symlink switch, so `colors.toml` edits stay live without a restart. |
| 2026-10-28 | lgse/strata#1912 | fix | Dropped popover, menu, and tooltip shadows and corner radii on displays without a compositor, where their transparent pixels render black. |
| 2026-10-25 | lgse/strata#1891 | fix | Dropped the background-colored second shadow from the path completion and folder peek popovers, a white halo on light themes. |
| 2026-10-25 | lgse/strata#1892 | docs | Documented a matugen template, its config entry, and the Material color mapping so wallpaper-following themes need no hand mapping. |
| 2026-10-25 | lgse/strata#1887 | fix | Watched the directories of symlinked theme targets so dotfiles-linked custom themes live-reload. |
| 2026-10-22 | lgse/strata#1816 | feat | Mapped Omarchy's own surface keys instead of `color8`, and replaced the variants with Lighter, Darker, and Contrast, remembered per theme. |
| 2026-10-20 | lgse/strata#1773 | perf | Pinned GTK's theme to an empty bundled theme. GTK no longer matches widgets against a hidden `Default` copy. |
| 2026-10-18 | lgse/strata#1758 | feat | Loaded an optional `~/.config/strata/style.css` above Strata's stylesheets, re-read live, so users can restyle layout beyond the color tokens. |
| 2026-10-17 | lgse/strata#1724 | fix | Lifted bundled themes' dim text to the body-text contrast floors and stopped desaturating Settings icons, so secondary text no longer reads as disabled. |
| 2026-10-15 | lgse/strata#1651 | feat | Added the Show thumbnails switch to the File icons group and to Settings search. |
| 2026-10-15 | lgse/strata#1682 | fix | Unset every property above GTK's user priority and restated the built-in theme, completing lgse/strata#1680's isolation, so a desktop `gtk.css` cannot restyle any widget property. |
| 2026-10-14 | lgse/strata#1620 | feat | Re-applied the selected custom theme when its file changes on disk, so theme generators work without a restart. |
| 2026-10-13 | lgse/strata#1601 | fix | Pinned GTK font rendering to manual so GL and Vulkan keep glyph top rows, and regenerated screenshot baselines. |
| 2026-10-11 | lgse/strata#1570 | fix | Saved names without ASCII letters or digits as `custom-theme.toml`, raised Material text contrast, and themed the color chooser. |
| 2026-10-10 | lgse/strata#1554 | fix | Loaded custom and Omarchy colors as CSS hex so GTK-only forms no longer blank icons and styling. |
| 2026-10-10 | lgse/strata#1544 | fix | Saved custom themes under a free file name so an existing theme file is never overwritten. |
| 2026-10-09 | lgse/strata#1533 | fix | Discarded unsaved editor previews on every Settings close route and kept them through appearance refreshes. |
| 2026-10-05 | lgse/strata#1412 | fix | Renamed CSS color tokens to `@strata_*` to avoid collisions with other stylesheets. |
| 2026-09-24 | lgse/strata#1218 | fix | Added an opt-in Cairo interface renderer for GTK glyph artifacts, applied on restart. |
| 2026-09-18 | lgse/strata#762 | feat | Gave every bundled theme a syntax palette and added five syntax pickers to the editor. |
| 2026-09-13 | lgse/strata#920 | feat | Added an Element glow switch so accent glow can be turned off. |
| 2026-09-10 | lgse/strata#742 | fix | Parsed colors in every GTK format so editor themes filter and highlight correctly. |
| 2026-09-08 | lgse/strata#582 | fix | Matched the radii of editor swatches, their overlays, and their buttons. |
| 2026-09-07 | lgse/strata#542 | feat | Made Tokyo Night the default theme on fresh installs. |
| 2026-09-06 | lgse/strata#458 | fix | Removed the reduced-motion `@media` rule that GTK before 4.20 rejects. |
| 2026-09-01 | lgse/strata#96 | feat | Added a catalog of 95 bundled themes with search and Light/Dark filtering. |

## Known gaps

- Theme cards show the selected theme only with a check icon and expose no checked state to assistive technology. lgse/strata#1544
- Text is below 4.5:1 on highlight in 34 bundled themes and on the selected-row fill in 19. lgse/strata#1566
- For a custom theme file, only the final file in a link chain has its folder watched. Repointing an intermediate directory link it passes through, such as `~/.config/omarchy/current/theme`, does not reload the theme. lgse/strata#1887

---
nodes: [browser/search, browser/search/filter, browser/search/exclusions]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Find files

Press Ctrl+F to narrow the folder you are looking at. Press Ctrl+K to search
Home and every mounted local drive, from any folder.

## Filter the current folder

<!-- node: browser/search/filter, Opening and closing -->
<!-- node: browser/search/filter, Matching -->
<!-- node: browser/search/filter, Scope -->
<!-- node: browser/search/filter, Results -->

1. Open a folder and press Ctrl+F, or click the funnel button in the pane.
2. Type part of a name, such as `invoice`.
3. Press Enter to open the outlined top result, or Down to pick one and Enter.
4. Type `/` when the top result is a folder to enter it and keep filtering.
   Press Escape to restore the full listing.

You can skip Ctrl+F: with **Type to search** on (the default), start typing in
a file view to filter, or press `/` for an empty filter.

The filter searches the current folder and its subfolders (showing relative
paths below names), matching names case-insensitively:

| Query | Finds |
| --- | --- |
| `invoice` | Any name containing `invoice`. |
| `trahs` | `strata-trash.svg`. Queries of 4 or more letters and digits forgive one typo. |
| `duck txt` | Names containing both words, in any order, such as `ducks_in_the_pool.txt`. |
| `*.pdf` | Names ending in `.pdf`. |
| `IMG*.MOV` | Names starting with `IMG` and ending in `.MOV`. |

`*` is the only wildcard; `?` and `[]` match themselves.

Results act like normal items: drag, copy, or right-click them. Space previews
the selected file, and one click opens a folder result.

## Search everywhere

<!-- node: browser/search, Opening and scope -->
<!-- node: browser/search, Matching and results -->
<!-- node: browser/search, Keyboard and activation -->

1. Press Ctrl+K, or click the search button in the header.
2. Type a name, path fragment, or multiple words, such as `duck txt`.
3. Press Up and Down to pick a result, then Enter or click to open it.

Space-separated words match in any order across names and paths, forgiving one
typo per word of four or more letters or digits (`duck txt` ranks
`duck txt notes.md` above `ducks_in_the_pool.txt`). Single words and fallback
hits match fuzzily in character order (`cat-01` ranks `cat-01-photo.jpg` above
`bucket-cat/file-01-noise.jpg`).

- Opening a folder goes into that folder.
- Opening a file shows it selected in its folder, with quick preview open.
- Alt+Enter, or right-click → **Open containing folder**, opens the result's
  parent folder with the result selected.

Press Escape, or Ctrl+K again, to close search.

Search indexes Home and every mounted local drive, but skips:

- hidden files and folders, unless hidden files are shown (Ctrl+H);
- generated trees such as `node_modules/`, `target/`, `.venv/`, `.cache/`,
  `__pycache__/`, and `go/pkg/mod/`;
- anything a `.gitignore` or `.ignore` file excludes;
- folders you exclude yourself.

## Choose what search skips

<!-- node: browser/search/exclusions, Editing -->
<!-- node: browser/search/exclusions, Validation -->
<!-- node: browser/search/exclusions, Effect on search -->

Keep a large or private folder out of Ctrl+K results:

1. Press Ctrl+, to open Settings, and choose **General**.
2. Under **SEARCH & FILTERING**, find **Global search exclusions**.
3. Type a rule, or click **Browse…** to pick a folder.
4. Press Enter or click **Add**.

A rule is a folder name or a directory path:

| Rule | Skips |
| --- | --- |
| `build` | Every folder named `build`, in any case, and everything inside it. |
| `~/LargeData` | That one folder and everything below it. |

A rule containing `/` is a path and must start with `/` or `~/`, so
`project/build` is refused. A folder name is matched literally, with no
wildcards. Changes apply the next time you open Ctrl+K. To delete a rule,
click the remove button beside it.

## Good to know

<!-- node: browser/search, Opening and scope -->
<!-- node: browser/search, Matching and results -->
<!-- node: browser/search/filter, Scope -->
<!-- node: browser/search, Search limits -->
<!-- node: browser/search/exclusions, Effect on search -->

- Exclusions apply to Ctrl+K only. The Ctrl+F filter still finds files inside
  excluded folders.
- Ctrl+K does not search remote shares. Inside a share, Ctrl+F narrows the
  loaded listing without searching subfolders.
- Ctrl+K shows at most 100 results. By default, indexing stops after 10 s or 200,000
  entries and shows **Partial results**. Raise **Search time limit** and
  **Search entry limit** in **Settings → General**, or exclude big folders.
- In **Settings → General**, turn off **Include subfolders** to filter only
  the current folder, or turn on **Open search results directly** to launch
  files from Ctrl+K instead of previewing them.
- In [10xer mode](10xer.md), press `f` to filter and `s` to search
  subfolders instead of Ctrl+F.

**Full detail:** the [Keyboard navigation reference](../reference/keyboard-navigation.md#filename-patterns-while-filtering)
covers filter patterns, filter focus, and Ctrl+K keys.

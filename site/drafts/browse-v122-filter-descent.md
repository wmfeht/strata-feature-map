---
proposed: {page: reference/keyboard-navigation.md, section: Filename patterns while filtering}
nodes: [integration/10xer-mode/search/filter-descent]
reason: Typing / inside the Ctrl+F filter field or 10xer f prompt to enter the matching folder and keep filtering shipped in v1.2.2 as integration/10xer-mode/search/filter-descent, which is not yet in pagemap.yaml. Add integration/10xer-mode/search/filter-descent to pagemap.yaml and merge these full matching, IME, and pending-result rules.
release: v1.2.2
---

### Descending into folders with `/` while filtering

With the **Ctrl+F** filter field or the 10xer `f` prompt focused (in Columns, Icons,
List, and the file chooser, with **Include subfolders** on or off, including in-place
filtering on remote shares), typing `/` enters the matching folder, clears the query,
and keeps the filter open and focused in the new folder so sequences like `doc/proj/`
walk down multiple levels:

- **Target folder:** in the **Ctrl+F** field, `/` always enters the first displayed
  result when it is a folder, even after **Up** or **Down**. In the 10xer `f` prompt,
  `/` enters the highlighted result once **Up** or **Down** has moved the cursor since
  the last edit (and returns to the first result after any edit or reopen). In the
  file chooser, `/` enters the folder without accepting the request (one **Escape**
  closes the filter; a second cancels the chooser). With 10xer mode on, `/` in the
  `s`, `/`, `?`, or Ctrl+F fields stays literal text.
- **No-op cases:** with an empty or whitespace-only query, no matches, or a file as
  the target result, `/` leaves the folder, query, and focus unchanged and is not
  typed.
- **Typing and input methods:** typing `/` over a selected query (such as after
  **Ctrl+A**) or in overwrite mode still enters the folder without erasing the query;
  layouts that type `/` with Shift (such as German Shift+7) work too. Input methods
  whose syllables start with `/` (such as Zhuyin, Array30, or Boshiamy) still compose
  normally — only a lone committed `/` (or pasting a lone `/`) enters a folder, while
  pasting longer text such as `/Projects` types it as query text.
- **Pending results:** if results are still loading or indexing when `/` is typed, it
  waits for the first match (or for a folder to become first in a listing still
  loading) and enters it automatically; editing the query, pressing **Escape**,
  moving focus away, or navigating elsewhere cancels the wait.

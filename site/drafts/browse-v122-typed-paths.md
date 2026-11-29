---
proposed: {page: reference/keyboard-navigation.md, section: Creating files and folders}
nodes: [operations/rename/typed-paths]
reason: Local create and rename with relative paths containing / shipped in v1.2.2 as operations/rename/typed-paths, which is not yet in pagemap.yaml. The summary rules are updated in "Creating files and folders"; add operations/rename/typed-paths to pagemap.yaml and merge the full path, trailing-slash, error, and undo rules below.
release: v1.2.2
---

### Creating and renaming with relative paths

In a local folder, typing a name containing `/` when creating a new item or renaming
an existing one treats the input as a relative path:

- **Creating parent folders and moving:** naming a new file `notes/today.txt` or
  renaming an existing file to `notes/todo.txt` creates missing parent folders (reusing
  existing real folders without overwriting anything) and moves the item there.
  `../todo.txt` moves the item up one level; `.` and `..` resolve textually without
  reading the filesystem (`notes/../todo.txt` or `../work/todo.txt` from `work` is a
  plain rename to `todo.txt`).
- **Trailing slash (`/`):** naming a new file `docs/`, `new file/`, or `a/b/` turns it
  into empty folders (`docs`, `new file`, `a/b`), as does naming a new folder `a/b/`.
  Renaming an existing folder to `docs/` simply renames it to `docs`. Renaming an
  existing file with a trailing `/` is refused (**An existing file can’t become a
  folder**), and a new file that is no longer empty cannot become a folder (`<name>
  changed while the operation was in progress`). **New Folder with Selection** accepts
  a single name only and still refuses `/`.
- **Validation and failures:** empty segments (`a//b`, `/abs`, `a/ /b`) show **Enter a
  name**; `..`, `../`, `a/..`, and `./` show **That name is reserved**; climbing past
  `/` reports **Invalid move destination**; crossing filesystems reports **The
  destination is on a different file system**; a file or symlink where a parent folder
  is needed stops the move (`“todo.txt” is not a folder`); and an existing item at the
  destination is never overwritten. Any failed step cleans up empty folders it created
  and leaves the item under its original name.
- **Selection and undo:** the outermost item created or moved in the original folder is
  selected (or the moved item in the parent column after `../notes.txt` in Columns),
  and moving a folder closes any open child columns. **Ctrl+Z** after naming a new item
  with a path moves the outermost newly created folder (or the item itself if all
  folders existed) to Trash; **Ctrl+Z** after renaming into new folders moves the item
  back and moves the created folder to Trash with no redo, whereas **Ctrl+Z** after
  renaming into existing folders moves the item back and **Ctrl+Shift+Z** redoes it.

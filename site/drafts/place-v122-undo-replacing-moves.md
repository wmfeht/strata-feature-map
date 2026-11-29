---
proposed: {page: new}
nodes: [operations/undo/replacing-moves]
reason: Restoring Trash-staged originals when undoing a move answered with Replace (and conflict prompting on Redo) shipped in v1.2.2 and has no reference page. Promote into an Everyday operations reference page (and summarize in guide/operations.md under "Undo a mistake") after adding operations/undo/replacing-moves to site/pagemap.yaml and dropping it from site/unguided.yaml.
release: v1.2.2
---

## Undoing a replacing move

When you move files or folders onto existing names and answer **Replace**,
Strata sends the replaced originals to Trash and records their Trash identities
with the move entry:

- **Undo (`Ctrl+Z`):** moves the item back to its source folder and restores the
  replaced original from Trash to the vacated path, for both files and folders.
  For cross-volume moves, originals are restored once the move-back batches have
  flushed.
- **Missing originals:** if a replaced original is no longer in Trash, the moved
  item still moves back and Strata reports **One or more recently trashed items
  are no longer available**. The undo entry is consumed, so the next `Ctrl+Z`
  undoes the previous operation in history.
- **Path already occupied:** if another item has appeared at the vacated path
  before the restore runs, that item is kept, the replaced original stays in
  Trash, and the failure is reported.
- **Cancellation and partial failure:** cancelling an undo restores originals
  only for items already moved back; failed or unattempted items leave their
  originals in Trash.
- **Non-local destinations:** undoing a replacing move on a non-local
  destination (which stages no original in Trash) only moves the item back.
- **Redo (`Ctrl+Shift+Z`):** redoing an undone replacing move asks before
  replacing the restored original. After answering **Replace**, the next
  `Ctrl+Z` restores that original from Trash again. Likewise, if undoing a move
  replaced an item at the original location, `Ctrl+Shift+Z` moves the item
  forward and restores the item that undo had replaced.

---
proposed: {page: new}
nodes: [browser/navigation/administrator-access]
reason: Opening unreadable local folders as administrator (admin://, lock badges, polkit authentication, Open as Administrator buttons, and Administrator breadcrumbs) shipped in v1.2.2 and has no section on any page. Promote to a new section on a navigation/remote reference page or a dedicated reference section after adding browser/navigation/administrator-access to pagemap.yaml.
release: v1.2.2
---

## Opening unreadable folders as administrator

Local folders that your account cannot read or enter (checked with `access(2)`, so
folders readable through an ACL are not marked) — and symbolic links to them — show a
lock icon and are described to screen readers as **Folder that requires administrator
access** or **Folder link that requires administrator access**.

Where GIO supports the `admin` backend:

- **Opening a locked folder** by its view click (one click in Columns by default),
  **Enter**, **Right**, or **Open** in the context menu prompts for polkit
  authentication while keeping the current folder open, then switches the tab to its
  `admin://` location (percent-escaping spaces, `%`, and non-UTF-8 bytes) once the
  first read succeeds. Moving the selection onto a locked folder with arrow keys never
  triggers a prompt.
- **Typed paths and error views:** typing `admin:///path` in **Ctrl+L** opens that
  folder as administrator. Reaching an unreadable local folder through a typed path,
  sidebar place, bookmark, pin, or command-line argument offers **Open as
  Administrator** (in the error dialog, focused with **Close** as cancel, or above
  **Retry** in Columns, List, and Icons error overlays). Where GIO lacks `admin`, no
  **Open as Administrator** button is offered (and the portal file chooser and folder
  peek never offer it).
- **Cancelled prompts:** cancelling or refusing the polkit prompt — or a mount that
  fails with permission denied — leaves the previous folder open without showing
  Strata's own username/password form.
- **While browsing as administrator:** breadcrumbs start with an **Administrator**
  crumb with a lock icon instead of `admin:`, a banner reads **Browsing as
  administrator. New items belong to root, and deleted items skip Trash.**, menus omit
  **Open With…** and replace **Move to Trash** with **Permanently delete**, **Delete**
  asks for permanent confirmation with **Trash isn't available when browsing as
  administrator.**, and `admin://` tabs are not restored across restarts.
- **Restrictions and requirements:** thumbnails are disabled in `admin://` folders,
  opening files in external applications is refused (preview in Strata or copy to a
  folder you own instead), copies and newly created items get no Undo entry (rename
  and move keep theirs), and Replace overwrites files in place without offering Merge,
  while folder replacement is refused (`Safe replacement is unavailable at this
  destination`). Opening folders as administrator requires GVfs's `admin`
  backend (`gvfsd-admin`) and a running session polkit authentication agent.

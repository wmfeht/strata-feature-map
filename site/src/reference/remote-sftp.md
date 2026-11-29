---
nodes: [remote/file-providers/network-locations, browser/navigation/location-bar, app/infrastructure]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# SFTP locations

Strata reaches `sftp://` locations through GIO/GVfs, the same URI-native path it
uses for every other remote scheme. This page covers what the client supports.

## Addresses

<!-- node: remote/file-providers/network-locations, SFTP -->
<!-- node: remote/file-providers/network-locations, Sidebar -->
<!-- node: browser/navigation/location-bar, Typed paths -->
<!-- node: browser/navigation/location-bar, Pasted paths -->
<!-- node: browser/navigation/location-bar, Editing -->
<!-- node: browser/navigation/location-bar, Breadcrumbs -->

Press Ctrl+L, type an address, and press Enter. Or right-click **Network** in
the sidebar, choose **Connect to server…**, type the address in **Server
address**, and click **Connect**. Clicking **Network** in the sidebar opens
`network:///`, showing hosts and shares discovered by GVfs with headings and
breadcrumbs labelled **Network**.

| Address | Meaning |
| --- | --- |
| `sftp://host/path` | Connect as the local user on port 22 |
| `sftp://user@host/path` | Connect as `user` |
| `sftp://user@host:2222/path` | Connect as `user` on port 2222 |

A password typed in the address, such as `sftp://alice:secret@host/path` or
`sftp://alice;password=secret@host/path`, is taken out of the address before
Strata connects. The location entry shows the sanitized address while it
connects and returns to the breadcrumbs once done. The password is used for
that one connection attempt and never saved. If it is rejected, the normal
sign-in dialog opens.

Submitting a typed remote URI drops any query (`?…`) or fragment (`#…`) while
keeping the user and port. To address a remote name containing a literal `?` or
`#`, type `%3F` or `%23`. Typed local paths keep `?` and `#`.

Accepted URI schemes are `file`, `smb`, `sftp`, `ftp`, `ftps`, `dav`, `davs`,
`admin`, `trash`, `network`, and `recent`. Schemes match regardless of case, so
`SFTP://host/path` works. Typing `network:`, `network://`, or `network:///`
opens the **Network** root; `trash:` and `trash://` open Trash; `recent:` and
`recent://` open Recent. With `://`, a virtual-root scheme followed by more
than three slashes total (such as `network:////`) or trailing text (such as
`network:///foo`) is parsed as an ordinary URI; trailing text without `://`
(such as `network:foo`) is rejected as a relative path.

SCP-style addresses such as `user@host:path` (including a local path with text
between `@` and `:` in the same segment, such as `/home/a@b:c`), and UNC paths
such as `\\host\share` or `//host/share`, are refused with "UNC paths
(`\\host\share`) and SCP-style addresses (user@host:path) aren't supported. Use
a URI instead, such as smb://host/share, sftp://host/path, ftp://host/path, or
dav://host/path."

A scheme Strata does not handle, such as `ssh://host` or `scp://host`, is
refused with "The ssh:// scheme isn't supported. Use an absolute local path or
one of: smb://, sftp://, ftp://, ftps://, dav://, davs://, admin://, or
recent:///." A refused address opens an **Unable to open location** dialog, and
the location bar returns to the current location. A folder load that ends while
the location entry is open and focused, as in a new tab, leaves the entry open
with its text.

### Location bar, pasted paths, and breadcrumbs

Press Ctrl+L—or click the current crumb, a separator, or empty breadcrumb
space—to replace the breadcrumbs with an entry holding the current path with
all text selected. The entry and its buttons have accessible names that reflect
their active shortcuts—by default "Location (Ctrl+L)", "Navigate (Enter)", and
"Cancel (Escape)" (or "Location", "Navigate", and "Cancel" when unbound). While
the entry has focus, Ctrl+1–Ctrl+3 reach the entry rather than switching view
mode, whereas Ctrl+K still opens global search. Enter or **Navigate** opens the location;
Escape or **Cancel** closes any suggestion popover and restores the folder the
breadcrumbs name without navigating. When an input method is composing in the
entry, Escape cancels only the composition and leaves the entry open.

For local paths, `~` and `~/` expand to the current user's home directory, with
leading and trailing spaces ignored; `~other-user/Documents` is rejected with
"Only ~ and ~/ paths are supported for the current user's home directory." A
relative path such as `Documents` is rejected with "Enter an absolute path.",
and empty input (`''`) with "Enter a location." Segments `.` and `..` resolve
as text without reading the filesystem (`..` stops at `/`), whereas URIs keep
`.` and `..` as typed.

Typing a path that names a file opens its parent folder (or selects it in place
if the parent is already open, refreshing when the file is new), enables hidden
files if the target is hidden, focuses the file, and opens Quick Preview on it
(or the preview drawer in the portal file chooser), even if Quick Preview was
previously dismissed. A typed folder path opens no preview while Quick Preview
is closed. Navigating elsewhere before the file is selected, a parent load
failure other than being unmounted, or a missing file (**Unable to select
file**) cancels the pending preview.

The location bar accepts pasted local paths formatted as one shell word:

- Backslash escapes (`~/My\ Documents/report\ \(1\).pdf`), single quotes
  (`'~/My Documents'`, `'/tmp/it'\''s here'`), double quotes (unescaping `\$`,
  `` \` ``, `\"`, `\\`, and `\` before a newline while leaving other
  backslashes intact), and ANSI-C `$'…'` quoting (decoding escapes including
  `\xHH` raw bytes for non-UTF-8 names, such as `/tmp/$'bad\xff.txt'`).
- Leading and trailing spaces inside quotes are trimmed, newlines inside quotes
  are preserved, and `~` expands after unquoting.
- Text that is not one shell word is treated literally: a backslash before a
  non-shell-escapable character (`/tmp/My\ Documents\notes`), an unquoted `$`,
  backtick, `&`, `;`, `<`, `>`, `(`, `)`, `|`, or space (`/tmp/report\ (1).txt`),
  a quote inside a name (`/srv/Mom's and Dad's`), or a `$'…'` escape decoding
  to a NUL byte.
- `file:///path/with%20spaces/file.txt` and `file://localhost/…` open the
  percent-decoded native path (case-insensitive scheme, raw bytes preserved).
  Another host (`file://otherhost/tmp`) is rejected with "A file:// URI must
  name a file on this computer. Use smb:// or sftp:// for another computer.",
  and `%2F` in a `file://` URI is rejected with "Enter a valid URI."
- A URI with another scheme strips only one pair of outer single or double
  quotes with no unescaping, so `'SMB://host/share'` opens `smb://host/share`,
  `'smb://alice:secret@host/share'` uses the password once, and
  `"https://example.com/files"` is refused as an unsupported scheme.

Breadcrumbs start at `~` for folders under home. Clicking an ancestor crumb
opens it and selects the folder you came from (unless Icons or List restores a
remembered position). Middle-clicking an ancestor crumb opens that folder in a
new active tab while keeping the current tab where it is; Ctrl+middle-click or
Shift+middle-click opens it in a new window. Middle-clicking the current crumb,
or any crumb in a file chooser, does nothing. Right-clicking the breadcrumb bar
opens an arrowless hierarchy menu below the bar at the click's x position,
listing the current folder (marked current) and its ancestors. In Columns with
a mirrored child folder, the breadcrumbs, Ctrl+L, Escape refill, and hierarchy
menu name the deepest column; switching to List or Icons names the active
folder. Parent crumbs accept file drops: dropping before 750 ms transfers
without navigating, while holding a drag over a crumb for 750 ms navigates
there with the drag held. Crumb labels middle-elide past 32 characters; deeper
paths scroll horizontally via the wheel or the hover scrollbar below the crumbs
with edge fades, and scroll to reveal the current crumb after navigation or
editing. The current crumb's **Copy path** button copies the plain path (not
shell-escaped, with a trailing `/` for folders, a `file://` URI for non-UTF-8
native paths, or the displayed URI for remote locations) and switches to a
check and **Path copied** for 2 seconds.

### Connect to server

<!-- node: remote/file-providers/network-locations -->

**Connect to server…** sits in the **Network** sidebar row's context menu, so
it opens only from a browser window. The **Connect to server** dialog, "Connect
to a share or remote server", has a focused **Server address** field, a **Pin
to sidebar** checkbox, and **Cancel** and **Connect**. Enter in the field
presses **Connect**.

While it connects, the field, the checkbox, and **Connect** are disabled, and a
"Connecting…" spinner runs through validation, mounting, and sign-in. A sign-in
prompt opens above the dialog; cancelling the sign-in prompt
returns the dialog to its editable state with no error. An address that cannot
be opened, such as `nonsense`, shows its error inline under the field, which is
marked as an error; editing the address clears it. A connection failure, such
as `sftp://nonexistent.invalid/share`, a refused connection, a timeout, or a
missing backend, also shows inline, after at least 1 s, and no second dialog
opens. **Cancel**, the close button, or Escape while connecting closes the
dialog and cancels the pending mount, so nothing opens afterwards. A click
outside the dialog does not close it while it connects or while the address is
not empty.

Without **Pin to sidebar**, a reachable address opens in the active pane once,
as typing it in the location bar does. With it ticked, the dialog closes once
the location opens and a row appears under **PINNED**, labelled with the
location's name; **Unpin** removes it. A failed connection adds no pin, and an
address already pinned adds no second one. Unmounting a pinned location keeps
its row, and clicking the row connects again.

### Browsing an SFTP location

<!-- node: remote/file-providers/network-locations, Mounting and sign-in -->
<!-- node: remote/file-providers/network-locations, Browsing -->
<!-- node: app/infrastructure, URI display -->
<!-- node: app/infrastructure, URI hosts -->
<!-- node: app/infrastructure, Listing -->

Opening an unmounted `sftp://` or other remote address mounts it first if
needed, then opens it; descending into an unmounted share from a column, or
activating a share under `smb://host/` in Columns, List, or Icons, does the
same. Entries keep their `sftp://`- or `smb://`-style URI; Strata never shows
the `/run/user/$UID/gvfs/…` FUSE path.

The location field and Properties show non-ASCII characters decoded, such as
`sftp://host/café`, when the whole path is valid UTF-8 and contains no `%2F`.
Spaces and other reserved characters stay percent-encoded, such as
`sftp://host/My%20Share`. Otherwise the whole path shows percent-encoded, such
as `sftp://host/share/%FF%20name`. Credential sanitizing keeps non-ASCII URI
hosts in their original spelling as given by GVfs (such as an MTP device name
like `mtp://OnePlus_%E4%B8%80%E5%8A%A0_Ace_5_Pro_9d231cfe/`) rather than
converting them to punycode (`xn--…`), with or without credentials in the URI.
A host containing a raw space (`smb://MY SERVER/share`) keeps the space, and a
URI whose user info contains a second `@` (`sftp://a@b@c/x`) takes the text
after the last `@` as the host (`sftp://a@c/x`).

Column headings, peek headings, breadcrumbs, and window titles show
percent-decoded names—including at mount roots such as `smb://host/My%20Share/`
(`My Share`) and server roots such as `smb://user@h%C3%B6st:445/` (`höst`, not
punycode)—and omit any query or fragment. Files whose names are not valid UTF-8
are still listed. An entry whose address Strata cannot convert is left out of
the listing.

A large folder fills in progressively. Loading finishes only after every row
read so far is shown. A load stops after 250,000 entries or 10 seconds. A
warning icon beside the folder's heading then marks a partial listing: "This
directory has more entries than could be loaded; showing a partial listing." A
folder you open by typing a non-ASCII address, such as `sftp://host/café x`,
still refreshes when an entry is created or deleted in it. If you leave a
folder before it finishes loading, its remaining rows never appear in the
folder you moved to or in columns that were closed. After F5 on a remote folder
whose cursor file was deleted on the server, the cursor moves to a neighbouring
row once the last batch is shown, and focus outside the pane stays put.
Breadcrumbs, history, column descent, and hover peek work as they do on local
folders. File type lookups read `standard::content-type` when the backend
provides it and fall back to `standard::fast-content-type` (as GVfs SMB
reports for `.md`, `.py`, and `.json`).

With **Settings → General → PERFORMANCE → Watch network folders** on, the
default, open SFTP folders are checked for changes made on the server, and
re-listed when a check finds one. Checks start every 3 s in a focused window
and every 15 s in a window shown without focus. In power-saver mode, focused
windows check every 12 s and unfocused windows stop checking. After 20
unchanged checks in a row the interval doubles, and after 40 it is four times
as long. Regaining focus checks at once. With the switch off, changes made on
the server show only after F5. You can copy a remote file, drag it out, or open
it in its default application.

A mounted SFTP share (like SMB, FTP, FTPS, WebDAV, DAVS, AFP, and NFS shares)
appears under **DEVICES** as a network row with **Properties** and
**Disconnect** (no eject button). Choosing **Disconnect** moves every window
and tab browsing inside the share to Home before unmounting it; if the unmount
fails or is cancelled and the share stays mounted, each window and tab returns
to where it was unless you moved it since.

## Authentication

<!-- node: remote/file-providers/network-locations, Mounting and sign-in -->
<!-- node: remote/file-providers/network-locations, SFTP -->

The SFTP backend decides which credentials it needs and asks Strata for them:

- **Password** — the backend requests a username and password. Strata shows
  **Authentication required** with only the fields the backend asked for, and a
  **Connect** button. Each field's accessible name is its visible label, such
  as "Username" or "Password". SMB's **Domain** field and **Connect as**
  (**Registered user** / **Anonymous**) choice do not appear on an SFTP prompt;
  on SMB prompts, choosing **Anonymous** disables the credential and **Password
  storage** fields. If the backend can save passwords, the dialog also offers
  **Password storage**: **Don't remember** (the default), **Until logout**, or
  **Forever**. Strata itself stores nothing; the backend and your keyring keep
  the password.
- **SSH key** — the agent or an unencrypted key answers without any prompt.
- **Encrypted key** — `ssh-add` can unlock it in your agent before connecting.
  If GVfs asks Strata for the key's passphrase, the dialog is titled
  **Passphrase required** and its field is labelled **Passphrase**. Not every
  GVfs/OpenSSH configuration sends a key-passphrase request to Strata.

Wrong credentials reopen the dialog with "Those credentials weren’t accepted.
Check … and try again." The message names only the fields the dialog shows,
such as "Check username, password and try again." or, on a key prompt, "Check
passphrase and try again." If the prompt has no fields to name, it says "That
attempt wasn’t accepted. Try again." **Cancel** or Escape returns to the
previous location with no error dialog and no history entry.

## Host keys

<!-- node: remote/file-providers/network-locations, SFTP -->

An unrecognized or changed host key opens **Verify server identity**. It shows
the backend's question and every choice the backend offers, and Strata never
answers it for you. The dialog warns: "Only continue after verifying the SSH
host key through a trusted source." and "If the server did not provide a
fingerprint, verify it outside Strata before continuing."

The backend may not supply a fingerprint (it can report `???`); verify the
server's SSH host key through a trusted channel before choosing to continue.
The rejecting choice, such as Cancel, comes first and has focus. Declining with
that choice, Escape, or the close button returns to the previous location with
no sign-in dialog and no error.

A changed key may indicate interception; verify it with the server
administrator before accepting. Depending on your GVfs and OpenSSH setup, a
changed key can instead fail at once with the host-key message under
[Failures](#failures). Verify the new fingerprint before you reconnect. Trust
questions from other schemes and from devices use GTK's native question dialog.

## Failures

<!-- node: remote/file-providers/network-locations, Failures -->
<!-- node: remote/file-providers/network-locations, SFTP -->
<!-- node: remote/file-providers/network-locations, Browsing -->
<!-- node: app/infrastructure, Listing -->
<!-- node: app/infrastructure, Log privacy -->
<!-- node: app/infrastructure, Log filters -->

Each failure has its own message. If the SFTP backend isn't installed, opening
an `sftp://` address shows **Unable to open location** with: "The sftp://
backend isn't installed. Install your distribution's GVfs sftp backend,
commonly packaged as gvfs or gvfs-backends, then try again." An `smb://`
address without its backend names `gvfs-smb` or `gvfs-backends`.

A failure while connecting shows it in an **Unable to connect** dialog:

| Failure | Message |
| --- | --- |
| Host not found | "That host couldn’t be found. Check the address and DNS settings." |
| Connection refused | "The host refused the connection. Check the service and port." |
| Timeout | "The connection timed out. Check the host and firewall." |
| Host or network unreachable | "That host is unreachable. Check your network connection." |
| Connection lost during sign-in | "The connection to the host failed. Check that the server is running, then try again." |
| Host key rejected | "The remote computer’s host key could not be verified. Confirm its fingerprint with the server administrator before trying again." |

**Connect to server…** shows any of these messages under its address field
instead of the dialog; only a rejected sign-in (permission denied or
refused-credentials text while mounting) reopens the sign-in prompt. A host-key
failure or a lost connection during sign-in—when GVfs reports "Connection
failed" (in English or GVfs's translation), such as when the server stops while
the password prompt is open—never reopens the sign-in dialog.

Generic mount failures ending in "Connection refused", "Connection timed out",
"No route to host", or "Network is unreachable" after the last `:` or
full-width `：` (in English or the process locale, such as GVfs SMB mount errors)
map to the corresponding refused, timeout, or unreachable message above.

When opening, listing, or mounting a URI location fails with another GIO error
Strata recognizes (such as permission denied or not found), Strata shows its
translated reason; opening or listing with an untyped refused-credentials
message (such as "Logon failure") shows "Permission denied". Any other
unclassified GIO failure on a URI location shows "An unexpected system error
occurred" (translated) and writes the raw backend text, sanitized of URI user
info, query, and fragment, only to the `DEBUG` log. For a mount failure on a
native-path location, an unclassified error shows the backend text with URI
user info, query, and fragment removed; the **Verify server identity** host-key
dialog sanitizes backend text the same way.

At the default log level, connecting to and listing a remote location never
logs its host, path, username, or password. A mount logs only the backend name,
the mount strategy, and the outcome, with the error domain and code on failure.
A folder load logs a request id, the backend name, entry counts, and elapsed
times, plus the error domain and code or the reason when it fails or stops
early. An entry left out of a listing logs a warning with only the request id
and backend name. Run with `RUST_LOG=strata=debug` to log locations, including
the folder and name of a left-out entry. Module filters such as
`RUST_LOG=strata::sandbox::browser=debug` continue to match modules moved into
workspace crates (whose log lines carry their crate target, such as
`strata_preview::sandbox::browser`), and `RUST_LOG=strata=debug` includes them.
At every log level, logged URIs omit user info, authentication parameters,
query, and fragment. That covers opening an unavailable target, opening a
location in a new tab or window, and recording or removing a Recent entry,
whose error text is sanitized the same way.

At startup, before preferences load, Strata checks that GVfs (`gvfsd`) answers
within 2 seconds (so an unresponsive `org.gtk.vfs.Daemon` waits about 2 seconds
instead of D-Bus's 25-second timeout). If it does not answer, Strata prints
"GVFS is unresponsive; using local filesystem and volume support for this
session." to standard error and the window still opens, with local file and
volume support only. `sftp://` and other remote addresses cannot open until you
restart Strata with a working GVfs session.

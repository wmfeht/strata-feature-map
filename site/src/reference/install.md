---
nodes:
  - app/packaging
  - app/packaging/installer
  - app/packaging/aur
  - app/updates
  - app/updates/install
  - app/updates/package-managed
  - app/updates/release-channels
  - integration/file-manager-interface
  - integration/portal-file-chooser/setup
  - devices/volumes
  - devices/volumes/udiskie-unlock
  - devices/volumes/camera
  - browser/navigation
  - browser/navigation/startup-arguments
  - browser/navigation/location-bar
  - browser/search
  - browser/search/filter
  - browser/view-modes/list
  - operations/undo
  - operations/rename
  - preview/quick-preview
  - preview/preview-panel
  - preview/preview-panel/layout
  - integration/10xer-mode
  - integration/10xer-mode/preview-keys
  - remote/file-providers/network-locations
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Installation and desktop integration

## Installation

<!-- node: app/packaging/installer -->
<!-- node: integration/portal-file-chooser/setup -->
<!-- node: devices/volumes/udiskie-unlock, Install and restore -->
<!-- node: devices/volumes, Discovery -->
<!-- node: integration/file-manager-interface, Activation and installation -->
<!-- node: app/packaging, Desktop entry and icon -->
<!-- node: app/packaging, Nix -->
<!-- node: app/updates, Builds without the updater -->
<!-- node: app/updates/install -->
<!-- node: app/updates/package-managed -->
<!-- node: app/packaging/aur -->

Arch Linux and Omarchy are the primary supported environments. Current binaries require **glibc 2.39 or newer** and the runtime libraries listed below. Strata targets 64-bit Linux on Wayland. GTK may use another display backend the host provides, but Wayland is the primary display stack.

### Interactive installation

The interactive installer detects the Linux architecture, the glibc version,
Arch-based systems, and Omarchy 3 or 4. It installs the latest stable release
after verifying it against the release's signed manifest, then sets up the
integrations you choose:

```bash
curl -fsSL https://raw.githubusercontent.com/lgse/strata/main/install.sh | bash
```

It first shows **Choose your setup**:

- **Install Strata (recommended)**: "Everything this system supports: launcher,
  folders, file chooser, and optional integrations." It selects every option the
  menu below offers on this system.
- **Customize installation** opens **Make Strata yours**, with every offered
  option checked. Uncheck an option to decline it.

The menu offers only the options this system supports:

| Option | Offered | Sets up |
| --- | --- | --- |
| **Application launcher** | Always | The desktop entry and icon; see [Desktop entry](#desktop-entry). |
| **Default file manager** | Always | Strata as the `inode/directory` default. Includes the launcher and "Open file location". |
| **Open file location** | Always | The per-user FileManager1 service; see ["Open file location" from other applications](#open-file-location-from-other-applications). |
| **Open and Save dialogs** | Always | The system file chooser; see [System file chooser](portal-file-chooser.md). |
| **Windows network shares** | Arch-based, when `gvfs-smb` is not installed | `gvfs-smb`. |
| **Camera RAW support** | Arch-based, when `imagemagick`, `libraw`, or `dcraw` is not installed | Those three packages. |
| **Omarchy file-manager shortcuts** | Omarchy 3 or 4 | Strata on Super+Shift+F and Super+Alt+Shift+F; see [Make Strata the Omarchy file manager](#make-strata-the-omarchy-file-manager). |
| **Encrypted-drive unlock** | Arch-based, with `udiskie` on `PATH` | Strata as udiskie's unlock prompt; see [Unlock encrypted volumes on Omarchy](#unlock-encrypted-volumes-on-omarchy). |

Checking **Default file manager** also checks **Application launcher** and
**Open file location**; unchecking either of those unchecks **Default file
manager**. Arch-based means `ID=arch`, an `ID_LIKE` containing `arch`, or
Omarchy.

In a terminal of at least 24 rows and 64 columns, the menus take keys: Up and
Down, or `k` and `j`, move and wrap around; Space toggles an option; Enter
continues or installs. When output is not a terminal, `TERM=dumb`, or the
terminal is smaller, the menus are numbered instead: type a number to choose or
toggle an option, or press Enter to install, or to pick option 1. Any other
entry, Escape included, prints "Choose one of the listed options." Escape or
`q` cancels the arrow-key menu, and `q` cancels the numbered menu. Either prints
"Installation cancelled. No changes made." and exits with status 0, leaving an
existing installation untouched. With output redirected to a file, the menus
still draw on the terminal, and the file holds no terminal control sequences. `NO_COLOR=1` turns off color and keeps
arrow-key navigation.

Before downloading, **Installation plan** lists "Install to \<path>", with the
binary's full path, and a "+ \<option>" line for each selected option. When
none of **Default file manager**, **Open file location**, **Open and Save
dialogs**, **Omarchy file-manager shortcuts**, and **Encrypted-drive unlock** is
selected, the plan adds "Your default apps and shortcuts will stay unchanged."

The installer downloads the release's signed update manifest and verifies its
Ed25519 signature with `openssl` against the release key pinned in the script,
the same key the in-app updater trusts. It then checks the archive's size and
SHA-256 against the signed values before extracting anything. It needs no GitHub
CLI or account. It never consults the release's `.sha256` file and never falls
back to it: an unsigned release, or any failed check, stops the install. The
binary is installed per-user at `~/.local/bin/strata`.

Releases since v1.1.1 also publish `install.sh` and `install.sh.sha256` as
attested release assets. To run the installer that shipped with the latest release
instead of the copy on `main`:

```bash
curl -fsSLO https://github.com/lgse/strata/releases/latest/download/install.sh
curl -fsSLO https://github.com/lgse/strata/releases/latest/download/install.sh.sha256
sha256sum --check install.sh.sha256 && bash install.sh
```

With GitHub CLI, `gh attestation verify install.sh --repo lgse/strata` confirms
that the release workflow built the script.

### Unattended installation

For an unattended Arch or Omarchy installation, pass `--non-interactive`. It never
prompts, and installs the dependencies, the binary, and every integration the
system supports. Decline integrations with `--without-*` flags:

```bash
curl -fsSL https://raw.githubusercontent.com/lgse/strata/main/install.sh \
  | bash -s -- --non-interactive \
      --without-smb \
      --without-file-chooser
```

| Flag | Declines |
| --- | --- |
| `--without-desktop-entry` | The desktop entry, and folder association |
| `--without-folder-association` | Folder association |
| `--without-file-manager` | "Open file location", and folder association |
| `--without-file-chooser` | The system file chooser |
| `--without-smb` | SMB support |
| `--without-raw` | Broader image and camera RAW support |
| `--without-omarchy-keybinds` | The Omarchy file-manager shortcuts |
| `--without-udiskie-unlock` | Encrypted-volume unlock |

Each `--with-*` and `--without-*` flag implies `--non-interactive`. An
integration you name with neither flag installs when the system supports it.
Unattended on an Arch-based system, SMB and RAW support are always planned;
`pacman --needed` skips packages already installed. The `--with-*` flags are
`--with-desktop-entry`, `--with-folder-association`, `--with-file-manager`,
`--with-file-chooser`, `--with-smb`, `--with-raw`, `--with-omarchy-keybinds`,
and `--with-udiskie-unlock`. `--with-folder-association` also selects the
desktop entry and "Open file location". A `--with-*` flag requires its
integration, where a default is skipped when the system cannot provide it.

These checks stop the installer before it installs anything:

- `--with-omarchy-keybinds` without Omarchy 3 or 4 exits with
  "--with-omarchy-keybinds requires Omarchy 3 or 4." before any download.
- `--with-udiskie-unlock` on an Arch-based system without `udiskie` on `PATH`
  exits with "--with-udiskie-unlock requires an Arch-based system with udiskie on
  PATH." before any download. On a system that is not Arch-based, the
  non-interactive check below stops it first.
- `--non-interactive`, or any `--with-*` or `--without-*` flag (each implies
  it), on a system that is not Arch-based exits with "Non-interactive dependency
  installation currently supports Arch-based systems only."
- `--with-file-chooser` and `--with-udiskie-unlock` on a release without that
  integration exit after unpacking, before packages or the binary are installed;
  see [Download and verification](#download-and-verification).

Other failures come after the binary is installed, so the installer ends with
"Strata is installed, but setup did not finish." They apply whether you named the
integration or it was selected by default:

- For "Open file location", an archive without the service file exits with "The
  verified archive is missing FileManager1 integration.", and another per-user
  FileManager1 provider exits as described under [Install and integration
  steps](#install-and-integration-steps).
- For folder association, a missing `xdg-mime` exits with "xdg-mime is required
  to change the folder association.", and one that did not change exits with
  "The folder association did not change (current value: \<value>)."
- A failed file chooser, Omarchy keybind, or encrypted-volume unlock step exits
  with that step's message.

The installer never installs the `udiskie` package. Restore encrypted-volume
unlock on Arch with `strata --uninstall-udiskie-unlock`, not Settings. An
unknown option exits with "Unknown option: \<option> (run with --help for
usage)." Run `./install.sh --help` for the full option list, including
`--verbose`, which shows each step's full download and verification output.

Non-interactive package installation runs `sudo -n pacman --noconfirm`, so it
needs passwordless sudo or cached credentials. When that fails, the installer
exits with "Non-interactive package installation failed; passwordless sudo or
cached credentials may be required."

Phone backends are not installed by the script. For optional iPhone/iPad or Android
access, follow [Connecting phones](#connecting-phones) after installation.

### System checks and dependencies

Run the installer as your normal desktop user. Run as root, it exits with "Run
this installer as your normal desktop user, not as root." An interactive run
needs a terminal; without a readable and writable `/dev/tty` it exits with "This
interactive installer needs a terminal." Under `curl … | bash`, every prompt,
including pacman's, reads from the terminal. On a system other than Linux it
exits with "The prebuilt Strata release supports Linux only." On a machine other
than x86_64 or aarch64 it exits with "Strata has no prebuilt release for
\<machine>." On a Linux system without glibc it exits with "Strata requires a
glibc-based Linux system." With glibc older than 2.39 it exits with "Strata
requires glibc 2.39 or newer (found \<version>)."

An Arch-based system without `pacman` exits with "This Arch-based system does not
provide pacman." A missing `curl`, `tar`, `sha256sum`, `openssl`, `wc`,
`install`, `sed`, or `timeout` exits with "Required command not found:
\<command>" before anything is downloaded.

Before the setup menu, the installer prints one line with the distribution's
`PRETTY_NAME` (or `ID`) and the architecture, such as `Manjaro Linux · x86_64`.
It prints no glibc or Omarchy line. The Omarchy major version is the first `3.N`
or `4.N` in the output of `omarchy version`, then in
`/usr/share/omarchy/version`, then in `~/.local/share/omarchy/version`. Output
such as `dev (b280f130)` or `Omarchy 2.3.1` counts as not detected.

On an Arch-based system, the missing required packages and the selected
`gvfs-smb`, RAW packages, and `xdg-desktop-portal` (for **Open and Save
dialogs**) install in one `sudo pacman -S --needed` transaction. It runs after
the release is downloaded, verified, and unpacked, and before the binary is
installed. The step prints "Packages to install: \<packages>", or "All selected
runtime packages are already installed." when none are missing. An interactive
run uses pacman's own confirmation. pacman's output shows live and is kept in
the log, but the sudo password typed at its prompt is not recorded.

On other distributions, after the plan, the installer lists the required
libraries, including the GVfs UDisks2 volume monitor (`gvfs-daemons` on
Debian/Ubuntu, `gvfs` on Fedora). It asks "Have you installed the equivalent
packages for this distribution?" (default Yes), and No exits with "Install the
runtime dependencies, then run this installer again." `--non-interactive` exits
before the menu with "Non-interactive dependency installation currently supports
Arch-based systems only."

### Download and verification

The installer always installs the latest stable release. If GitHub's latest
release tag is not shaped `vX.Y.Z`, it exits with "GitHub returned an unexpected
stable release tag: \<tag>". Each step shows its label, then "✓ \<label>":

1. "Download the signed release manifest" fetches `strata-update-manifest.json`,
   at most 32,768 bytes.
2. "Download the release signatures" fetches
   `strata-update-manifest.signatures.json`, at most 8,192 bytes.
3. "Verify the release signature" checks the signatures against the pinned keys.
4. "Download Strata \<version>" fetches the archive, capped at its signed size.
5. "Verify the signed SHA-256 digest" checks the archive's size and digest.
6. "Unpack the verified release" extracts it.

A release without either manifest file fails its download step before the
archive is requested. A file over its limit fails its download step. If an
older curl finishes the download anyway, the installer exits with "\<file> is
larger than \<limit> bytes; refusing to continue." When no
signature verifies against a pinned key, step 3 fails with "No trusted release
key signed strata-update-manifest.json." One valid signature from any pinned key
is enough. A signed manifest for another repository or tag stops the install
with "The signed manifest does not describe Strata \<version> from lgse/strata."
A manifest without this machine's archive stops it with "The signed manifest
does not list \<archive> for \<target>." A signed size over 134,217,728 bytes
stops it with "The signed manifest lists an archive larger than 134217728
bytes."

An archive larger than its signed size fails step 4. A shorter or altered
archive fails step 5 with "\<archive> is \<n> bytes; the signed manifest expects
\<m>." or "\<archive> has SHA-256 \<d>; the signed manifest expects \<e>." A
failed download, signature, or digest check installs no package and writes
nothing to `~/.local/bin`. So does Ctrl+C during the download, which exits with
status 130.

An archive without an executable `strata` exits with "The verified archive does
not contain the Strata binary.", and one without the desktop entry or icon with
"The verified archive is missing desktop integration files." Both exit before
anything is installed. With `--with-file-chooser`, a release without file
chooser support exits with "This release does not include file chooser
integration. Install a newer release." With `--with-udiskie-unlock`, a release
without unlock support exits with "This release does not include
encrypted-volume integration. Install a newer release." When either integration
was selected by default or from the menu instead, the installer warns "This
release does not include file chooser integration; skipping it." (or
encrypted-volume integration) and continues.

In a terminal of at least 24 rows and 64 columns, the archive download shows a
27-cell progress bar with curl's percentage, ending in a green ✓; while the total
is unknown, a spinner replaces the bar. Other steps show a spinner beside their
label.

### Install and integration steps

If `~/.local/bin/strata` already exists, the interactive installer prints "This
replaces \<path>. Your saved settings are kept." and asks nothing
more. An unattended run exits before downloading instead: "… already exists;
remove it or run the interactive installer to replace it."

The installer then runs the selected integrations in this order:

- **Application launcher** writes the entry and the icon under
  `${XDG_DATA_HOME:-~/.local/share}`, in `applications/` and
  `icons/hicolor/scalable/apps/`, with `Exec=` set to `~/.local/bin/strata`.
- **Default file manager** then makes Strata the `inode/directory` default. If
  `xdg-mime query` then reports another handler, the installer exits with "The
  folder association did not change (current value: \<value>)." Each `xdg-mime`
  call is limited to 5 seconds; one that takes longer exits the installer with
  status 124.
- **Open file location** writes
  `${XDG_DATA_HOME:-~/.local/share}/dbus-1/services/io.github.lgse.Strata.FileManager1.service`.
  Another per-user FileManager1 provider exits with "Another per-user
  FileManager1 provider is already installed: \<path>", and later integrations
  do not run. The installer then asks the session bus to reload, so Strata
  answers "Open file location" requests at once and prints 'Strata now handles
  "Open file location" requests.' The reload is limited to 5 seconds. If it
  fails, times out, or `gdbus` is missing, the service stays installed, the
  installer warns that you must log out and back in, and the remaining steps
  still run.
- **Open and Save dialogs** runs `strata --install-portal`, which restarts the
  portal service; close open file dialogs first. If it fails, the installer
  exits with "File chooser setup failed. Strata is installed; retry in Settings →
  General → Desktop integration → System file manager."
- **Omarchy file-manager shortcuts** edits the bindings file; see [Make Strata
  the Omarchy file manager](#make-strata-the-omarchy-file-manager).
- **Encrypted-drive unlock** runs `strata --install-udiskie-unlock`. If it fails,
  the installer exits with "Encrypted-volume unlock setup failed. Strata is
  installed; retry with: \<path> --install-udiskie-unlock".

The installer finishes with "Ready to explore", "Strata \<version> is
installed.", and "Run \<path> to get started." It warns when
`~/.local/bin` is not on `PATH`. After any warning the heading reads "Installed
with warnings". Output from the file chooser and udiskie steps, such as
service-restart notices, stays on screen; after such a notice, the heading reads
"Installed — review setup details".

Every step's output goes to `${TMPDIR:-/tmp}/strata-install.XXXXXX.log`. The log
is deleted after a clean success, and kept after a failure, a warning, or a
notice, when the summary ends with "Detailed output: \<log>". A failed step
prints its output and "Failed: \<step>", then "Installation did not finish." and
the log path. A failure after the binary is installed reads "Strata is
installed, but setup did not finish." instead.

The installer translates its menus, step labels, installation plan, and
summary into 13 locales: English, French, German, Hungarian, Spanish, Japanese,
Brazilian Portuguese, Korean, Vietnamese, Italian, Russian, Simplified Chinese,
and Traditional Chinese. Most other error and warning lines, such as "Unknown
option: …" and the signature and digest errors, stay English in every language.
The `--with-udiskie-unlock` requirement, the "Open file location" reload
warning, "Failed: \<step>", "Could not read your selection.", "Choose one of the
listed options.", "Installation cancelled. No changes made.", and the closing
"did not finish" lines are translated. The language follows the first supported
`LANGUAGE` entry, then `LC_ALL`, `LC_MESSAGES`, or `LANG`, and is English when
the first of those three that is set is `C` or `POSIX`, or when none is set.
`zh_TW`, `zh_HK`, `zh_MO`, and `zh-Hant` locales show Traditional Chinese; other
`zh` locales show Simplified Chinese. Paths in messages show literally, even
when they contain `&` or `%{version}`. The installer ignores the language saved
in Strata's Settings.

### AI-assisted installation

Use this option to have a coding agent install and verify the latest release archive.

Give this prompt to a coding agent with terminal access:

```text
Install the latest stable Strata release from https://github.com/lgse/strata safely.

Before changing anything:
1. Confirm this is a glibc-based Linux system with a graphical GTK4 environment.
2. Detect whether the machine is x86_64 or aarch64 and select only the matching
   *-unknown-linux-gnu archive from the canonical lgse/strata GitHub release.
3. Show me the runtime packages you need and ask before using sudo or changing
   my default file-manager association.

Then:
- Install the required GTK4, GtkSourceView 5, Poppler GLib, Fontconfig, Bubblewrap,
  FFmpeg/GStreamer, and desktop-integration runtime dependencies using the system
  package manager. Add gvfs-smb only if I want SMB support.
- Ask whether I want phone access. On Arch/Omarchy, add gvfs-afc and usbmuxd for
  iPhone/iPad app documents, gvfs-gphoto2 for camera/PTP photo access, or gvfs-mtp
  for Android file transfers, only if requested. Other distributions need their
  equivalent GVfs backends.
- Download the archive, strata-update-manifest.json, and
  strata-update-manifest.signatures.json from the latest GitHub release.
- Verify the manifest's Ed25519 signature with `openssl pkeyutl -verify -rawin`
  against a public key from data/update-keys.json in the repository, over the
  bytes `strata-update-manifest-v1`, one NUL byte, and the exact manifest file.
  Then check the archive's size and SHA-256 against the signed entry for this
  architecture. Stop if any check fails; never install an unsigned or mismatched
  archive, and do not fall back to the .sha256 file.
- Extract it and install `strata` to ~/.local/bin/strata without overwriting an
  unrelated file. Ensure ~/.local/bin is on PATH.
- Ask whether I want a per-user desktop entry and inode/directory association;
  if yes, install the archive's io.github.lgse.Strata.desktop and io.github.lgse.Strata.svg
  under ~/.local/share, pointing Exec at the installed binary, then refresh the
  desktop database and icon cache.
- Separately ask whether Strata should handle "Open file location" requests. If
  yes, verify no other per-user service provides org.freedesktop.FileManager1,
  then install the archive's io.github.lgse.Strata.FileManager1.service under
  ~/.local/share/dbus-1/services with Exec pointing at the installed binary.
- Ask before editing udiskie config to use Strata for encrypted-volume unlock.
  Do not install the udiskie package. Do not send Arch users to Settings for
  this row; restore on Arch with `strata --uninstall-udiskie-unlock`.
- Launch `strata`, report its installed version/source release, and verify the
  desktop association if one was requested. Do not weaken the preview sandbox.
```

### Manual installation

Install the release archive directly if you prefer to perform each step yourself.

#### 1. Check the architecture and install dependencies

```bash
case "$(uname -m)" in
  x86_64)  target=x86_64-unknown-linux-gnu ;;
  aarch64) target=aarch64-unknown-linux-gnu ;;
  *) echo "Strata has no prebuilt release for $(uname -m)" >&2; exit 1 ;;
esac
printf 'Use the %s release archive.\n' "$target"
getconf GNU_LIBC_VERSION   # must report glibc 2.39 or newer
```

On Arch Linux or Omarchy:

```bash
sudo pacman -S --needed bubblewrap desktop-file-utils ffmpeg ffmpegthumbnailer fontconfig \
  gstreamer gst-libav gst-plugins-base gst-plugins-good gtk4 gtksourceview5 gvfs poppler-glib \
  xdg-utils
# Optional SMB and broader camera RAW support, plus squashfs-tools:
sudo pacman -S --needed gvfs-smb imagemagick libraw dcraw squashfs-tools
```

On Fedora:

```bash
sudo dnf install bubblewrap ffmpeg-free ffmpegthumbnailer fontconfig \
  gstreamer1 gstreamer1-plugin-libav gstreamer1-plugins-base gstreamer1-plugins-good \
  gtk4 gtksourceview5 gvfs poppler-glib
# Optional SMB and broader camera RAW support, plus squashfs-tools:
sudo dnf install gvfs-smb ImageMagick LibRaw-samples dcraw squashfs-tools
```

GTK **4.12 or newer** and glibc **2.39 or newer** are required. Other glibc-based distributions may work when they provide equivalent runtime libraries, but their package names and binary compatibility vary. Systems with an older glibc must [build Strata from source](https://github.com/lgse/strata/blob/v1.2.2/README.md#development-and-documentation).

Device discovery requires the GVfs UDisks2 volume monitor (`gvfs` on Arch and
Fedora; `gvfs-daemons` on Debian/Ubuntu). Without that backend, removable drives
may be absent from **DEVICES**. SMB support remains optional. Phones need additional
backends; see [Connecting phones](#connecting-phones).

If previews, thumbnails, network locations, or drives don't work after
installation, open **Settings → Diagnostics** and click **Run**. It tests each
of these features and names any missing package, with an install command for
your distribution that you can copy or run in your terminal. **Copy report**
copies the results for a bug report.

#### 2. Download and verify

From the [latest release](https://github.com/lgse/strata/releases/latest), download the `.tar.gz` matching `$target` together with `strata-update-manifest.json` and `strata-update-manifest.signatures.json` over HTTPS. The manifest is signed with the Ed25519 release key from [`data/update-keys.json`](https://github.com/lgse/strata/blob/v1.2.2/data/update-keys.json), the same key the in-app updater trusts. Verify the signature, then compare the archive with its signed entry:

```bash
cd ~/Downloads
archive="strata-<version>-${target}.tar.gz"
key=$(curl -fsSL https://raw.githubusercontent.com/lgse/strata/v1.2.2/data/update-keys.json | grep -o '[0-9a-f]\{64\}' | head -1)
printf '302a300506032b6570032100%s' "$key" | tr a-f A-F | basenc --base16 -d > release-key.der
{ printf 'strata-update-manifest-v1\0'; cat strata-update-manifest.json; } > signed-message
grep -o '"signature":"[0-9a-f]*"' strata-update-manifest.signatures.json | head -1 | cut -d'"' -f4 | tr a-f A-F | basenc --base16 -d > signature
openssl pkeyutl -verify -rawin -pubin -keyform DER -inkey release-key.der -sigfile signature -in signed-message
grep -o "{\"name\":\"$archive\"[^}]*}" strata-update-manifest.json
stat -c %s "$archive" && sha256sum "$archive"
```

The signature must verify, and the printed size and SHA-256 must equal the
signed `size` and `sha256`. During a key rotation the signatures file lists one
entry per key; pick the one whose `key_id` is the SHA-256 of your key's raw
bytes. The `.sha256` files and GitHub build-provenance attestations are still
published for packagers, and `gh attestation verify "$archive" --repo
lgse/strata` remains an optional extra check, but neither replaces the signed
manifest.

Every verification you run must succeed. Extract the archive, install the binary,
and confirm it starts:

```bash
tar -xzf "$archive"
install -Dm755 "${archive%.tar.gz}/strata" "$HOME/.local/bin/strata"
command -v strata
strata
```

If `command -v` fails, add `$HOME/.local/bin` to your shell's `PATH`. Every archive contains `SOURCE_COMMIT`, identifying the exact source revision used by GitHub Actions.

#### Debug a release crash

Download the matching `strata-<version>-<target>.debug` asset from the same release and place it beside the installed `strata` binary, keeping its filename unchanged. Then run `coredumpctl debug strata`; GDB will load its Rust function names and source lines.

#### 3. Update or uninstall

In-app updates verify [signed release manifests](signed-updates.md) inside Strata, without `gh`, a GitHub account, or a token. Releases published before signed manifests were introduced require manual installation; the updater never falls back to checksum-only verification.

For a manual installation, use **Settings → Updates** for verified in-app updates, or repeat the download, verification, and `install` steps for a newer release. When `${XDG_DATA_HOME:-~/.local/share}/applications/io.github.lgse.Strata.desktop` exists, an in-app update rewrites it and `${XDG_DATA_HOME:-~/.local/share}/icons/hicolor/scalable/apps/io.github.lgse.Strata.svg` from the new archive. Without that entry it writes neither file. The rewritten `Exec=` line points at the installed binary's path, quoted when the path has spaces or shell characters, with `%` doubled and the `%U` field code kept. This holds even when the running binary was already replaced on disk. If the user opted into Strata's system file chooser, the update restarts the portal frontend so subsequent dialogs use the newly installed build. Package-managed installations are updated only by their system package manager (see [Package-managed installations](#package-managed-installations)). To remove a per-user installation, first run `strata --uninstall-portal` if you opted into the system file chooser, and `strata --uninstall-udiskie-unlock` if you opted into encrypted-volume unlock. Then:

```bash
data="${XDG_DATA_HOME:-$HOME/.local/share}"
rm -f ~/.local/bin/strata \
  "$data"/applications/io.github.lgse.Strata.desktop \
  "$data"/dbus-1/services/io.github.lgse.Strata.FileManager1.service \
  "$data"/icons/hicolor/scalable/apps/io.github.lgse.Strata.svg
update-desktop-database "$data"/applications 2>/dev/null || true
gtk-update-icon-cache -qtf "$data"/icons/hicolor 2>/dev/null || true
```

User preferences and custom themes remain under the XDG configuration directories so an uninstall does not destroy personal settings.

### Nix and NixOS

Build and run Strata from source with Nix on `x86_64-linux` or `aarch64-linux`:

```bash
nix run github:lgse/strata
nix profile add github:lgse/strata
```

The flake exposes `packages.<system>.strata` and `packages.<system>.default`
for `x86_64-linux` and `aarch64-linux`. For NixOS or Home Manager, add a flake
input and pass `inputs` through `specialArgs` (NixOS) or `extraSpecialArgs`
(Home Manager):

```nix
inputs.strata.url = "github:lgse/strata";
```

```nix
{ inputs, pkgs, ... }:
{
  # Home Manager; use environment.systemPackages instead for NixOS.
  home.packages = [ inputs.strata.packages.${pkgs.stdenv.hostPlatform.system}.default ];
}
```

Update the flake input and rebuild to upgrade. On NixOS, enable
`services.gvfs.enable` for network shares and `services.udisks2.enable` for
disk management.

- The Nix package builds with `STRATA_UPDATER=disabled`, so it has no **Updates**
  page and never checks for updates in the app.
- Non-free UnRAR support is omitted by default. To enable it from a package set
  that allows unfree software (such as `nixpkgs.config.allowUnfree = true;`),
  which adds the `unfreeRedistributable` license:

  ```nix
  pkgs.callPackage "${inputs.strata}/package.nix" { rarSupport = true; }
  ```

- The package installs `share/applications/io.github.lgse.Strata.desktop` with
  `Exec=` pointing at its own `bin/strata`, the icon under
  `share/icons/hicolor/scalable/apps`, `LICENSE` and `THIRD_PARTY_LICENSES.md`
  under `share/licenses/strata/`, and an inactive
  `share/strata/io.github.lgse.Strata.FileManager1.service` template pointing at
  `bin/strata`.
- It installs `share/strata/install-source.toml` with `manager = "Nix"` and
  `package = "strata"`, so **Settings → Diagnostics** reports "Installed by Nix
  as strata." A flake build from a git reference reports the flake's short
  revision as the Diagnostics build commit (with `-dirty` for a dirty tree); a
  `path:` build reports `unknown`.
- Bubblewrap and the preview helpers come from the package closure, so image and
  video previews work without system copies. Terminals and Open With programs
  launched from the Nix build keep your `PATH`; the wrapper adds no helper
  directories to it.
- The package builds with `STRATA_INTEGRATIONS=package`, so the file chooser
  portal, FileManager1 service, and udiskie unlock hook are configured through
  Nix instead of Settings or the command line. It exposes
  `strata.fileChooserPortal` (holding `strata.portal` and the portal D-Bus
  service) and `strata.fileManagerService` (holding the FileManager1 D-Bus
  service), each with `Exec` set to the package's `bin/strata` wrapper rather
  than `bin/.strata-wrapped`. `nix flake check` builds the package and both
  service-file derivations (the Rust test suite does not run in the Nix build).

On NixOS:

```nix
{ inputs, pkgs, ... }:
let
  strata = inputs.strata.packages.${pkgs.stdenv.hostPlatform.system}.default;
in
{
  environment.systemPackages = [ strata ];
  xdg.portal.enable = true;
  xdg.portal.extraPortals = [ strata.fileChooserPortal ];
  xdg.portal.config.common."org.freedesktop.impl.portal.FileChooser" = [ "strata" "gtk" ];
  services.dbus.packages = [ strata.fileManagerService ];
}
```

Replace `gtk` with the chooser backend your desktop already uses, and keep
`strata.fileManagerService` out of `services.dbus.packages` if another file
manager should keep handling "Open file location". Home Manager provides the
same `xdg.portal` options; set
`xdg.mimeApps.defaultApplications."inode/directory" = "io.github.lgse.Strata.desktop";`
for the default folder handler, and configure encrypted-volume unlock through
`services.udiskie.settings`:

```nix
services.udiskie.settings = {
  program_options = {
    event_hook = [ (lib.getExe strata) "--udiskie-hook" "{event}" "{id_usage}" "{device_file}" "{id_uuid}" ];
    password_prompt = false;
  };
  device_config = [ { is_luks = true; automount = false; } ];
};
```

### Arch packages

The Arch packages `strata-bin` (latest stable release) and `strata-rc-bin`
(newest stable, alpha, beta, or release-candidate release) are prepared but not
yet published on the AUR. Each repackages the release archive for x86_64 or
aarch64, each architecture with its own pinned SHA-256, and installs the
archive's `strata` binary byte for byte as `/usr/bin/strata`, without stripping
it again. Debug symbols are in the release's separate `.debug` asset (see [Debug
a release crash](#debug-a-release-crash)). Each package provides
`strata=<pkgver>`, conflicts with `strata` and with the other package, and is
licensed `MIT` and `LicenseRef-UnRAR`. A prerelease version drops only its
hyphen: `0.10.0-rc.1` is packaged as `0.10.0rc.1`. Nightly builds have no
package; install them from the release archive and update in the app. A
package's channel is fixed, so to change channel, install the other package.

- The desktop entry goes to `/usr/share/applications` and the icon to
  `/usr/share/icons/hicolor/scalable/apps`. An archive without them still
  packages, with a warning and no launcher.
- The "Open file location" service goes only to `/usr/share/strata` as an
  inactive template; see ["Open file location" from other
  applications](#open-file-location-from-other-applications).
- `LICENSE` and `THIRD_PARTY_LICENSES.md`, plus `UnRAR.txt` when the archive has
  it, go under `/usr/share/licenses/<pkgname>/`.
- Required: `bubblewrap`, `fontconfig`, `glibc>=2.39`, `gstreamer>=1.20`,
  `gst-plugins-base`, `gtk4>=4.12`, `gtksourceview5`, `gvfs`, and `poppler-glib`.
- Optional: `ffmpeg`, `ffmpegthumbnailer`, `gst-libav`, `gst-plugins-good`,
  `gvfs-smb`, `imagemagick`, `libraw`, `squashfs-tools` (listed for
  AppImage icons, which Strata does not show), and `xdg-terminal-exec` (Open in Terminal).

### In-app updates

**Install update** on the **Settings → Updates** row, or **Download update** or
**Install release** in the update dialog, starts the install at once. Only one
install runs at a time; starting another shows "Another install is already
running — try again shortly." A release chosen from **Install a specific
release** installs even when it is older than the installed build (see [Release
channels](#release-channels)).

- The row reads "Verifying update…" while the signed manifest is fetched, then
  "Downloading update… N%", "Verifying update…", "Installing update…", and
  "Finalizing update…". Its button reads **Cancel**.
- **Cancel** during a download stops it within about a second, shows "Update
  cancelled", and leaves the installed binary unchanged. In the dialog,
  **Cancel**, the close button, Escape, and a click outside it do the same and close
  the dialog.
- Once finalizing begins, the row's **Cancel** is disabled and the dialog cannot
  be dismissed until the install ends.
- A failure shows "Couldn't install update: \<reason>". The row's button becomes
  **Check now**, and the dialog's becomes **Close**.
- A download fails after 30 seconds to connect ("Could not reach the download
  server — check your connection and try again"), or after 30 seconds without
  receiving any bytes, the wait for the server's first reply included ("The
  download stalled — check your connection and try again"). Sending the request
  and receiving the response headers must each finish within 60 seconds. There
  is no total time limit; see [Signed updates](signed-updates.md#download-and-verification).
- On success the status reads "Update installed — restart to apply", or
  "Release installed — restart to apply" for a chosen release. Strata
  sends SIGTERM to your other Strata processes started without a flag, or with
  `--portal`, that still run the old binary from the same install path, and
  SIGKILL to any still running 5 seconds later. Only your own user's processes
  are affected. Processes started with other flags keep running: preview
  helpers, an `--unlock-volume` window, and a `strata --gapplication-service`
  instance started by "Open file location". Strata binaries installed at other
  paths also keep running. Strata then closes
  its windows and relaunches the new binary. A running file operation that
  guards closing blocks the restart and shows its close warning.
- The previous binary is kept beside the new one as `.strata-update-rollback`.
  It is restored if the new binary fails its startup probe or exits with an error
  within 20 seconds, and deleted 60 seconds after a successful start.

See [Signed updates](signed-updates.md) for manifest and archive checks.

### Package-managed installations

Strata treats itself as package-managed when its install prefix has
`share/strata/install-source.toml`—which the Arch packages write for AUR update
checks (the Nix package installs a minimal marker for Diagnostics and compiles
the updater out)—or when pacman owns the binary. The marker counts even when it cannot be read or parsed. A
pacman-owned binary on a system whose `/etc/os-release` has `ID=omarchy` is
Omarchy-managed. If pacman is installed but the ownership query cannot run,
Strata also disables in-place updates. The Omarchy and pacman classification
applies only without the marker. With the marker, Strata follows the marker's
AUR package, even on Omarchy or when pacman owns the binary. A binary no package owns, such as
`~/.local/bin/strata`, keeps in-place updates.

- A package-managed install never downloads an update in the app. Its status
  line adds "Managed by Omarchy", "Managed by pacman", or "Managed by" the
  package's manager.
- With the marker file, a **Package-managed installation** row names the manager,
  package, tracked channel, update instruction, and alternate package. The
  **Release channel** menu is disabled and follows the package's channel; `rc`
  and `preview` show as Preview.
- An Omarchy or pacman install without the marker hides the **Release channel**
  row.
- Update checks ask the AUR for the marker's package, the Omarchy repository for
  an Omarchy install, or the pacman sync databases otherwise. A notice appears
  only when that version is newer and its GitHub release exists. A stable
  package version must match a GitHub release not marked prerelease; a
  prerelease version may match either kind.
- With an update available, Omarchy offers **Open Omarchy Update**. It runs
  `omarchy-launch-floating-terminal-with-presentation omarchy-update`, the
  launcher Omarchy's own menu uses, when that is on `PATH`. Without it, or when
  it fails to start, it runs `omarchy update` in your configured terminal.
- An AUR install offers **Open AUR Update**, which runs `<helper> -Syu
  <package>` with `yay`, `paru`, `pikaur`, or `trizen` when one is on `PATH`, or
  **View on AUR** without one. Strata looks for the helpers once per run, so a
  helper installed while Strata runs is offered after a restart.
- In the update dialog, **Open Omarchy Update**, **Open AUR Update**, and **View
  on AUR** turn insensitive while the launch starts. A successful start closes
  the dialog; a failed one shows its reason, re-enables the button, and keeps
  the dialog open.
- A pacman install tells you to install it through a full system update.
- Package-managed installs show no **Install a specific release** row.

Distributions whose own packages deliver updates can compile Strata with
`STRATA_UPDATER=disabled` (as the Nix package does). Such a build has no
**Updates** entry in Settings navigation, no **Updates** page, and never runs
automatic update checks or shows the sidebar update notice. Leaving
`STRATA_UPDATER` unset, empty, or set to `enabled` (whitespace trimmed) keeps
the updater; any other value fails the build with
`STRATA_UPDATER must be "enabled" or "disabled"`.

## Usage and desktop integration

<!-- node: browser/navigation/startup-arguments -->
<!-- node: app/packaging, Version -->
<!-- node: browser/search -->
<!-- node: browser/search/filter -->
<!-- node: browser/navigation/location-bar -->
<!-- node: operations/undo -->
<!-- node: preview/quick-preview -->
<!-- node: operations/rename -->
<!-- node: browser/navigation, Back, Forward, and Parent -->
<!-- node: integration/10xer-mode, Entering and leaving -->
<!-- node: integration/10xer-mode/preview-keys, Opening and leaving -->
<!-- node: preview/preview-panel/layout, Narrow windows -->
<!-- node: app/packaging, Desktop entry and icon -->
<!-- node: integration/file-manager-interface -->
<!-- node: integration/portal-file-chooser/setup, Settings row -->
<!-- node: app/packaging/aur, Packages -->
<!-- node: app/packaging/installer, Omarchy keybinds -->
<!-- node: devices/volumes/udiskie-unlock -->
<!-- node: devices/volumes, Discovery -->
<!-- node: devices/volumes, Row buttons -->
<!-- node: devices/volumes, Mounting -->
<!-- node: devices/volumes/camera -->
<!-- node: preview/preview-panel, Images and PDFs -->
<!-- node: browser/view-modes/list -->
<!-- node: remote/file-providers/network-locations -->

Launch Strata with optional paths or URIs:

```bash
strata                      # reopen the last session's tabs, or the default directory
strata ~/Documents          # a specific directory
strata ~/notes.txt          # its folder, with the file selected
strata sftp://host/dir      # a remote location
strata --unlock-volume DEVICE  # unlock an encrypted volume
strata --install-udiskie-unlock   # install Strata as the udiskie unlock handler
strata --uninstall-udiskie-unlock # restore the previous udiskie configuration
strata --version            # print the installed version
```

With no arguments, Strata reopens the tabs saved from the last session while
**Settings → General → STARTUP → Restore open tabs** is on, which is the
default. Without a saved session, or with that switch off, it opens the default
directory.

Each argument opens its own window, whether or not Strata is already running. A
file argument, or a `file://` URI, opens its parent folder with that file
selected. A symlink to a folder opens the folder, and a broken symlink is
selected in its parent. `trash:///`, `smb://`, and `sftp://` arguments open that
location; a remote file URI opens its parent with the file selected. An unmounted
remote is mounted first, with the desktop's sign-in prompt when needed. Paths
whose names are not valid UTF-8 open normally, and a file argument selects only
that file even when another name displays the same.

The window appears at once and stays responsive while Strata checks the
argument. If the check takes over 1 second, the pane shows a spinner,
"Connecting to location…", and **Cancel**, which opens the home folder. A missing
or unreadable argument shows "The requested location is unavailable" with its
path and a **Retry** button, never a password from the URI. **Retry** checks
again, so a folder created after the failure opens. If you navigate elsewhere or
close the window while Strata is still checking, the check is dropped and nothing
navigates or reports an error later. Strata also opens normally when launched
with its output going to a closed pipe.

Each window is titled `<folder> — Strata` after its active tab's folder, the
name the tab strip shows, so taskbars, window switchers, and scripts such as
`hyprctl clients` can tell windows apart. The title follows navigation and tab
switches, and reads "Strata" until the first folder opens.

`strata --version` prints one line, such as `strata 1.2.2`, and exits without
opening a window. Prerelease builds include their suffix, such as `-rc.1`,
matching **Settings → Updates**. A debug build, such as one from `mise run dev`,
prints `strata <version>+debug`. The flag must come first: `strata --version
~/Documents` prints the version, whereas `strata ~/Documents --version` launches
Strata instead.

In the default map, useful shortcuts include Ctrl+K to search Home and the mounted local drives listed under **DEVICES** (excluding system mounts Devices hides, such as `/var/cache/pacman/pkg`, and non-native GVfs FUSE mirrors; listed kernel network mounts are still searched), Ctrl+L for a path or URI, Ctrl+F to filter the current pane, Ctrl+Z to undo or Ctrl+Shift+Z to redo the latest reversible file operation, Space for preview, F2 to rename, Alt+Left and Alt+Right for Back and Forward, and Alt+Up for the parent folder. **Copy path** copies a plain path without shell quoting, and Ctrl+L accepts plain paths as well as quoted or backslash-escaped terminal paths and `file://` URIs.

Toggle [10xer mode](10xer-mode.md) with Ctrl+Shift+M for Yazi-style navigation and footer prompts; press Ctrl+Shift+M again to return to the default map. In 10xer mode, **q** in the file list does nothing, and **Q** closes the current window. In List and Columns, **l** / **Right** on a previewable file moves the keys into its preview, **h** returns them to the listing without closing the preview, and **i** toggles the preview.

In narrow or highly scaled windows, the file view takes priority: an expanded sidebar shrinks to its icon rail, and the preview shrinks, then hides when there is not enough room for both. Widening the window restores the preview and its session width automatically. Hidden previews pause playback and defer loading new selections; unchanged previews return without reloading the file.

### Desktop entry

Every release archive ships `io.github.lgse.Strata.desktop` and the Strata application icon `io.github.lgse.Strata.svg`. Install both to give Strata a per-user launcher with its own icon in launchers, docks, task switchers, and window overviews, and optionally make Strata the default directory handler:

```bash
cd ~/Downloads/"${archive%.tar.gz}"
install -Dm644 io.github.lgse.Strata.svg \
  ~/.local/share/icons/hicolor/scalable/apps/io.github.lgse.Strata.svg
install -d ~/.local/share/applications
sed "s|^Exec=strata |Exec=$HOME/.local/bin/strata |" io.github.lgse.Strata.desktop \
  > ~/.local/share/applications/io.github.lgse.Strata.desktop
update-desktop-database ~/.local/share/applications
gtk-update-icon-cache -qtf ~/.local/share/icons/hicolor 2>/dev/null || true
xdg-mime default io.github.lgse.Strata.desktop inode/directory
xdg-mime query default inode/directory
```

The final command should print `io.github.lgse.Strata.desktop`. The desktop entry's filename matches the `io.github.lgse.Strata` application ID that Strata's windows report, so desktop shells match a running window to this entry and draw its `Icon` value. The entry sets `Icon=io.github.lgse.Strata` and `StartupWMClass=io.github.lgse.Strata`. Log out and back in if a shell caches launcher icons.

The entry declares `MimeType=inode/directory;x-scheme-handler/trash;` and
`Categories=Utility;FileTools;FileManager;`, so launchers list it as a file
manager and it can be the default folder handler and a `trash:///` handler.
After `mise run install-local`, `gio mime x-scheme-handler/trash` lists Strata
under Registered and Recommended applications; if `mimeapps.list` already sets
another `x-scheme-handler/trash` default, that handler stays the default and
Strata stays a candidate. Its generic name, comment, and keywords are
translated into French, Hungarian, German, Spanish, Japanese, Brazilian
Portuguese, Korean, Vietnamese, Italian, Russian, Simplified Chinese, and
Traditional Chinese. It ships with `Exec=strata %U`; the commands above, the
installer, and `mise run install-local` rewrite that to the installed binary's
absolute path. Strata also bundles its icon and sets it as the GTK default
window icon.

The icon draws the Strata logo in blue and violet gradients on a rounded tile
that fades from `#414868` at the top to `#1b1c27` at the bottom, with a faint
light edge, so it stands out on light and dark docks alike. The icon rounds its
own corners, because Linux desktops draw hicolor icons unmasked. Its SVG
`viewBox` is the tile itself so the tile reaches every canvas edge and fills its
panel or dock slot like neighboring icons, with the "S" mark filling most of the
tile while keeping a margin to its edge (about 29×35 px in a 40 px slot).

When building from source, `mise run install-local` installs the binary, icon, and desktop entry in the same locations, and `mise run uninstall-local` removes them.

### "Open file location" from other applications

Browsers and GTK/GNOME applications reveal a file by calling the `org.freedesktop.FileManager1` D-Bus interface instead of consulting the `inode/directory` association. The installer sets this up by default as **Open file location**, and reloads the session bus so it works without logging out; `--without-file-manager` declines it. Folder association enables it automatically.

For a source installation, enable Strata as the per-user activatable provider explicitly:

```bash
mise run install-file-manager
```

For an AUR package, copy its inactive service template into your per-user service directory:

```bash
install -Dm644 /usr/share/strata/io.github.lgse.Strata.FileManager1.service \
  ~/.local/share/dbus-1/services/io.github.lgse.Strata.FileManager1.service
```

For a release archive installation, install the included service manually instead:

```bash
cd ~/Downloads/"${archive%.tar.gz}"
install -d ~/.local/share/dbus-1/services
sed "s|^Exec=/usr/bin/strata |Exec=$HOME/.local/bin/strata |" \
  io.github.lgse.Strata.FileManager1.service \
  > ~/.local/share/dbus-1/services/io.github.lgse.Strata.FileManager1.service
```

A per-user provider takes precedence over system providers shipped by other file managers. Before enabling Strata manually, remove any other per-user service whose `Name` is `org.freedesktop.FileManager1`; two providers for the same name in one service directory are chosen arbitrarily. The installer and `mise run install-file-manager` refuse to install while another per-user service in that directory provides `org.freedesktop.FileManager1`. If another file manager already owns the bus name, exit it before testing. Use `mise run uninstall-file-manager` for a source installation, or remove the per-user service file, to disable Strata again.

While Strata is running, it claims `org.freedesktop.FileManager1` on the session bus unless another program already owns that name. The service file lets a call start Strata (`strata --gapplication-service`) when it is not running. If another file manager already owns the bus name, calls keep reaching that file manager. Strata then answers `ShowFolders`, `ShowItems`, and `ShowItemProperties`, and each call opens a new Strata window:

- `ShowFolders` opens each named folder with nothing selected.
- `ShowItems` opens the folder that holds each named item, with the item selected and focused. Items that share a folder open in one window; each other folder opens its own window, in the order listed. `ShowItems` on `file:///` opens `/` with nothing selected.
- `ShowItemProperties` does the same as `ShowItems` and also opens **Properties** for the first item listed.
- Revealing a dotfile while hidden files are off turns hidden files on and selects it.
- When two files' names are not valid UTF-8 and display the same, `ShowItems` selects only the file the URI names.
- A remote URI such as `sftp://host/dir/file` is mounted first, then revealed. If the mount fails or is cancelled, nothing is revealed.
- Each method takes a list of URIs and a startup ID (`as`, `s`). Strata ignores the startup ID, and a call with other arguments fails with `org.freedesktop.DBus.Error.InvalidArgs`.

For example:

```bash
busctl --user call org.freedesktop.FileManager1 /org/freedesktop/FileManager1 \
  org.freedesktop.FileManager1 ShowItems ass 1 "file://$HOME/Downloads" ""
```

### Set up from Settings

**Settings → General → DESKTOP INTEGRATION → System file manager** lists **Open
and Save dialogs**, **Opening folders**, and **Reveal in File Manager**, each
marked configured or not. On Omarchy it also lists **Keyboard shortcuts**. Close
open file dialogs before changing setup.

- **Complete setup** installs the system file chooser, makes
  `io.github.lgse.Strata.desktop` the `inode/directory` handler, and installs the
  per-user "Open file location" service. On Omarchy 3 or 4 it also binds
  Super+Shift+F and Super+Alt+Shift+F to Strata in `~/.config/hypr/bindings.conf`,
  or `bindings.lua` on Omarchy 4.
- If `hyprctl configerrors` reports errors after that edit, Complete setup
  restores the previous bindings file and keeps a `strata-keybind-backup-` copy.
- A bindings file that is a symlink you own is written through, and the link is
  kept. A dangling link, or a link or target owned by another user, makes setup
  fail without writing. Existing permission bits are kept.
- With a symlinked bindings file, the `strata-keybind-backup-` copy is written in
  the link's directory. With a dangling link, Complete setup fails naming the
  missing target, and Restore default leaves the shortcuts and the link
  unchanged.
- Complete setup fails with "Another per-user FileManager1 provider is already
  installed: \<path>" when another service owns that name. The button is hidden
  once every line is configured.
- Each `systemctl --user`, `gdbus`, and `xdg-mime` call that setup runs ends
  after 5 seconds, so on a session bus that never answers, Complete setup and
  Restore default still finish.
- **Restore default** appears while any part is installed. It removes the
  service and the chooser, and returns `inode/directory` to the handler recorded
  before setup, or Nautilus. It leaves the folder handler alone when it no
  longer points to Strata. With no recorded handler and no Nautilus, it fails
  with "No previous folder handler was recorded and Nautilus was not detected.
  Choose another default file manager first, then retry Restore default."
- On Omarchy, Restore default replaces Strata's shortcut block with `nautilus
  --new-window` bindings. Without Nautilus, it reports "Nautilus was not
  detected; the Strata keyboard shortcuts were left unchanged." It refuses to
  change a Strata shortcut block you edited by hand.
- In a build compiled with `STRATA_INTEGRATIONS=package` (unset, empty, or
  `runtime`, trimmed, keeps the runtime installers; any other value fails the
  build), **System file manager** shows only its title and "The package that
  installed this build provides the file chooser portal and the file manager
  service. Enable them in your system configuration as the package documentation
  describes." — with no status lines, **Complete setup**, or **Restore default**
  (searching Settings for "desktop integration" still finds the row). In such a
  build, `--install-portal`, `--uninstall-portal`, `--dismiss-portal-prompt`,
  `--install-udiskie-unlock`, and `--uninstall-udiskie-unlock` exit with status
  1, write nothing under `~/.config` or `~/.local/share`, and print "The package
  that installed this build provides its desktop integrations. Configure them in
  your system configuration instead." Launch never restarts a stale portal
  backend and in-app updates never refresh portal services, while `--portal`,
  `--gapplication-service`, and `--udiskie-hook` run normally.

### Make Strata the Omarchy file manager

The XDG association above handles folders opened by applications. On current Lua-based Omarchy releases, also override the stock Nautilus shortcuts in `~/.config/hypr/bindings.lua` so Omarchy launches Strata directly.

The installer's **Omarchy file-manager shortcuts** option does this for you. It
is offered, and installed by default, only on Omarchy 3 or 4;
`--without-omarchy-keybinds` declines it. It appends a
marked block that rebinds Super+Shift+F and Super+Alt+Shift+F to Strata, in
`~/.config/hypr/bindings.conf` on Omarchy 3 or `~/.config/hypr/bindings.lua` on
Omarchy 4. It first backs up an existing file as `<file>.bak.<timestamp>`. If
`hyprctl configerrors` reports errors after the reload, it restores the previous
file and exits with Hyprland's errors. If the block is already present, it
changes nothing. Without a running Hyprland, it writes the block and warns that
the file could not be reloaded.

To make the change by hand on Omarchy 3, append this to
`~/.config/hypr/bindings.conf`:

```ini
unbind = SUPER SHIFT, F
unbind = SUPER ALT SHIFT, F
bindd = SUPER SHIFT, F, File manager, exec, uwsm-app -- strata
bindd = SUPER ALT SHIFT, F, File manager (cwd), exec, uwsm-app -- strata "$(omarchy-cmd-terminal-cwd)"
```

On Omarchy 4, follow the steps below.

First inspect the active bindings and back up your user configuration:

```bash
omarchy menu keybindings --print | grep -i "file manager"
cp ~/.config/hypr/bindings.lua ~/.config/hypr/bindings.lua.bak.$(date +%s)
```

Append these overrides to `~/.config/hypr/bindings.lua`:

```lua
-- Use Strata instead of Nautilus for Omarchy's file-manager shortcuts.
hl.unbind("SUPER + SHIFT + F")
hl.unbind("SUPER + ALT + SHIFT + F")
o.bind("SUPER + SHIFT + F", "File manager", { launch = "strata" })
o.bind("SUPER + ALT + SHIFT + F", "File manager (cwd)",
  "uwsm-app -- strata \"$(omarchy-cmd-terminal-cwd)\"")
```

The stock shortcut is Super+Shift+F, not Ctrl+Shift+F. To support the Ctrl chord too, first confirm that it is not assigned to another action, then optionally append:

```lua
o.bind("CTRL + SHIFT + F", "File manager", { launch = "strata" })
```

Apply and validate the configuration:

```bash
hyprctl reload
hyprctl configerrors
omarchy menu keybindings --print | grep -i "file manager"
```

`hyprctl configerrors` should produce no errors. These user overrides survive Omarchy updates; do not edit files under `/usr/share/omarchy/`.

### Unlock encrypted volumes on Omarchy

On an Arch-based system, Omarchy included, with `udiskie` on `PATH`, the installer's **Encrypted-drive unlock** option sets this up, by default; `--without-udiskie-unlock` declines it. **Settings → General → DESKTOP INTEGRATION** includes **Unlock encrypted volumes**. Choose **Use Strata** so plugging in an encrypted drive opens Strata's password prompt instead of udiskie's dialog. **Restore default** returns udiskie to its previous configuration. Restoring also deletes the restore state in `~/.local/share/strata/udiskie-install/`.

On generic Arch, restore with `strata --uninstall-udiskie-unlock`; Settings for this row stays Omarchy-only.

The same setup is available unattended:

```bash
strata --install-udiskie-unlock
strata --uninstall-udiskie-unlock
```

This edits `~/.config/udiskie/config.yml` and records restore state in `~/.local/share/strata/udiskie-install/state.toml`. It is not a saved Strata preference. The Settings row appears only when Omarchy is detected and `udiskie` is on your `PATH`; the CLI flags are unattended and are not Omarchy-gated. An unattended install sets it up when `udiskie` is on `PATH`, and `--with-udiskie-unlock` requires it.

Setup rewrites `config.yml` with a managed header, keeps a backup of the
original file as `config.yml.bak` or `config.json.bak` under
`~/.local/share/strata/udiskie-install/`, sets udiskie's `event_hook` to a list
of the installed binary's absolute path followed by `--udiskie-hook {event}
{id_usage} {device_file} {id_uuid}`, sets `password_prompt: false`, and turns
off LUKS automount. When only `config.json` exists, setup converts it to
`config.yml`, and restore writes it back as JSON. On uninstall, when the
restored settings equal the original file's, Strata writes the original back
byte for byte, keeping comments and formatting; otherwise (or for setups made by
an earlier Strata version without a `.bak` backup) it rewrites the settings,
keeping your later edits and removing only Strata's (a rewritten `config.json`
ends with a newline). Uninstall also removes `~/.config/udiskie/` if install
created it and it is empty. Setup then restarts udiskie, or starts `udiskie
--automount --no-notify --no-tray` if none is running; restore restarts udiskie
only if it is running. If udiskie cannot be restarted, the command reports
"Saved the udiskie configuration. Restart udiskie or log out for it to take
effect." In Settings, **Use Strata** or **Restore default** shows that warning
as a non-error message until the next change on the row. The CLI install and
uninstall commands print their result and any restart warning in the system
locale (such as Hungarian under `LANG=hu_HU.UTF-8`), not the saved app language.
A `config.yml` that is a symlink or other non-regular file is refused with
"Refusing to replace non-regular udiskie configuration \<path>". Setup also
refuses a configuration that is not a YAML mapping, whose `program_options` is
not a mapping, whose `device_config` is not a list, or whose existing
`event_hook` or `password_prompt` is not a boolean, string, or list of strings.
It reports "Refusing to change udiskie configuration: …" and leaves the file
unchanged. Neither command installs or removes the `udiskie` package. **Use
Strata** shows only while the integration is not configured, and **Restore
default** only while there is something to restore. The Settings row's 2-second
availability poll runs only while Settings is open, so availability can lag up
to 2 seconds after opening Settings. In a `STRATA_INTEGRATIONS=package` build,
the row appears without Omarchy and without `udiskie` on `PATH`, showing only
its title and "The package that installed this build provides the udiskie unlock
hook. Configure udiskie in your system configuration as the package
documentation describes.", with no status line or buttons; `--install-udiskie-unlock`
and `--uninstall-udiskie-unlock` exit with status 1 and leave udiskie's
configuration unchanged, while `--udiskie-hook` still runs normally.

Without `udiskie` on `PATH`, or on a system that is not Arch-based, the
installer does not offer this step. On an Arch-based system without `udiskie` on
`PATH`, `--with-udiskie-unlock` exits with "--with-udiskie-unlock requires an
Arch-based system with udiskie on PATH." before any download. On a system that
is not Arch-based, it exits with "Non-interactive dependency installation
currently supports Arch-based systems only."


For an added encrypted volume, the hook runs `strata --unlock-volume DEVICE`, or
passes the volume's UUID when udiskie reports no device file. It ignores every
other event. `--unlock-volume` takes a device path or LUKS UUID and
opens Strata's password prompt for that volume. If the volume has not appeared
after 1 second, the window shows "Waiting for encrypted volume…" with **Cancel**.
After 8 seconds without a match it shows "The encrypted volume was not found",
and an unencrypted volume (including one already listed when the window opens)
shows "This is not an encrypted volume". Any other operand fails with "invalid
--unlock-volume operand", and combining it with file arguments fails with
"cannot combine --unlock-volume with file arguments"; with Strata already
running, either usage error prints to the invoking terminal's stderr and exits
with status 1.

### Connecting phones

Strata discovers and mounts phones through GIO/GVfs. The required phone backends
are optional and are not installed by `install.sh`. On Arch Linux or Omarchy,
install only the support you need:

```bash
# iPhone or iPad app documents (AFC):
sudo pacman -S --needed gvfs-afc usbmuxd
# Camera/PTP photo access, including compatible iPhones:
sudo pacman -S --needed gvfs-gphoto2
# Android (MTP):
sudo pacman -S --needed gvfs-mtp
```

Other distributions need equivalent GVfs AFC, gphoto2/PTP, or MTP backends;
package names vary.

- **iPhone/iPad:** unlock the device, connect it with a USB data cable, and accept
  **Trust This Computer** (enter the device passcode if requested). AFC can expose
  an app document-sharing view containing folders named after apps; this is not
  the photo library. For photos, install the gphoto2 backend and look for a
  separate camera/device entry with **DCIM**, if exposed by the phone. Accept any
  photo-access prompt. Photos stored only in iCloud may not be available over USB.
  Access depends on the iOS version and backend support; iOS does not expose
  unrestricted internal storage.
- **Android:** unlock the device, connect it with a USB data cable, and select
  **File transfer / Android Auto** or **MTP** in its USB preferences rather than
  charging-only mode. Accept any file-access prompt. Only storage exposed by the
  phone is available, not protected system files or private app data.

  On KDE Plasma, KDE's own MTP service (from `kio-extras`) competes with
  `gvfs-mtp` for the phone: whichever claims it first leaves the other seeing an
  empty volume. To give the phone to Strata, unplug it, run `pkill -x kiod6`
  (`kiod5` on Plasma 5), and plug it back in unlocked. **Settings → Diagnostics**
  warns when both are installed.

**DEVICES** in the sidebar lists the volumes GVfs reports, drives that need a
password before they show a volume, and mounts that have no listed volume. A
mount whose volume is already listed gets no second row. Mounts the system
hides do not appear, such as a Pacman cache subvolume mounted somewhere other
than your home folder, `/media`, or `/run/media/$USER`. **DEVICES** also leaves
out unmounted volumes held by the system: unmounted `loop` volumes that GVfs
does not mark for automount (such as a live system's root image) and unmounted
volumes whose device node refuses an exclusive open with `EBUSY` (such as a live
system's boot medium). Loops attached by the current user (such as with
`udisksctl loop-setup -f disk.iso`) and device nodes that fail exclusive open
with `EACCES` stay listed. Held volumes disappear once the off-UI-thread check
answers; device changes recheck every known device and rebuild only when an
answer changes. Plugging in, mounting, unmounting, or removing a device updates
it without a restart, and with nothing to list the DEVICES heading is hidden.
Clicking a mounted volume opens it. Clicking an unmounted volume mounts it, then
opens it. Right-clicking an unmounted volume on a removable drive offers
**Mount** when the system reports that the volume can be mounted. Cancelling its
password prompt shows no error. Any other failure, apart from a rejected
passphrase or a mount already in progress, shows "Unable to mount volume" with
Strata's reason for common typed GIO errors (such as permission denied or busy),
"The item is in use" for untyped failures containing "resource busy", "mount
point busy", or "target is busy" (ignoring case), and the backend text for other
untyped failures. When another program is already mounting the volume, Strata
shows "Connecting…" and waits up to 8 seconds, then opens the mount or starts
its own mount once.

Each volume row in **DEVICES** exposes its mount path as its accessible
description when mounted, or its device path (such as `/dev/sdb1`) when
unmounted. In the full-width sidebar, a drive's eject triangle tip aligns
directly under the expanded **DEVICES** chevron's tip at every text size; a
row's Lock or Unlock icon takes that eject column when shown alone, or sits one
action slot to the left beside an eject button. Hovering an eject, Lock, or
Unlock icon brightens it without drawing a pill while the row highlight extends
behind it to the row's right edge. Clicking an eject, Lock, or Unlock button
with the mouse leaves no focus ring, while tabbing to it with the keyboard draws
a single focus ring around the icon rather than the 24 px button.

After installing a backend, fully quit Strata (all windows) and reopen it.
Reconnect the unlocked phone if necessary, then click its entry under **DEVICES**.
The camera/PTP entry opens a single **Photos** view: files appear progressively
from storage/date folders, prioritizing newer date-folder names, without requiring
you to open each folder. The backend may finish a folder's metadata before
returning its first batch. This is
a virtual listing of JPEG, HEIC/HEIF, MOV, MP4, and recognized camera RAW files,
not a reorganization of the phone. Sidecars such as `.AAE` and other formats are
hidden only from this Photos view; their originals remain untouched and visible
in normal folder browsing. Duplicate filenames remain
separate files with their original locations; use **Copy path** or **Properties**
to distinguish their sources. Preview, copy, and delete act on those originals.
Deleting a photo removes only its row; a same-named photo from another folder
stays listed.
This is the USB-exposed collection, not iOS's Albums hierarchy. The current
backend does not provide album membership for a reliable Albums/Camera Roll split.

Camera batches yield to interface input and redraws. Photos sorts by **Device
order** by default: batches append in discovery order and are never re-sorted.
Device order appears in the sort menu only at a camera root, and there its
direction button is disabled ("Device order follows discovery; choose a sort
field to reverse its direction"). Choosing Name or Modified sorts the listing;
choosing Device order again reloads it in discovery order. The selected photo
stays selected while batches arrive. In List view, file-type grouping stays off
while Photos loads and while it is in Device order; your saved grouping setting
is kept.

Visible thumbnails load top to bottom while the scan runs and are reprioritized
after you scroll. A Photos view you have not scrolled stays at the top as
batches arrive. While loading, selection updates do not scroll List, Icons, or
Columns to the selected photo.

Discovery reads metadata, not every photo's contents. It skips symlinks, avoids
revisiting discovered directories, and preserves hidden-file filtering. Photos
keeps loading in batches until the whole exposed library is indexed, you navigate
away or refresh, or the device reports an error. There is no overall scan
deadline or fixed file, folder, or nesting limit. Refresh to rescan after a
phone-side change; not every device supports live change notifications.

Android MTP and iPhone app-document/AFC entries retain normal folder browsing.
For Android, open **Internal storage** (the label varies by device).

Still photos (including HEIC) and MOV/MP4 videos can use the preview pane or
Space quick preview directly from the phone, without a manual copy.
Strata first downloads a private temporary input for sandboxed decoding: up to
64 MiB in 30 seconds for images or 256 MiB in 60 seconds for videos, with at most
four staged inputs per process. Video playback waits for that download, then
reuses it for seeking and resizing. Closing or changing the preview cancels the
request; temporary files are removed after the player and its workers release
them. Remote PDFs, GIF images, audio, and video formats other than MOV and MP4
still need a local copy for preview. HEIC decoding requires an installed HEIC-capable image
decoder, such as ImageMagick with libheif. Camera/PTP thumbnails use small previews
provided by the camera, up to 1 MiB within 15 seconds, with sandboxed decoding; if the
camera cannot supply a thumbnail, Strata keeps the file icon instead of downloading
the original. Camera thumbnails are cached only in memory. See
[Remote previews](preview-sandbox.md#remote-still-image-previews)
for cleanup, caching, and sandbox details.

If the phone is missing, check the backend package, try another data cable or USB
port, and confirm the trust/file-transfer setting. On Arch/Omarchy, `lsusb` (from
`usbutils`) can confirm USB detection, but detection alone does not establish file
access. For iPhone/iPad, also check `systemctl status usbmuxd.service` while the
phone is connected. If the newly installed backend still is not discovered after
restarting Strata, log out and back in to refresh the desktop's GVfs services.

#### iPhone appears but photo storage is empty

Some recent iPhones can expose an empty camera/PTP store with libgphoto2 2.5.34,
even when unlocked, trusted, and holding locally stored photos. This is a known
[upstream libgphoto2 issue](https://github.com/gphoto/libgphoto2/issues/1254), not
necessarily an empty photo library or a Strata display problem. The backend
mishandles the folder-parent information returned by these devices.

Upstream libgphoto2 commit
[`9f5d4f9`](https://github.com/gphoto/libgphoto2/commit/9f5d4f9ca0a7f58bac7987180a48154ea07c090f)
fixes it. Use a distribution libgphoto2 update or backport containing that fix when
available. Merely reinstalling `gvfs-gphoto2` or restarting Strata will not fix an
affected libgphoto2 build. Strata's GVfs camera backend must load the corrected
library; setting library paths only for Strata may not affect the separately
launched GVfs process. Strata does **not** bundle or install the fix. Avoid replacing system libraries manually; any locally built workaround
should be isolated and reversible.

### Network shares

Press Ctrl+L, enter an address such as `smb://server/share` or `sftp://user@host:2222/path`, and press Enter. Strata uses GIO/GVfs and prompts for credentials when required. If GVfs does not respond within 2 seconds at launch, Strata still opens and prints "GVFS is unresponsive; using local filesystem and volume support for this session." Remote locations are then unavailable until you restart Strata with GVfs responding. Remote protocols need their GVfs backend installed; distributions split these up differently, so check yours for the SMB backend (`gvfs-smb` on Arch) and the SFTP backend (part of `gvfs` on Arch, `gvfs-backends` on Debian and Ubuntu).

When the backend needs credentials, an "Authentication required" dialog shows only
the fields it requests. For SMB that can be Username, Domain, Password, a
Registered user or Anonymous choice, and Password storage (Don't remember, Until
logout, Forever). Anonymous disables the credential and storage fields. Wrong
credentials reopen the dialog with "Those credentials weren’t accepted. Check …
and try again." Cancel or Escape returns to the previous location with no error and
no history entry.

To connect without typing in the location bar, right-click **Network** in the
sidebar and choose **Connect to server…**. Enter the address under **Server
address** and click **Connect**; tick **Pin to sidebar** to keep the location
under **PINNED**. Errors such as an unknown host appear under the address, and
the dialog stays open. The file chooser's sidebar has no **Network** row.

The sidebar's **Network** place opens `network:///`, which lists the hosts and
shares GVfs discovers; its column heading and breadcrumbs read "Network". With
**Watch network folders** on, the default, open folders on network shares are
checked every few seconds while a window shows them, and re-read when another
computer changed them. At `smb://host/`, opening a share mounts it if needed. A
mounted SMB, SFTP, FTP, FTPS, WebDAV (`dav://` or `davs://`), AFP, or NFS share
(matching the scheme case-insensitively) appears under **DEVICES** with a
network icon and no eject button; its menu offers **Properties** and
**Disconnect**, and a failed disconnect shows "Unable to disconnect". After
restarting `gvfs-daemon.service` and remounting, a share still appears once
under **DEVICES** and **Disconnect** unmounts the live mount (mounts of the same
share under different user names keep separate rows). An `smb://` address
without its backend fails with a message naming `gvfs-smb` or `gvfs-backends`.
An unknown host, refused connection, timeout, or unreachable host each shows its
own message, including generic mount failures ending in "Connection refused",
"Connection timed out", "No route to host", or "Network is unreachable" (in
English or the process locale, after `:` or `：`), such as GVfs-SMB errors. An
SFTP mount failing with GVfs's "Connection failed" (such as when the server
stops during sign-in) shows "The connection to the host failed. Check that the
server is running, then try again." without reopening sign-in. Untyped opening
or listing errors naming refused credentials show "Permission denied", and
unclassified GIO errors on URI locations show "An unexpected system error
occurred" (sanitized backend details go only to the DEBUG log). Remote entries
keep their URI, never a `/run/user/…/gvfs` path. Column headings, peek headings,
and breadcrumbs show percent-decoded remote names—such as "My Share" for
`My%20Share`, or the decoded host such as "höst" (not punycode) at a server
root—and never show a URI's query or fragment. When a remote backend omits
`standard::content-type` (as GVfs SMB does for files like `.md`, `.py`, and
`.json`), Strata falls back to `standard::fast-content-type`.

SFTP accepts password and SSH-key authentication. Encrypted keys can be unlocked in your SSH agent; if GVfs asks Strata for a key passphrase or host-key decision, Strata presents the request without deciding for you. Trust questions from SMB, other remote schemes, and devices appear in GTK's standard question dialog, not Strata's own. See [SFTP locations](remote-sftp.md).

## Release channels

<!-- node: app/updates/release-channels -->
<!-- node: app/updates -->
<!-- node: app/updates/package-managed, Checking -->

Strata defaults to the **Stable** channel. Builds compiled with `STRATA_UPDATER=disabled` omit **Settings → Updates** and automatic checks altogether. For release binaries and source builds, only final tagged releases are offered, and a Stable install never receives, sees, or is notified about a prerelease. Package-managed installs follow their package source instead (see [Package-managed installations](#package-managed-installations)). Stable offers a release only when its tag has no prerelease suffix and GitHub does not mark it as a prerelease. A saved channel value Strata does not recognize is read as Stable.

Strata checks for updates automatically by default: each time it starts, once its first window opens, and again when a window or **Settings → Updates** opens if no check has completed in the last 24 hours. Turning **Check for updates automatically** back on, or changing the channel, also runs a check. The check asks the update source for your installation: GitHub for release binaries and source builds, the AUR for AUR packages, the Omarchy package repository for Omarchy packages, or the local pacman sync database for other pacman packages. When a newer version is found, Strata also fetches that release's details from GitHub. Turning the switch off stops the automatic checks, discards the result of an automatic check still running, hides any update notice already shown, and locks the channel. **Check now** still checks on demand, and the Updates page's release-notes card asks GitHub for the current version's notes when they are not already cached. The installed version's notes are fetched once per tag and kept in `~/.cache/strata/release-notes.toml`. Strata never downloads or installs an update without your confirmation.

For release binaries and source builds, the first automatic check of a session
always asks GitHub. Later automatic checks, and the check run by turning
automatic checks on, reuse a result under 6 hours old for the same channel,
stored in `~/.cache/strata/update-check.toml`, and
**Check now** always asks GitHub. Checks send the cached ETag in
`If-None-Match` and reuse the cached release list on `304 Not Modified`.
Package-managed installs skip this cache and
query their package source on every check. A GitHub 403 or 429 reports "GitHub
API rate limit reached", and any other HTTP error reports "GitHub API returned
HTTP N". A request that gets no response, for example when you are offline,
reports "Network request failed:" followed by the cause.

### Update status and notices

- Before a check, the **Settings → Updates** status row reads "Version X",
  adding the build kind, such as "Release candidate", for a prerelease build.
- After a check it reads "Strata is up to date", "An update is available", or
  "Couldn't check for updates". A failure shows its reason and a "View releases
  on GitHub" link; a check whose worker ends without a result fails with "An
  unexpected system error occurred".
- **Settings → Updates** opened after the startup check completed shows that
  result directly, without needing **Check now** or another request. When a
  startup or manual check completes, every open **Settings → Updates** row
  updates with its result; clicking **Check now** in one window leaves other
  windows' rows unchanged until the new result arrives. Turning automatic checks
  on or off, or changing the channel, resets open rows (except any mid-check or
  installing) to "Check for updates" and **Check now**. On a pacman or Omarchy
  install whose saved preference is Preview or Nightly, a startup offer still
  shows on the Updates row with its package-managed action (such as **Check
  again** on pacman).
- An available update shows its notes inline, titled "Available release · vX"
  with its change count and publication date.
- **Release notes** holds a collapsed "What's new in vX" expander for the
  installed version, showing "Loading release notes…" until they arrive.
  Without a GitHub release for that tag, its summary reads "Release notes
  unavailable for this build", the expander reads "Release notes are unavailable
  because this version's tag was not found.", and a **View on GitHub** link
  appears; that "not found" answer is cached for 6 hours (rechecked immediately
  if the cached timestamp is in the future), while other failed requests are not
  cached and retry on the next visit. A failed request reads "Couldn't load
  release notes: \<reason>".
  Empty notes, or notes holding only HTML comments, read "No release notes were
  provided for this release."
- Notes show headings, paragraphs, lists, code, and rules. Images, tables, and
  block quotes are left out, and raw HTML other than comments, such as
  `<b>x</b>`, shows as text.
- HTML comments in notes are hidden, whether inline or spanning several lines.
  A body starting with GitHub's `<!-- Release notes generated … -->` comment
  shows from its first heading. When a comment starts a line, any text after
  `-->` on its closing line is hidden with it; an inline comment hides only
  itself. A comment that is never closed hides the rest of the notes.
- An available update shows a notice in the sidebar of every window, including
  windows opened later. Clicking it opens the update dialog, titled "Strata vX is
  available", with "Installed vA → Available vB", the notes under "What's new",
  a "View release on GitHub" link, and an action button: **Download update**
  for in-place installs, **Open Omarchy Update** on Omarchy, **Open AUR Update**
  or **View on AUR** for an AUR package, and **Close** for a pacman install. If
  the release has no notes, or only HTML comments, the dialog reads "No release
  notes were provided. Review this release on GitHub before continuing."

To try upcoming changes early, choose a channel in **Settings → Updates**. While automatic checks are off, the **Release channel** row, its choice, and its menu-button toggle are all insensitive, including to assistive technology; on an in-place install, all three become sensitive again without reopening Settings when automatic checks are turned back on. On a marker-based package install, turning automatic checks back on restores only the row itself—its choice and menu-button toggle stay insensitive even with automatic checks on. **Preview** receives stable releases plus alpha, beta, and release-candidate builds, but not nightlies. **Nightly** receives every recognised build, including nightly development builds. For release binaries and source builds, a Stable check reads only GitHub's latest release; Preview and Nightly checks consider the 30 newest releases. The update dialog and release notes always identify the exact build kind.

When a prerelease installation selects **Stable**, the Updates card immediately offers the newest stable release as the channel target—even when that requires a semantic downgrade—and labels the action **Return to stable**. Preview and Nightly selections use the same card for ordinary forward updates, so channel changes never create a separate competing rollback card.

Strata offers only tags of the form `MAJOR.MINOR.PATCH`, with an optional
leading `v`, optionally followed by `-alpha.N`, `-beta.N`, `-rc.N` (N ≥ 1), or
`-nightly.YYYYMMDD[.N]`. Drafts and releases
without your architecture's archive are never offered. Outside Return to stable,
only a newer build is offered; for one version, nightly ranks below alpha, beta,
rc, then the final release. A Preview user on `0.5.0-rc.2` is offered `0.5.0`.

**Return to stable** applies only to in-place installs. Its status reads "Stable
channel target: vX", the download reads "Downloading stable release…", and
success reads "Stable release installed — restart to apply".

Changing the channel clears the sidebar notice in every window and re-checks
every open Updates page, except one that is installing or waiting to restart. An
open update dialog whose build the new channel excludes reads "This build is no
longer offered on your update channel — check for updates again.", and its button
becomes **Close**. **Install update** on an offer the current channel excludes
runs a new check instead. A release chosen from **Install a specific release**
is withdrawn the same way when the new channel excludes its build kind.

A prerelease offer shows its build kind as a badge in its notes and in the update
dialog, which also lists Channel, Tag, Commit, and Published. A chosen release
always shows those rows, since it may be a rollback.

### Install a specific release

On an in-place install, **Install a specific release** in **Settings → Updates**
lists releases to roll back or switch to:

- The list shows the releases the channel offers, newest first, including
  releases older than the installed build. Stable lists only stable releases,
  Preview adds alpha, beta, and release-candidate builds, and Nightly lists every
  build kind. Two releases with the same version appear once.
- It keeps only releases with this architecture's archive,
  `strata-update-manifest.json`, and `strata-update-manifest.signatures.json`, so
  releases before `v0.22.0-nightly.20261005` are left out.
- Strata reads GitHub's releases in pages of 100, and stops after a page shorter
  than 100, a page whose last release is unsigned, or 5 requests, so releases
  older than the 500 newest are not listed. A failed page fails the whole list;
  no partial list is shown.
- Choosing a release opens the update dialog for it, titled "Install Strata vX",
  with "Installed vA → Selected vB", its notes under "What's new", and "Review
  the release notes before installing this release." **Install release** installs
  it through the same verified flow as an update, even when it is older.

See [Releasing](https://github.com/lgse/strata/blob/v1.2.2/docs/releasing.md) for the tag grammar these channels rely on and, for maintainers, how a release candidate is cut and promoted.

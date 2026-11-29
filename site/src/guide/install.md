---
nodes: [app/packaging, app/packaging/installer, app/packaging/aur, app/updates, app/updates/install, app/updates/package-managed, app/updates/release-channels, integration/file-manager-interface, integration/portal-file-chooser, integration/portal-file-chooser/setup]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Install and integrate

Install Strata with one command, then choose how much of your desktop it
handles. The recommended setup enables every supported integration; each is
optional and reversible.

## Install interactively or unattended

<!-- node: app/packaging/installer -->
<!-- node: app/packaging/aur, Packages -->
<!-- node: app/packaging, Version -->
<!-- node: app/packaging, Nix -->

Run the installer as your normal user:

```bash
curl -fsSL https://raw.githubusercontent.com/lgse/strata/main/install.sh | bash
```

It needs x86_64 or aarch64 and glibc 2.39 or newer. Pick **Install Strata
(recommended)** for every integration your system supports, or **Customize
installation** to uncheck some:

| Option | Offered | Decline unattended with |
| --- | --- | --- |
| **Application launcher** | Always | `--without-desktop-entry` |
| **Default file manager** | Always | `--without-folder-association` |
| **Open file location** | Always | `--without-file-manager` |
| **Open and Save dialogs** | Always | `--without-file-chooser` |
| **Windows network shares** | Arch-based, when `gvfs-smb` is missing | `--without-smb` |
| **Camera RAW support** | Arch-based, when a RAW decoder is missing | `--without-raw` |
| **Omarchy file-manager shortcuts** | Omarchy 3 or 4 | `--without-omarchy-keybinds` |
| **Encrypted-drive unlock** | Arch-based, with `udiskie` installed | `--without-udiskie-unlock` |

**Default file manager** also selects the launcher and **Open file location**.
The installer verifies the release signature, installs missing packages with
`sudo pacman` on Arch and Omarchy, and installs `~/.local/bin/strata`. On other
distributions it lists the libraries to install yourself, then asks to confirm.

On Arch or Omarchy, `--non-interactive` installs every supported integration
without prompts; add `--without-*` flags to omit any:

```bash
curl -fsSL https://raw.githubusercontent.com/lgse/strata/main/install.sh \
  | bash -s -- --non-interactive --without-file-chooser --without-smb
```

Unattended package installs need passwordless sudo or cached credentials, and
refuse to replace an existing binary. Run with `--help` for every flag, or rerun
without flags to add integrations later.

Run `~/.local/bin/strata --version` to confirm. If `~/.local/bin` is not on
PATH, add it to run `strata` by name. If previews or drives fail, open
**Settings → Diagnostics** and click **Run** to see what is missing.

On Nix or NixOS, run `nix profile add github:lgse/strata`. AUR packages are not
yet published.

## Add Strata to your launcher

<!-- node: app/packaging, Desktop entry and icon -->
<!-- node: app/packaging/installer, Desktop integrations -->

**Application launcher** puts Strata in your launcher, with its icon. The
installer writes
`~/.local/share/applications/io.github.lgse.Strata.desktop` and the icon under
`~/.local/share/icons/hicolor`. To add it by hand, see
[Desktop entry](../reference/install.md#desktop-entry).

## Make Strata the default file manager

<!-- node: integration/portal-file-chooser/setup, Settings row -->
<!-- node: app/packaging/installer, Omarchy keybinds -->
<!-- node: integration/file-manager-interface, Activation and installation -->

The recommended install does this. To set it up later, press Ctrl+, and open
**Settings → General → DESKTOP INTEGRATION**. The **System file manager** row
lists **Open and Save dialogs**, **Opening folders**, **Reveal in File
Manager**, and, on Omarchy, **Keyboard shortcuts**. Close open file dialogs,
then click **Complete setup**. On Omarchy, Super+Shift+F and Super+Alt+Shift+F
then open Strata instead of Nautilus. **Restore default** undoes it. Store-based
packages such as Nix configure these integrations in your system configuration
instead.

To set these up by hand, see
[Usage and desktop integration](../reference/install.md#usage-and-desktop-integration).

## Use Strata as the system file chooser

<!-- node: integration/portal-file-chooser/setup, Portal installation -->
<!-- node: integration/portal-file-chooser, Requests -->

Strata can draw portal Open and Save dialogs for local files. The recommended
install enables this and restarts the portal service, so close open file dialogs
first. **Complete setup** also enables it. Your current chooser stays the
fallback, and **Restore default** brings it back.

To switch only the chooser by hand, see
[Per-user installation](../reference/portal-file-chooser.md#per-user-installation).

## Keep Strata up to date

<!-- node: app/updates, Builds without the updater -->
<!-- node: app/updates, Checking -->
<!-- node: app/updates/install, Starting -->
<!-- node: app/updates/release-channels, Channels -->
<!-- node: app/updates/release-channels, Release list -->
<!-- node: app/updates/package-managed, Settings and actions -->

Strata checks for updates automatically. When one exists, click the sidebar's
**Update available** notice to read the notes and click **Download update**, or
use **Check now** and **Install update** in **Settings → Updates**.

Strata verifies the release signature, replaces the binary, and restarts,
restoring the previous build if the new one fails to start.

To try builds early, set **Release channel** to **Preview** (alpha, beta, RC) or
**Nightly** (daily builds). Switching a prerelease back to **Stable** offers
**Return to stable**. To roll back or switch builds, use **Install a specific
release** and click **Install release**.

Package-managed installs never replace themselves: Strata offers **Open Omarchy
Update**, **Open AUR Update** (**View on AUR** without a helper), or a full
system update. Builds compiled without the updater (such as Nix) omit
**Settings → Updates** altogether.

**Full detail:** [Installation and desktop integration](../reference/install.md),
[System file chooser](../reference/portal-file-chooser.md),
[Signed updates](../reference/signed-updates.md)

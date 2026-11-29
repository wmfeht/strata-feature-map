---
proposed: {page: reference/install.md, section: Installation}
nodes: [app/packaging/fedora]
reason: Fedora COPR installation (@lgse/strata and @lgse/strata-preview), package dependencies, RAR/updater omissions, and inactive FileManager1 template shipped in v1.2.2 and are not yet covered in reference/install.md or guide/install.md. Add app/packaging/fedora to reference/install.md (and guide/install.md) in site/pagemap.yaml, drop it from site/unguided.yaml, and merge under Installation (and note COPR beside AUR in "Open file location" from other applications).
release: v1.2.2
---

### Fedora (COPR)

Fedora on `x86_64` or `aarch64` can install Strata from COPR, which builds the
package from source. Enable the stable repository and install with `dnf`:

```bash
sudo dnf copr enable @lgse/strata
sudo dnf install strata
```

For alpha, beta, and release-candidate builds as well as stable releases, enable
`@lgse/strata-preview` instead. Enable only one of the two repositories; stable
releases are published to both projects so the preview channel never lags behind
the latest stable release. Nightly builds have no COPR package, and prerelease
RPM versions replace `-` with `~` (such as `1.3.0~rc.1`) so RPM orders them
before the final release.

- **Updates:** the COPR package compiles with the in-app updater disabled
  (`STRATA_UPDATER=disabled`) and has no **Settings → Updates** page. Updates
  arrive through ordinary system updates with `dnf`.
- **RAR archives:** the package is built without RAR support
  (`--no-default-features`) because COPR accepts only software under
  Fedora-allowed licenses.
- **Dependencies:** the package requires `bubblewrap`, `gvfs`,
  `hicolor-icon-theme`, and `xdg-utils`, and recommends `/usr/bin/ffmpeg`,
  `dcraw`, `ffmpegthumbnailer`, `gstreamer1-plugin-libav`,
  `gstreamer1-plugins-good`, `gvfs-smb`, `ImageMagick`, `LibRaw-samples`,
  `squashfs-tools`, and `xdg-terminal-exec`. Codec-dependent previews use
  whichever FFmpeg is installed: Fedora's `ffmpeg-free`, or `ffmpeg` from RPM
  Fusion for broader format coverage.
- **Desktop integrations:** runtime integration installers stay enabled. The
  package installs no file under `/usr/share/dbus-1`; its `FileManager1` service
  ships as the inactive template
  `/usr/share/strata/io.github.lgse.Strata.FileManager1.service`, which you can
  enable through Settings or copy into `~/.local/share/dbus-1/services/` (as for
  AUR packages).
- **Version identity:** `strata --version` and **Settings → Diagnostics** report
  the packaged release tag and commit as a release-archive build does.

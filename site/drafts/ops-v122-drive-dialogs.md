---
proposed: {page: new}
nodes: [devices/volumes/drive-dialogs]
reason: The Archives reference names devices/volumes/drive-dialogs but covers only the format progress card. In v1.2.2, Properties added focus, subtitle, fstab filesystem, and Unmount-button behavior, and Lock gained UDisks2 LUKS container locking. Merge with ops-drive-dialogs.md into a Drive dialogs reference page or a section beside Mount, unlock, and eject drives.
release: v1.2.2
---

Raw material for a "Drive dialogs" reference page (combining with the earlier
drive-dialogs draft), or a section under Remote and devices.

## Properties

- Properties opens with focus on **Set label** when the device can be labelled,
  otherwise on **Close**. Pressing Enter as Properties opens never ejects,
  unmounts, or formats the device, including on fixed and mount-only targets.
- When a Strata display label is saved, the Properties subtitle shows that label
  instead of the system name and follows label changes while open.
- For an unmounted `fstab` volume that `lsblk` cannot probe, **Filesystem**
  shows the type declared in `fstab` (such as `FAT32` for `vfat`, `Unknown` for
  `auto`, `none`, or blank, or the type as written for unrecognized types such
  as `fuse.sshfs`).
- The footer's release button reads **Unmount** when the device row offers only
  Unmount, otherwise **Eject**.

## Container lock

- When **Lock** has no stoppable drive (such as an internal LUKS volume), Strata
  finds the LUKS container from the volume's device path (including an open
  cleartext mapping), then from its LUKS UUID, and calls UDisks2
  `Encrypted.Lock` only on a block that exports the `Encrypted` interface.
- Locking a container that is already closed succeeds without calling
  `Encrypted.Lock`.
- A LUKS UUID shared by several blocks (as on cloned disks) matches none; a
  unique device-path match still locks.
- With no unique device-path or UUID match, Lock shows "Could not identify the
  drive's block device".
- A mapping opened by another user or through `fstab` asks for polkit
  authorization; dismissing the prompt shows no error.
- Any other UDisks2 or D-Bus failure (such as a `udisksd` restart while reading
  `CleartextDevice`) shows its error message without the D-Bus error prefix.

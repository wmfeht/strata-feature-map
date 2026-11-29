---
nodes: [remote/file-providers, remote/file-providers/network-locations, devices/volumes, devices/volumes/camera, devices/volumes/encrypted, devices/volumes/release]
reviewed_at: ed544cf3bbb3968299ed8223148a65823739d48f
---

# Remote and devices

Open network shares, SFTP servers, phones, cameras, and USB drives beside your
local files. Strata mounts them through GIO/GVfs on demand.

## Open an SMB share

<!-- node: remote/file-providers -->
<!-- node: remote/file-providers/network-locations, Mounting and sign-in -->
<!-- node: remote/file-providers/network-locations, Sidebar -->
<!-- node: remote/file-providers/network-locations -->
<!-- node: remote/file-providers/network-locations, Failures -->

On Arch or Omarchy, install the SMB backend first:

```bash
sudo pacman -S --needed gvfs-smb
```

Press Ctrl+L, type `smb://server/share`, and press Enter to mount and open it.
Or right-click **Network**, choose **Connect to server…**, enter the address,
and tick **Pin to sidebar** to keep it under **PINNED**.

When prompted, **Authentication required** shows only requested fields such as
**Username**, **Domain**, and **Password**. For guest access, pick **Anonymous**
under **Connect as**. **Password storage** defaults to **Don't remember**;
**Until logout** or **Forever** saves via your keyring. Click **Connect**.

To browse instead, click **Network**, then a host and share. Mounted shares
appear once under **DEVICES**; right-click and choose **Disconnect** when done.

## Connect over SFTP

<!-- node: remote/file-providers/network-locations, SFTP -->
<!-- node: remote/file-providers/network-locations -->
<!-- node: devices/volumes, Network shares -->

Press Ctrl+L or use **Connect to server…**:

```text
sftp://host/path
sftp://user@host/path
sftp://user@host:2222/path
```

These connect as your local user on port 22, as `user`, and on port 2222.

With a key in an SSH agent, or an unencrypted key, Strata opens the folder
without prompting. Load an encrypted key first:

```bash
ssh-add ~/.ssh/id_ed25519
```

Otherwise Strata prompts for a password, or **Passphrase required** when GVfs
asks for your key's passphrase. Mounted SFTP shares also appear once under
**DEVICES** with **Disconnect**.

## Trust a host key

<!-- node: remote/file-providers/network-locations, SFTP -->

On first connection, or when a server's key changes, **Verify server identity**
repeats the backend's question and buttons; Strata never answers for you.

Verify the fingerprint with the server administrator first—a changed key can
mean interception. Decline with the rejecting button or Escape to return.

## Connect a phone or camera

<!-- node: devices/volumes, Discovery -->
<!-- node: devices/volumes/camera, Photos view -->
<!-- node: devices/volumes/camera, Order -->
<!-- node: devices/volumes/camera, Thumbnails and scrolling -->

Phone backends are optional. On Arch or Omarchy, install what you need:

```bash
# iPhone or iPad app documents (AFC):
sudo pacman -S --needed gvfs-afc usbmuxd
# Camera/PTP photo access, including compatible iPhones:
sudo pacman -S --needed gvfs-gphoto2
# Android (MTP):
sudo pacman -S --needed gvfs-mtp
```

Quit and reopen Strata, unlock the phone, and connect a USB data cable. Accept
**Trust This Computer** on iPhone, or pick file transfer on Android, then click
the phone under **DEVICES**.

Camera entries open a flat **Photos** view of every JPEG, HEIC, MOV, MP4, and
recognized RAW file. Android and iPhone app-document entries browse as normal
folders.

Good to know:

- Photos lists files in discovery order; choose **Name** or **Modified** in the
  sort menu to reorder.
- Copy, preview, and delete act on the originals on the phone.
- Thumbnails use the camera's previews; without one, the file keeps its icon.
- Some iPhones show an empty photo store until libgphoto2 is updated.

## Mount, unlock, and eject drives

<!-- node: devices/volumes, Discovery -->
<!-- node: devices/volumes, Mounting -->
<!-- node: devices/volumes/encrypted, Unlocking -->
<!-- node: devices/volumes/encrypted, Locking -->
<!-- node: devices/volumes/release, Releasing -->
<!-- node: devices/volumes/release, Outcome -->

Drives appear under **DEVICES**, grouped by physical drive with dividers;
unmounted system loops and busy volumes are hidden, and mounted network shares
follow last. Click an unmounted volume to mount and open it.

Click a locked volume or its lock button, then enter the passphrase in
**Passphrase required**. To lock it, click the open-lock button or choose
**Lock**; Strata unmounts it and closes the LUKS mapping on internal disks as
well as removable drives. If saved, **Forget saved password?** offers **Forget
and lock**.

Click the eject button, or right-click and choose **Eject** (**Unmount** when
eject is unsupported). Strata moves open tabs off the drive and flushes writes
first; unplug once the row's spinner stops without error. A slow release opens
a progress window (**Hide** keeps it running) and shows **Safe to remove** when
an eject finishes.

**Full detail:** [SFTP locations](../reference/remote-sftp.md),
[Installation and desktop integration](../reference/install.md)

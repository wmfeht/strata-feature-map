---
proposed: {page: new}
nodes: [devices/volumes/drive-order]
reason: Sidebar DEVICES drive grouping, dividers, system sort-key order, natural name ordering, and tie-breaking shipped in v1.2.2 and have no section on any reference page (compare the existing place-sidebar.md draft for Sidebar and places). Promote into a Sidebar and devices reference page (or add to guide/remote.md) after adding devices/volumes/drive-order to site/pagemap.yaml and dropping it from site/unguided.yaml.
release: v1.2.2
---

## Drive grouping in Devices

Under **DEVICES** in the sidebar, rows are grouped by physical drive rather than
following the raw order reported by the volume monitor:

- **Groups and dividers:** volumes belonging to the same physical drive always
  sit together, including a password-protected drive with no listed volume or a
  volume-less mount on that drive. A horizontal divider separates each group
  from the next in both the full sidebar and the collapsed icon rail, with no
  divider above the first group or below the last.
- **Section order:** physical drives come first, followed by a single group of
  rows with no parent drive, followed by a single group of mounted network
  shares. A pending-release stand-in for a device that is no longer listed sits
  after every group with no divider before it.
- **Drive order:** physical drives follow the backend's system sort key (for
  example, udisks ranks fixed disks ahead of removable and hot-plugged drives).
  Drives without a sort key follow all drives that have one. Two drives sharing
  the same display name (such as two "External USB 3.0" disks) remain separate
  groups.
- **Order within a drive:** rows inside each group sort in natural order by
  their system device name (for example, `2TEUI`, `Guoxue`, `T2ERP`). Volumes
  sharing the same system name (such as two "129 GB Volume" partitions on
  `/dev/nvme0n1p2` and `/dev/nvme0n1p10`) break ties by device identity so their
  order stays stable across refreshes (`p2` before `p10`). Renaming a row with
  **Set label…** keeps its position at the next refresh because sorting uses the
  system name rather than the custom label.

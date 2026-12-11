# What Btrfs brings to UrBackup

[Deutsch](../de/btrfs.md) · [Overview](README.md) · [Backup](backup.md)

UrBackup supports a dedicated backup mode for Btrfs. Each file backup on the NAS can be stored in its own **subvolume**. That gives recovery points separate file trees while their unchanged data blocks can be shared within the same filesystem. [UrBackup manual on Btrfs](https://www.urbackup.org/ServerAdminGuide-v2.5.x.pdf#page=35)

![Two Btrfs recovery points share blocks A, C, and D. The newer point contains B′, while the older point still refers to B.](../bilder/en/btrfs.png)

## Incrementals reuse existing data blocks

For an incremental file backup, UrBackup can start from the previous point. Btrfs creates a snapshot that shares the existing data blocks. UrBackup then applies new, changed, and removed files to the new point. The earlier point remains fully readable through its own snapshot. [UrBackup manual on snapshot-based backups](https://www.urbackup.org/ServerAdminGuide-v2.5.x.pdf#page=35)

This is called **copy-on-write**. In the diagram, both points reference A, C, and D. When B changes, its new form B′ uses additional storage. B remains available to the earlier point. An old block’s space can be reclaimed when its final reference is gone. [Btrfs documentation on subvolumes and snapshots](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html)

## What this means in practice

| Benefit | Practical effect |
| --- | --- |
| Less duplicated data on the NAS | Similar recovery points can share much of their content. Each point still appears as a regular file tree. |
| Faster start for incrementals | Btrfs can use the previous file tree as a starting point. UrBackup can then concentrate on the changes. |
| Raw-CoW images | Supported image backups can build on one another and share unchanged areas. A recovered image can be opened in read-only mode to access individual files. |
| Optional Btrfs compression | The filesystem can transparently compress suitable data. The savings depend on the stored content and the volume settings. |

[UrBackup manual on Btrfs and Raw-CoW](https://www.urbackup.org/ServerAdminGuide-v2.5.x.pdf#page=35) · [Btrfs documentation on compression](https://btrfs.readthedocs.io/en/stable/Compression.html)

## Three different sizes

1. **Logical size of a recovery point.** This is the amount of data visible when looking at the complete file tree or image. A single block can contribute to the logical size of several points.
2. **Space occupied on the NAS.** Shared blocks occupy physical space only once within that filesystem. Btrfs compression can reduce their footprint further.
3. **Cloud upload size.** The first full baseline sends the data needed for reconstruction. Subsequent runs send the relevant delta and server state, with any compression savings and storage metadata accounted for. Total pCloud usage also includes older recovery points and their baselines.

These figures answer different questions. Physical usage matters for capacity on the NAS. The amount of data to send is the main factor for the next cloud upload duration.

## Why keep a copy in pCloud as well?

A local snapshot is quick to access and shares the hardware with its source. The encrypted pCloud copy provides a separate place to rebuild from if the NAS or its storage fails. Btrfs helps with both jobs. It makes local points space-efficient and can describe their changes for offsite storage once a baseline exists. [Btrfs documentation on snapshots](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html) · [Btrfs documentation on transfers](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

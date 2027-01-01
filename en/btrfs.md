# What Btrfs brings to UrBackup

[Home](../README.md) · [Overview](README.md) · [Deutsch](../de/btrfs.md) · **0.15.0 R5**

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

## Four measurements for four questions

1. **How large is a backup?** The logical size describes the visible file tree or disk image. One block can contribute to the logical size of several points.
2. **How much space does the NAS use?** Shared blocks occupy space only once within the filesystem. Btrfs compression can reduce the footprint further.
3. **How much data will the next run send?** This depends on the baseline or deltas required, the matching server state, compression during upload and supporting metadata.
4. **How much space does urBackHive occupy in pCloud?** This includes retained cloud data, older baselines still in use and incomplete uploads. A shared baseline counts once within a destination.

## Why two nearly full bars can be fine

Open **Btrfs & Speicher** (Btrfs and storage). Start with the measurement time and **Frei laut Btrfs** (estimated free space) for the whole volume. The detail bars use different scales. They show usage within space Btrfs has already assigned to file data and to metadata such as file names and directory entries.

![Example with 1,000 GiB. The volume is 40 percent full. Data uses 392 of its allocated 400 GiB, metadata 8 of 10 GiB. A further 590 GiB is unallocated.](../bilder/en/space.png)

In this simplified example with a single copy of each block, **400 GiB is in use**. The allocated 410 GiB has 10 GiB left. A further 590 GiB is a **shared reserve** that Btrfs can use to grow either area. The estimate of 600 GiB free already includes the 590 GiB. Adding the two figures would count the reserve twice. Duplicate metadata and other storage profiles can change the amount available. Use the filesystem estimate for planning. [How Btrfs reports space](https://btrfs.readthedocs.io/en/latest/btrfs-filesystem.html)

| What you see | What to do |
| --- | --- |
| Ample reserve, recent reading, no device errors | Check the trend. High percentages on the detail bars alone are normal in this situation. |
| Little free space or a rapidly shrinking reserve | Check other applications and snapshots on the volume. Allow room for the next backup and for recovery. |
| Stale measurement or device errors | Refresh the reading. Expand the error counters and compare them with NAS logs. Investigate new or rising counts even if space is plentiful. |

The forecast covers the **entire volume**. It needs at least three daily readings and rising usage. urBackHive warns below 10% free space or with fewer than 14 days of estimated capacity left. The compression report's **Referenced** figure counts shared data more than once. Compare **Uncompressed** and **Disk usage** for the same set of files to see compression savings.

## Read pCloud usage

Select **urBackHive in pCloud** on the dashboard. Under **Btrfs & Speicher**, each destination shows the measurement time, file count and space used by data segments, separate file indexes, manifests and signatures. The latter describe the recovery points and allow them to be verified. The adjacent figure shows usage across the entire pCloud account.

**Example.** An account holds 120 GiB, of which 50 GiB belongs to a single urBackHive destination. The remaining 70 GiB belongs to other content. If today’s upload adds 2 GiB and retention frees 1 GiB, the active backup set grows to 51 GiB.

The active backup total excludes trash, older file revisions and unrelated files. Compare multiple destinations separately because their folders can overlap. Check the timestamp. If a measurement fails, the last successful reading may still be visible. **Unavailable** means there is no reading.

[How retention works](backup.md#the-baseline-later-runs-and-retention) · [Low space warnings](maintenance.md#check-the-cloud-inventory)

## Why keep a copy in pCloud as well?

A local snapshot is quick to access and shares the hardware with its source. The encrypted pCloud copy provides a separate place to rebuild from if the NAS or its storage fails. Btrfs helps with both jobs. It makes local points space-efficient and can describe their changes for offsite storage once a baseline exists. [Btrfs documentation on snapshots](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html) · [Btrfs documentation on transfers](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

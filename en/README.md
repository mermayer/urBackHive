# urBackHive overview

[Home](../README.md) · [Deutsch](../de/README.md) · **0.15.0 R5** · Rescue 0.7.0

**UrBackup** backs up your computers. **urBackHive** runs on the NAS and keeps an encrypted copy in pCloud. **urBackHive Rescue** is the Windows recovery application. With the right credentials and key you can read from pCloud even if the NAS fails. Without internet access, you need an offline copy prepared in advance.

[First backup](backup.md) · [Devices and safeguards](devices.md) · [Alerts](maintenance.md) · [Rescue for Windows](rescue.md) · [Boot media](recovery-media.md)

## How UrBackup works

UrBackup is open-source backup software with a central server and a client on each protected computer. The server can run on a NAS, for example. It schedules backups, associates each one with its computer, and manages backup storage. Its web interface brings together recent backups, active jobs, statistics, and errors across computers. [UrBackup feature overview](https://www.urbackup.org/features.html)

![Clients on the left capture files and supported volumes. The UrBackup server in the middle schedules and catalogs backups. File versions and images are kept in backup storage on the right.](../bilder/en/urbackup-workflow.png)

### From a scheduled job to a recovery point

1. **Choose the scope and schedule.** You can specify which directories or volumes to back up for each computer. File and image backups have their own intervals. The server starts due jobs within the allowed time window when the client is reachable. A separate internet mode is available for computers outside the local network. [UrBackup manual on client and internet settings](https://www.urbackup.org/administration_manual.html)
2. **Capture data while the system is in use.** On Windows, UrBackup uses Volume Shadow Copy, or VSS. The client reads from a fixed point in time while the computer remains usable. On Linux, snapshot and image capabilities depend on the client version, file system, and setup. [UrBackup feature overview](https://www.urbackup.org/features.html) · [Client release history](https://www.urbackup.org/client_changelog.html)
3. **Store full and incremental backups.** A full backup captures the selected data. An incremental file backup processes primarily new and changed files. You can still browse the finished backup as a complete file tree. An incremental image backup transfers changed areas of the disk that are in use. The first run typically transfers and stores the most new data. [UrBackup feature overview](https://www.urbackup.org/features.html) · [UrBackup manual on recovery and storage](https://www.urbackup.org/administration_manual.html)
4. **Manage older points.** UrBackup catalogs backups by computer, type, and time. You can set different minimum and maximum counts for full and incremental file and image backups. Server maintenance prunes older points according to those settings. [UrBackup manual on retention](https://www.urbackup.org/administration_manual.html)

### Recover files and drives

A **file backup** keeps selected directories and their versions. In the UrBackup web interface you choose the computer and time. You can download individual files or retrieve a folder as a ZIP archive within the size limit. An **image** captures the backed-up volumes, including their file systems and any installed programs and system files on those volumes. If the affected computer fails to boot after a drive failure, you can start it from bootable UrBackup recovery media and restore a supported image to a suitable replacement drive. A bootable recovery requires the necessary system partitions to have been included in the backup. [UrBackup recovery manual](https://www.urbackup.org/administration_manual.html)

![For file recovery, choose the computer, backup time, and file in the UrBackup web interface. For image recovery, boot from recovery media and choose the image and replacement drive.](../bilder/en/urbackup-recovery.png)

**Example.** A home PC backs up its documents every day and its system drive every Sunday. If you overwrite a file on Wednesday, you can open Tuesday’s version. If the drive fails, you can restore the Sunday image to a replacement drive and recover newer documents from the file backup. The most recent successful backup of each type determines how current the recovered data will be.

### Practical advantages

- **Central management for multiple computers.** A single server brings together jobs and results. Windows, Linux, and macOS clients can all participate in file backups. You can combine file and image backups on supported clients and volumes. [UrBackup system support](https://www.urbackup.org/system_support.html) · [Supported image volumes](https://www.urbackup.org/features.html)
- **Quick access to earlier file versions.** For an accidental deletion, you can retrieve a file from a backup point on the local network. For a drive recovery, image restore is also available. [UrBackup recovery manual](https://www.urbackup.org/administration_manual.html)
- **Data reuse.** UrBackup can store identical files from several computers once and reference them from several backups. On appropriately configured Btrfs storage, backup points can also share unchanged data ranges. The actual savings depend on the data and setup. [UrBackup feature overview](https://www.urbackup.org/features.html) · [UrBackup and Btrfs](btrfs.md)

### Disadvantages and constraints

- **A dedicated server takes maintenance.** Alongside the clients, you have server updates, free space, access permissions, and failed jobs to look after. Rebuilding the complete server requires the active database files and their matching backups. [UrBackup manual on operation and storage](https://www.urbackup.org/administration_manual.html)
- **Image support depends on the system.** The feature list identifies NTFS volumes on Windows and supported ext or XFS file systems on Linux. Dynamic volumes are among the limitations. Before relying on system recovery, you can check that the recovery media recognizes the drive and network on the intended hardware. [Supported image volumes](https://www.urbackup.org/features.html) · [UrBackup manual on image recovery](https://www.urbackup.org/administration_manual.html)
- **Storage and location matter.** Backup storage has to support the file system features UrBackup needs, such as links in the file tree. Many versions and large images consume space. Losing the server or the site calls for a separate copy. In internet mode the client still backs up to the UrBackup server set up for it. [UrBackup system support](https://www.urbackup.org/system_support.html) · [UrBackup feature overview](https://www.urbackup.org/features.html)

### How other backup approaches compare

| Solution | Where it works well | What running it involves |
| --- | --- | --- |
| **UrBackup** | A central web interface and local file and image backups for multiple computers. | Maintain a server and suitable storage. Arrange a separate off-site copy. |
| **restic** | Encrypted, deduplicated file backups directly to a repository, for example via SFTP or S3. It suits scripted off-site file backups. | Scheduling and central monitoring come from additional tools. A bootable system recovery needs its own procedure. [Repository destinations](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) · [Scheduling and backups](https://restic.readthedocs.io/en/stable/040_backup.html#scheduling-backups) |
| **Veeam Agent for Microsoft Windows Free** | Schedule backups of a Windows computer to a local drive or shared folder. Its recovery media supports a full system restore. | Standalone Free Edition provides one backup job per client. Configuration takes place on the Windows computer. [Free Edition](https://helpcenter.veeam.com/docs/agentforwindows/userguide/license_editions.html?ver=13) · [Recovery media](https://helpcenter.veeam.com/docs/agentforwindows/userguide/recovery_media.html?ver=13) |
| **NAS snapshots, for example on Btrfs** | Keep earlier versions of data already stored on the NAS readily available. Unchanged blocks can be shared. | A snapshot covers data in the selected NAS file tree. An independent copy requires a separate backup or replication to another storage device or system. [Btrfs snapshots and subvolumes](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html) |

## The urBackHive cloud copy

UrBackup captures files and disk images from connected computers and keeps them on the local network for quick recovery. On the NAS, urBackHive captures a consistent set of those backups and sends an encrypted copy to pCloud. The backup data and UrBackup catalog are then available even if the original NAS fails.

![UrBackup backs up clients to the NAS. urBackHive produces an encrypted pCloud copy from that data.](../bilder/en/backup.png)

## What the cloud copy contains

| Component | Role in recovery |
| --- | --- |
| File backups | Open earlier versions of documents, folders, and other backed-up files. |
| Image backups | Reconstruct a backed-up disk or partition. Open supported Raw-CoW images in read-only mode to retrieve individual files. |
| Active UrBackup server state | The database, catalog, client associations, settings, and server identity allow a matching UrBackup server to be rebuilt. |

A cloud recovery point pairs the backup data with the catalog from the same capture. A file first backed up by UrBackup after that capture will reach the cloud with a later capture.

## From the first run to routine operation

The first run creates a **full baseline**. It contains everything needed to recover the selected set of backups. Later runs can reuse unchanged points and send changes as Btrfs deltas. The size of an everyday upload therefore depends mainly on the backups added since the last capture and the amount that changed within them. [Btrfs documentation on full and incremental transfers](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

urBackHive runs independently on the NAS. Each profile groups the source, destination, schedule, retention policy and upload rules with the latest result. Select a question mark in the profile editor to see what an option does. The web interface offers light and dark themes. The browser remembers your choice.

## What does the last run tell you?

| Your question | Where to look |
| --- | --- |
| How recent is the copy? | The dashboard shows when urBackHive **captured** the data. Cloud confirmation can come hours later. |
| Is each computer up to date? | [Devices](devices.md) shows file backups, disk images and the boot partitions associated with Windows. |
| Why has cleanup stopped? | [Deletion safeguards](devices.md#when-cleanup-is-on-hold) shows which points are protected and what change needs review. |
| Was the source checked? | The [source check](maintenance.md#read-the-source-check) counts the samples compared and skipped. |
| Can I retrieve my data? | [Alerts](maintenance.md) shows the inventory check, samples read back and the recovery point each result covers. |
| How much space does urBackHive use? | The storage overview shows [usage per cloud destination](btrfs.md#read-pcloud-usage) alongside total pCloud account usage. |

## Which recovery path fits?

- **The PC will not boot.** A prepared [UEFI recovery drive](recovery-media.md) gives you an independent environment. With the NAS online you can also [start a supported Windows image in a VM](rescue.md#start-windows-in-a-vm).
- **A file is missing.** Open a suitable local recovery point or retrieve the file from pCloud.
- **A file is inside a disk image.** Open the supported image in read-only mode and copy out the file.
- **The UrBackup catalog is damaged.** Restore the matching server state to a separate instance and check its relationship to the existing backup data.
- **The NAS has failed.** Rebuild UrBackup with its database and backups on a replacement NAS or in the recovery VM. On the replacement NAS, you can then [check and continue the existing backup chain](recovery.md#continue-backups-on-a-replacement-nas).

[Set up cloud backup](backup.md) · [Understand Btrfs](btrfs.md) · [Choose a recovery path](recovery.md) · [Prepare for an outage](operations.md)

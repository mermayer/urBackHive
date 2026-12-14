# Backing up UrBackup to pCloud

[Deutsch](../de/sicherung.md) · [Overview](README.md) · [Recovery](recovery.md) · [Maintenance](maintenance.md)

urBackHive sends a consistent UrBackup capture to pCloud. Capture takes place on the NAS. During the upload, UrBackup is already back to working with its local backups.

![Four cloud backup steps. Wait until UrBackup is idle, capture backups and database, upload an encrypted copy, and confirm the cloud recovery point.](../bilder/en/backup.png)

## What you need

| Requirement | Purpose |
| --- | --- |
| A configured UrBackup server | It creates and manages the clients’ backups. |
| Btrfs storage for UrBackup backup data | urBackHive can create stable, read-only snapshots there for upload. The active UrBackup database can reside on a separate volume. |
| A pCloud account with adequate capacity | It holds the encrypted recovery points. Allow room for the first baseline and any changes still needed by retained points. |
| A separately stored recovery key package | It enables decryption on a replacement device. The pCloud login provides access to the cloud storage. |

## Set up a profile

1. **Choose the source and destination.** Select the UrBackup backup set as the source and the configured pCloud destination in the profile. A dedicated cloud folder keeps the backup chain together.
2. **Schedule capture.** Allow time for UrBackup jobs and regular maintenance to finish first. urBackHive waits for an idle UrBackup server until the configured cutoff. This cutoff applies to capture. An upload already in progress follows its own transfer window.
3. **Set upload limits.** Choose a separate upload window and throughput limits for the internet connection. A lower limit can apply during busier hours.
4. **Choose a format.** If space on the NAS is limited, buffer one segment at a time. Preparing the entire export requires room for the full encrypted transfer. You can adjust segment size and set Zstandard compression independently for the baseline and for deltas.
5. **Choose retention.** The default keeps the three most recent confirmed points and up to two additional older weekly points. Both counts are configurable. Cleanup accounts for required baselines and deltas.

## What happens during a run

**Capture.** urBackHive checks whether UrBackup is still working. Once the server is idle, urBackHive briefly stops it for a controlled capture. It captures the completed Btrfs backups and the matching active server state, including the database, catalog, settings, and server identity. The additional database copy created by regular UrBackup maintenance stays on the NAS. UrBackup starts again after capture.

**Check the source.** Once UrBackup is running again, urBackHive compares selected files in the frozen snapshot with their read-only originals. A confirmed mismatch blocks the capture. If a comparison could not be completed, the job reports the skipped samples. [How to read the result](maintenance.md#read-the-source-check)

**Upload.** urBackHive encrypts the data needed for the recovery point before sending it. Optional Zstandard compression can reduce the transfer size. The upload is split into segments. A paused or interrupted job can resume using the segments that were already confirmed. An interrupted segment may need to be sent again. In segmented mode, the local buffer can be smaller than the full baseline. While confirmation from pCloud is pending, urBackHive keeps the affected segment in the buffer. Leave the buffer in place and [check the job status](operations.md#if-a-transfer-stops).

**Index files.** While exporting suitable Btrfs baselines and deltas, urBackHive automatically builds a file index. It records which segments contain the data needed for each file. Small indexes are kept in the encrypted record for the recovery point. urBackHive stores larger indexes in multiple encrypted sections. If a data stream lacks an index, the job reports a warning. The affected backup can still be recovered using its Btrfs baseline and required deltas.

**Confirm.** urBackHive checks the required cloud objects against their checksums and publishes a signed record when the recovery point is complete. Job status distinguishes waiting, active, and completed work. The initial confirmation can take longer, depending on the volume of data and the upload limit. [Automatic maintenance](maintenance.md) then checks the inventory. You can schedule separate read-back checks for files and disk images.

## The baseline, later runs, and retention

A new cloud chain starts with a **full baseline**. It provides the starting point for recovery. With a matching baseline in place, later runs can send native **Btrfs deltas**. A delta describes changes between two fixed data states, including new data, changed areas, and metadata. A completely unchanged backup can reuse an existing upload. [Btrfs documentation on full and incremental transfers](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

**What counts as unchanged?** Taking a snapshot can change how Btrfs identifies the state of the original. If the origin still matches, urBackHive can compare it with the protected previous snapshot on the NAS. When Btrfs reports no changes, the earlier upload can be reused. Even with identical file contents, updated timestamps can produce a small delta. A new computer without a matching predecessor needs its own baseline.

Retention determines which dates are offered for recovery. An older baseline can continue to occupy cloud storage when a newer point depends on it. UrBackup manages local retention, and urBackHive manages confirmed cloud points and their dependencies. Use the retention settings for cloud cleanup to preserve the required backup chain. If the cloud storage cannot be checked temporarily, urBackHive defers cleanup and reports it in the log.

**Example of weekly retention.** If the three latest points fall on Monday, Tuesday and Wednesday, the last confirmed point of the previous week can remain as an additional weekly point. If Sunday is still one of the three most recent points, its week is already covered. The profile’s time zone determines the week boundaries. Required baselines can be older than every date offered for recovery.

**Example.** A computer creates a new file backup in the afternoon. The next scheduled urBackHive run captures the completed backup and its matching database. With a baseline in place, the changes are sent to pCloud in encrypted form. The file versions become selectable in the new recovery point after confirmation.

[Understand storage and upload size](btrfs.md) · [Operation and disaster preparedness](operations.md)

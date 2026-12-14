# Maintenance and restore checks

[Deutsch](../de/wartung.md) · [Overview](README.md) · [Backup](backup.md) · [Recovery](recovery.md)

**Which recovery point did the check cover?** The latest confirmed cloud copy and the last successful restore check can refer to different dates. In **Maintenance** (*Wartung*), compare the recovery point listed for each result before drawing conclusions.

![The source check compares originals with the snapshot. The inventory check verifies the cloud chain. A restore check reads a file or disk image block from pCloud and compares it with the NAS.](../bilder/en/maintenance.png)

## Read the source check

During capture, urBackHive compares selected files in the snapshot with the matching read-only originals on the NAS. SHA-256 gives each file a digital fingerprint. The counters refer the number of **samples**. A single computer or recovery point can contribute several samples.

| Example | What it means | What to do next |
| --- | --- | --- |
| 10 of 10 compared | All selected samples matched. | Check that the cloud copy was also confirmed. |
| 8 of 10 compared | Two comparisons could not be completed. The source may have become unavailable or changed in the meantime. | Check the reason in the activity log and review the affected point. |
| 0 of 10 compared | There is no successful source comparison for this point. This alone does not establish data loss. | Check whether the originals are accessible and retrieve an important file from that specific point. |
| Checksums differ while the source is stable | The data did not match. urBackHive blocks the capture from proceeding. | Keep the last confirmed copy and investigate the cause on the NAS. |

A later inventory check cannot repeat a comparison against the source as it was at capture time. Skipped comparisons stay associated with the original job on the dashboard, in the profile and in the log.

## Check the cloud inventory

**Check inventory** (*Bestand prüfen*) verifies recovery point signatures, required baselines and deltas, local baseline snapshots, segment checksums and separate file indexes. It requests segment checksums from pCloud to avoid downloading the entire backup. A missing direct index can limit individual file retrieval. If the backup chain is intact, you can still [rebuild the point in a workspace](recovery.md).

Automatic inventory checks are enabled by default for pCloud. They wait for active jobs to finish and run after completed jobs and roughly once a day while idle. If scheduling is enabled, urBackHive warns when the latest confirmed point is more than 36 hours old.

**Capacity and recovery.** Maintenance tracks free space on the Btrfs volume and across the pCloud account. It warns below 10% free space or when estimated capacity will run out in under 14 days. The forecast needs at least three daily readings and increasing usage. Other data in the account affects it too. The dependencies section explains why older points are still needed and checks compatibility with the expected UrBackup version. Check any separately stored offline copy yourself.

## Read data back from pCloud

In **Maintenance → Checks and notifications** (*Wartung → Prüfungen und Meldungen*), set the two schedules independently. The buttons next to the profile run a single check on demand.

| Action | What comes back from pCloud | What a successful check establishes |
| --- | --- | --- |
| **Test file** (*Datei testen*) | One complete indexed file up to 1 MiB | Its SHA-256 checksum matches the file in the corresponding NAS snapshot. |
| **Test image** (*Image testen*) | Up to 64 KiB from an allocated region of a Raw-CoW disk image | The sampled block matches the local block by SHA-256. The check skips holes and all-zero blocks. |

The image stays unmounted. Checking whether an operating system boots requires a system recovery test. To verify that the entire UrBackup server works, perform an [isolated rebuild](recovery.md#rebuild-urbackup-and-its-backups-from-pcloud).

**Scheduling and client rotation**

1. Enable automatic checks for scheduled samples. Choose **On demand**, **Daily**, **Every 7 days** or **Every 30 days** for each type. Both start on demand in a new installation. Each attempt restarts its interval, including manual and unsuccessful attempts.
2. Leave client rotation enabled to cover multiple computers. For each profile and check type, urBackHive selects an untested computer first, then the one that has gone longest without a check. Image checks also rotate partitions. With rotation off, selection follows the latest eligible backup across all computers.
3. Open the history by client and partition to see which computer was checked and when. A successful check on another computer does not clear an existing warning.

**Example with three computers.** A file check every seven days covers one computer at a time. If all three remain available and eligible, a full rotation takes about three weeks. To check a particular file from a specific date, use [targeted recovery](recovery.md#retrieve-a-file-from-a-file-backup).

**Download volume.** Even a small file can span several encrypted segments. The read limit is 1,152 MiB per sample, or up to 2,304 MiB if both checks are due together. The inventory check and network overhead are additional. The sample remains unconfirmed if the matching local reference, suitable content or a required index is missing, or if the check reaches its read limit before the comparison finishes.

## Receive email alerts

1. In **Maintenance → Checks and notifications**, enable email alerts for problems. Alerts are off by default.
2. Enter your provider’s SMTP settings and the sender and recipient addresses. Use TLS on port 465 or STARTTLS on port 587 as specified by your provider.
3. Select **Testmail senden** to send a test email, then check the inbox and spam folder. Acceptance by the sending server is the first step. Confirm delivery at the recipient’s end as well.
4. Save the settings. **Cancel** or Escape discards changes. A test email already sent cannot be recalled.

When new warnings arise, the message identifies the profile and the number of issues. Check **Maintenance** and the **activity log** for details. The alert omits file names and credentials. Disabling alerts and saving removes the stored email settings. If the NAS goes offline completely, it cannot send an alert itself.

[Understand storage usage](btrfs.md#read-pcloud-usage) · [Prepare for a NAS failure](operations.md)

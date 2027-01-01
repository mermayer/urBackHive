# Alerts and restore checks

[Home](../README.md) · [Overview](README.md) · [Deutsch](../de/wartung.md) · **0.15.0 R5**

**How much do I know about my latest backup?** Open **Meldungen** (Alerts), which replaces **Wartung** (Maintenance). It lists current findings and the next step. The activity log also contains issues that have since been resolved. One alert can group several findings for a device.

Check the computer and the date first. The most recent inventory check, file sample and observed Windows boot may cover three different points.

![Source and cloud checks answer different questions. A readback retrieves data, a full drill rebuilds the server separately and only an observed boot verifies that Windows reaches sign-in.](../bilder/en/maintenance.png)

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

If cleanup is on hold, open **Sperre prüfen**. [Review the reason before approving anything](devices.md#when-cleanup-is-on-hold). For a capacity warning, check [free space and the reading time](btrfs.md). **Abhängigkeiten und Notfallpaket** explains why older points are still needed. You still need to verify any copy stored offsite yourself.

## Read data back from pCloud

Expand **Meldungen → Prüfergebnisse und Wiederherstellungsproben** for the profile to see results and start individual checks. Use **Prüfplan und E-Mail** to schedule them. **Schutzregeln** sets the scope, thresholds and budget for each profile.

| Check | What it covers | What remains untested |
| --- | --- | --- |
| **Datei testen** (file) | SHA-256 comparison of an entire indexed file up to 64 MiB against its NAS copy. Optional partial checks cover up to 1 MiB of larger files. | The rest of a partially checked file and all other files. |
| **Image testen** (image) | Up to 64 KiB in an allocated region of a Raw-CoW image. All-zero blocks are skipped. | The filesystem and boot process. |
| **NTFS prüfen** (NTFS) | Associated boot areas and selected Windows system files in the matching image. | Whether the operating system actually starts. |
| **Vollprobe** (full drill) | Rebuilds the database and backup data in a separate workspace. | Inspecting UrBackup and [observing Windows boot](rescue.md#verify-a-windows-boot) are separate steps. |

### Plan coverage and download usage

- **Schedule.** Enable automatic checks. For files and images separately, choose on demand, daily, every 7 days or every 30 days. Both default to on demand. Manual and failed attempts also affect the next due date.
- **Selection.** With **Clients abwechselnd prüfen** enabled, computers that have never been checked go first. Image sampling rotates through partitions too. Select 1 to 12 files per round. You can nominate an important file for each device. Check whether it was actually compared.
- **Results.** A missing index or matching NAS reference can leave a check unconfirmed. Success on another machine does not clear that finding. **Stand und Prüfsumme** identifies the point and content verified.
- **Monthly budget.** Each profile shares one budget across manual and scheduled file, image and NTFS samples. Zero means no extra monthly cap. Each file or block sample may read up to 1,152 MiB, each NTFS check up to 8 GiB. Inventory checks, full drills, normal restores and offline copies use additional bandwidth outside this budget.

**Example for a slow connection.** Retrieving a 2 MiB file can mean fetching an entire 512 MiB segment. Compare the size checked with bytes downloaded. With one file sample a week and three eligible computers, a rotation takes roughly three weeks.

### Plan a full drill

Choose **Nur erinnern** (reminder only) to decide when to initiate a full download. Select 30, 90 or 180 days. Automatic downloads require explicit approval, a separate test volume and a limit on the planned transfer size. Check storage, connectivity and possible additional transfers before approving. The next due check can trigger the download.

Use **Geräte → Vollprobe vorbereiten** to prepare a rebuild manually. Inspect the catalog in the separate instance and open an important file. Record the correct job under **Vollprobe dokumentieren**. For Windows, verify that the tested image reached the sign-in screen before recording a successful boot. Release the workspace after verification.

## Receive email alerts

1. Open **Meldungen → Prüfplan und E-Mail**. Enable **Bei Problemen per E-Mail informieren** and enter your mail provider’s settings, sender and recipient.
2. Select **Testmail senden**. Check the inbox and spam folder. Acceptance by the mail server does not prove delivery.
3. Choose **Speichern** to save. **Abbrechen** discards your edits. A test message already sent cannot be recalled.

**Alert or report?** Alerts summarize new findings. Daily or weekly reports can also include computer names and backup dates. Choose a trusted recipient. For [offline copies](devices.md#the-offline-copy) and offsite recovery tools, check when you last read them successfully.

**If the NAS fails**, it may be unable to send a warning. Optional ntfy push notifications and an external heartbeat require destinations set up by an administrator. The heartbeat is sent every five minutes. An independent service can alert you when it stops. A heartbeat only confirms that the service checked in.

[Devices and safeguards](devices.md) · [Retrieve a specific file](recovery.md#retrieve-a-file-from-a-file-backup) · [Disaster preparedness](operations.md)

# Is every computer protected?

[Home](../README.md) · [Overview](README.md) · [Deutsch](../de/geraete.md) · **0.15.0 R5**

A successful upload at 05:00 confirms that the cloud copy arrived. To see how recent the data is, open **Devices** (*Geräte*) and check the **UrBackup backup date** for that computer. If you need yesterday’s photos, check that date first, then open the photo folder in the corresponding backup.

![Example timeline. The system image dates from Sunday, the documents from Tuesday and the cloud capture from Wednesday. The Windows image still dates from Sunday.](../bilder/en/devices.png)

## Read the device view

| Indicator | What it tells you |
| --- | --- |
| Files and images | Check both dates. A recent file backup may sit alongside a system image that is several days old. |
| NAS and pCloud | **In pCloud** counts the locally detected points included in the most recently checked cloud recovery point. A newer local backup may still be waiting for capture. |
| Age and monitoring | Set time limits per computer under **Überwachung anpassen** (adjust monitoring). Leave the image limit at 0 for a files-only computer. Pause monitoring for a deliberately inactive machine. UrBackup still controls its backup schedule. |
| Recover Windows as a system | Enable **Windows als System wiederherstellen** and set an image age limit. Check that the system drive and boot partitions belong together. A fresh data drive image does not update the Windows image. |
| Windows started | This records an observed boot of the specified backup. A newer image needs its own check. |

**Example.** An SSD fails on Wednesday. Sunday’s image includes the applications installed by then. Recover Tuesday’s documents to a separate folder afterwards. An application installed on Monday may be missing from the image.

## When cleanup is on hold

**Alerts** (*Meldungen*) links each issue to the affected backup. Under **Schutzregeln** (protection rules), set thresholds per profile for missing files, changed data and unexpectedly large uploads. A computer or image partition that disappears also needs attention.

![Unusual changes put automatic cleanup on hold. Protect the last known good point, investigate and retrieve a file. Acknowledge only changes you understand, then run another inventory check.](../bilder/en/safeguards.png)

1. **Review the hold.** Choose **Sperre prüfen** and compare the two points, computers and reason. A new computer can explain a large upload. Check for missing files on other machines as well. Renamed files can appear as missing paths.
2. **Protect the last known good point.** Open **Meldungen → Löschschutz, Offlinekopie und Bestätigungen**. Protection extends to the required baselines and deltas. For a long recovery, **Für Rescue reservieren** reserves a point for 24 hours, three days or seven days. Extend it before it expires. The Windows application does not reserve it automatically.
3. **Investigate.** Open an important file from that time. Keep the hold in place while anything is unexplained. If a point is missing, check connectivity, the pCloud account, destination folder and trash. Avoid starting a new baseline just to clear an alert.
4. **Acknowledge only understood changes.** Approval applies to the comparison and rules shown. Run **Bestand prüfen** (check inventory) again. Changing a threshold alone does not clear an open finding. Manual protection stays in effect.

A pause in automatic cloud cleanup normally allows backups to continue. **Schutz aufheben** removes manual protection. Retention, minimum age and dependencies still determine what can expire. If the rules themselves are missing, use **Schutzregeln wiederherstellen** only when a matching earlier copy is available. Review protected points before resuming cleanup.

## The offline copy

An offline copy contains **actual encrypted backup data**. A recovery drive provides the tools to access it. If both the NAS and internet access fail, you need an offline copy, its matching key and a PC that can run Rescue directly or from the recovery drive.

![Copy a verified cloud point and its dependencies to an external drive. Read it back, verify and disconnect. Rescue can open supported backups offline with the right key.](../bilder/en/offline.png)

- **Prepare.** Use a separate drive that Windows can read. A NAS administrator must set it up as a dedicated offline destination first. Allow space for the point and all required predecessors. The initial copy can require a full download.
- **Copy.** In **Meldungen → Löschschutz, Offlinekopie und Bestätigungen**, select the point and choose **Offlinekopie erstellen**. The sampling budget does not apply. After an interruption, select the same point and drive. If conflicting data is found, preserve it and use another empty destination.
- **Verify and disconnect.** After readback, check the drive identifier, time and result. Try retrieving an important file. Eject the drive safely and store it separately. Older offline copies are retained.
- **Read without internet access.** In [Rescue for Windows](rescue.md), choose **Offlinekopie**, open the profile folder on the drive and unlock the matching key. Direct file and supported image access requires the relevant file index.

[Understand checks](maintenance.md) · [Cloud storage usage](btrfs.md) · [Prepare recovery media](recovery-media.md)

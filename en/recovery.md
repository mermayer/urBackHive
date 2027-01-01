# Choose the right recovery path

[Home](../README.md) · [Overview](README.md) · [Deutsch](../de/wiederherstellung.md) · **0.15.0 R5**

Start with the outcome you need. A missing file, a damaged database, and a failed NAS require different amounts of data. The preview shows what will be downloaded and how much working space the recovery needs. Select the question marks beside the options to see what each choice involves before starting.

![Three recovery paths. Open a file from the appropriate point, recover the UrBackup catalog from its database, or rebuild the complete server with its database and backup data.](../bilder/en/recovery.png)

| Situation | Recovery path | Result |
| --- | --- | --- |
| A folder or file was deleted | Open the appropriate local or confirmed cloud point | Download the required files to a separate destination |
| A file is inside a Raw-CoW image | Open the supported image and partition in read-only mode | Copy files out of the image |
| The UrBackup database is damaged and backup data is available | Recover the matching server state and reconcile it with the existing data | View the catalog and open a separate UrBackup instance |
| The NAS and its backup data are lost | Retrieve a full recovery point from pCloud | Rebuild UrBackup and its backup data on a replacement system |

## Retrieve a file from a file backup

1. In the recovery area, select the local view or the pCloud source. For a cloud recovery, select a confirmed date and time.
2. Select the computer and the file backup that should contain the version you need.
3. Navigate to the folder and download the files you need individually to a separate location. Check the contents before replacing any working files.

**Need an entire folder?** The urBackHive file browser on the NAS downloads individual files. [Rescue for Windows](rescue.md#recover-files-and-folders) offers **Diesen Ordner retten** for supported sources and verifies copied files with SHA-256. Alternatively, rebuild the point in a separate workspace and copy the folder from there. ZIP downloads in the UrBackup web interface are a feature of the original UrBackup server.

With a valid file index, urBackHive downloads only the parts of the backup needed for your file. The transfer can still be larger than the file itself. Check the estimate in the preview before you start. If the matching read-only snapshot is still available, a missing index can be added to an older baseline. Only the index needs to be uploaded. Otherwise, rebuild the selected point in a separate environment using its baseline and required deltas.

### Understand the preview

Check the computer, capture time and point covered by the verification. A successful sample from a different date leaves this version untested. The largest missing block represents just one transfer. During extended browsing, data you read earlier may have to be fetched again. Plan for destination space independently of download size.

## Retrieve files from a disk image

An image captures a disk or partition. When a folder is missing, accessing individual files inside the image is often enough.

1. Choose the computer, date, and drive in the image selection. The image may already be available locally or may need to be recovered from pCloud.
2. Open a supported partition. urBackHive mounts the image in **read-only mode**.
3. Download the file and close the view once you are done. The appropriate UrBackup recovery procedure can be used to restore an entire disk. [UrBackup manual on image recovery](https://www.urbackup.org/administration_manual.html)

To search in Windows Explorer, [mount the image read-only in Rescue](rescue.md#browse-an-image-in-explorer). Browsing an image leaves Windows inside it stopped. To test the restored system, [verify a Windows boot](rescue.md#verify-a-windows-boot).

## Restore the UrBackup server state on its own

If the backup data is still on the NAS, the matching database can be recovered from pCloud. It lets you view the recorded computers, settings, and available recovery points. The database records how the file and image backups are associated. The server needs their matching data to open those backups.

Select the database from a confirmed point and restore it into a separate workspace. Match the available local backups to that point. Missing or divergent data can be recovered from pCloud. Then open the separate UrBackup instance and check that the expected computers, recovery points, and files are available.

Switching an existing installation over to the recovered state is a separate, controlled operation. Reconcile the database with the backup data, account for newer local points, and preserve the previous state for a possible rollback. Put the replacement into production once the transition has been approved.

## Rebuild UrBackup and its backups from pCloud

1. **Prepare the replacement environment.** On a compatible replacement NAS, a setup wizard can prepare the urBackHive services and the Btrfs workspace. You can also start the recovery VM on a suitable computer. The recovery target needs enough free storage for the rebuilt Btrfs data and server state.
2. **Provide access and the right key package.** Connect to pCloud and unlock the matching key package. The read-only package is enough to retrieve data in the recovery VM. Continuing backups on the replacement NAS requires the full package.
3. **Choose the time and scope.** Select a confirmed cloud point and start the full rebuild, including file and image backups and the UrBackup server state.
4. **Download and assemble.** urBackHive retrieves the required baseline and changes for the selected point, verifies them, and assembles the matching data and catalog.
5. **Open the replacement server.** Start by opening UrBackup in isolation. Check for the expected computers and recovery points and open an important file. You can then prepare the replacement instance for production.

If part of the original backup set remains, consider **NAS + pCloud**. Reuse matching local data and retrieve missing parts from pCloud. Check the estimated transfer and workspace requirements for the separate copy. Before any later switch, choose **Nur Datenbank vergleichen** (compare database only) or **Server und Daten vergleichen** (compare server and data) as appropriate. Stay in the workspace if a difference is unexplained or switching is blocked. Retain the rollback option until you have checked the live instance.

Plan for **download volume and free space** separately. The preview accounts for the restored data, the largest buffer needed at any one time and spare capacity. Even a heavily compressed cloud copy needs room for the full set of recovered data at its destination.

## Continue backups on a replacement NAS

On a fresh system, you can import the [encrypted settings export](operations.md#take-settings-to-a-replacement-nas) before creating profiles manually. Verify the [new device’s HTTPS certificate](operations.md#https-and-certificates) too.

Getting UrBackup running again is the first step. Before resuming uploads, urBackHive checks whether the restored Btrfs snapshots match the data already in pCloud. A successful match lets you send the next changes without uploading all your existing backups again.

![Rebuild the complete point on a replacement NAS and check UrBackup in isolation. A matching baseline allows incremental backups to resume. If blocked, check the source and destination first. A new baseline requires separate approval.](../bilder/en/replacement-nas.png)

### Before you approve the next backup

1. **Keep one server active.** Keep the old NAS disconnected from the client network. Leave automatic cloud backups disabled on the replacement NAS for now.
2. **Restore the full recovery point.** In the NAS setup wizard, select Btrfs for backup data and suitable ext4 storage for the UrBackup database. Restore the entire point into its own workspace. To resume backups you need the full key package, which lets urBackHive sign new recovery points.
3. **Check the server in isolation.** Open the recovered UrBackup server away from the production network. Confirm the clients and backup dates, then open an important file. Keep the read-only snapshots from the full rebuild. Retrieving a single file or only the catalog cannot supply the required baseline.
4. **Check the match.** Connect the restored data to the capture service in the wizard (**Erfassung anbinden**). In **Profiles** (*Profile*), choose **Ersatz-NAS prüfen** and then **Inkrementelle Fortsetzung prüfen**. Compare the source, pCloud destination and recovery time in the preview. The check starts no upload.

### What does the result mean?

| Result | What to do |
| --- | --- |
| The restored point matches the cloud copy. | Confirm continuation with **Fortsetzung bestätigen**. The next backup can use deltas for data with a matching baseline. New computers or drives may need an initial full transfer of their own. |
| Continuation is blocked. | Keep the schedule off. Check the profile, pCloud folder, connection and access to the restored data. Repeat the check once the issue is resolved. |
| You deliberately want to start over. | Select **Neue Sicherungskette vorbereiten** to preview a new chain. Use **Neue Vollbasis ausdrücklich erlauben** to authorize a new baseline separately. Allow enough time and storage for a potentially full upload. |

**What happens to earlier copies?** Both choices protect existing cloud points from automatic cleanup. They can occupy more space than the usual retention policy suggests.

**After approval**, enable the schedule. Wait for the first new client backup and the next confirmed cloud copy. Retrieve a file from an earlier point and one from the new point, then check their contents. [Automatic restore checks](maintenance.md) complement this targeted check.

A full rebuild takes space for the reconstructed data. The encrypted cloud size helps estimate the download. Use the workspace estimate to check the free storage needed on the replacement device.

[Disaster preparedness](operations.md) · [Understand the role of the Btrfs baseline](btrfs.md)

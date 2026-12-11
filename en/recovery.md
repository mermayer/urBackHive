# Choose the right recovery path

[Deutsch](../de/wiederherstellung.md) · [Overview](README.md) · [Disaster preparedness](operations.md)

Start with the outcome you need. A missing file, a damaged database, and a failed NAS require different amounts of data. The preview shows what will be downloaded and how much working space the recovery needs.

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

The file browser offers downloads for individual files. If you need a whole folder, restore the backup to a separate workspace and copy the folder from there.

For targeted cloud recovery, urBackHive reads the compact or segmented file indexes of the required Btrfs points. This lets it retrieve only the segments needed to reconstruct the selected file. If the matching read-only snapshot is still available, a missing index can be added to an older baseline. Only the index data is uploaded. If a required data stream lacks a valid index, you can recover the selected point using its baseline and required deltas. The preview shows the expected scope before the download starts.

## Retrieve files from a disk image

An image captures a disk or partition. When a folder is missing, accessing individual files inside the image is often enough.

1. Choose the computer, date, and drive in the image selection. The image may already be available locally or may need to be recovered from pCloud.
2. Open a supported partition. urBackHive mounts the image in **read-only mode**.
3. Download the file and close the view once you are done. The appropriate UrBackup recovery procedure can be used to restore an entire disk. [UrBackup manual on image recovery](https://www.urbackup.org/administration_manual.html)

## Restore the UrBackup server state on its own

If the backup data is still on the NAS, the matching database can be recovered from pCloud. It lets you view the recorded computers, settings, and available recovery points. The database records how the file and image backups are associated. The server needs their matching data to open those backups.

Select the database from a confirmed point and restore it into a separate workspace. Match the available local backups to that point. Missing or divergent data can be recovered from pCloud. Then open the separate UrBackup instance and check that the expected computers, recovery points, and files are available.

Switching an existing installation over to the recovered state is a separate, controlled operation. Reconcile the database with the backup data, account for newer local points, and preserve the previous state for a possible rollback. Put the replacement into production once the transition has been approved.

## Rebuild UrBackup and its backups from pCloud

1. **Prepare the replacement environment.** On a compatible replacement NAS, a setup wizard can prepare the urBackHive services and the Btrfs workspace. You can also start the recovery VM on a suitable computer. The recovery target needs enough free storage for the rebuilt Btrfs data and server state.
2. **Provide access and the key.** Connect to pCloud and open the separately stored recovery key package in the recovery environment.
3. **Choose the time and scope.** Select a confirmed cloud point and start the full rebuild, including file and image backups and the UrBackup server state.
4. **Download and assemble.** urBackHive retrieves the required baseline and changes for the selected point, verifies them, and assembles the matching data and catalog.
5. **Open the replacement server.** Start by opening UrBackup in isolation. Check for the expected computers and recovery points and open an important file. You can then prepare the replacement instance for production.

A full rebuild takes space for the reconstructed data. The encrypted cloud size helps estimate the download. Use the workspace estimate to check the free storage needed on the replacement device.

[Disaster preparedness](operations.md) · [Understand the role of the Btrfs baseline](btrfs.md)

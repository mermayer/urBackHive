# urBackHive Rescue for Windows

[Home](../README.md) · [Overview](README.md) · [Deutsch](../de/rescue.md) · **0.15.0 R5**

Rescue 0.7.0 guides you through recovery on a Windows PC. Choose **Wegweiser** for help picking a task. Question marks explain prerequisites, consequences and limits. If the affected computer cannot start Windows, use another suitable PC or a prepared [recovery drive](recovery-media.md). German labels below match the application.

![Four sources lead to the Rescue file picker. Copy and verify a file or folder, or browse a supported NTFS image read-only in Explorer.](../bilder/en/rescue.png)

## Which source is available?

| Source | What you need | Keep in mind |
| --- | --- | --- |
| PC or network drive | Folder containing a completed UrBackup backup or a local image | Keep the source unchanged during recovery. |
| NAS via SFTP | Reachable NAS, known server identity and read access | Check the host fingerprint through an independent channel. Keep the connection open while reading. |
| pCloud | Internet access, a valid sign-in, the matching key package and its password | Use saved access or sign in through a browser. Direct retrieval works without the NAS or pCloud Drive. |
| [Offline copy](devices.md#the-offline-copy) | Verified external drive, profile folder, key and password | Read supported files and images without the NAS or internet. |

Cloud account access lets you reach encrypted data. You also need the matching key to open it. Use **Cloud-Stände prüfen** to check that the expected points are available. Direct retrieval from pCloud or an offline copy requires a suitable index. If one is missing, choose another suitable point or [rebuild the backup](recovery.md).

## Recover files and folders

1. Choose **Dateien zurückholen** (recover files), open the source and verify the computer, date and backup type. For an image, select the appropriate NTFS partition.
2. Browse to the file or choose **Diesen Ordner retten** to retrieve an entire folder tree. Check the preview. Output size, estimated transfer and local cache space are different figures.
3. Choose a local destination outside the backup. Rescue creates a new folder and compares SHA-256 checksums of the bytes read and written for each file.
4. Open a recovered file and check the log for skipped files or missing timestamps. Keep the original until you are satisfied with the result.

**Example.** To retrieve a lost photo album, select a point just before deletion. Copy the entire folder and open a few images. The checksum verifies the bytes copied. Looking at the photos tells you whether you chose the right version.

New indexes can preserve empty folders and available modification times. Older ones may lack this information. A file copy omits permissions, ownership, alternate NTFS data streams and links. To reconstruct the system as a whole, use the appropriate image or server recovery path.

## Browse an image in Explorer

Choose **Image als Laufwerk öffnen**, a supported NTFS image and a free drive letter. Wait for **Stammverzeichnis geprüft** (root directory checked), then select **Explorer öffnen**. The drive is read-only. Close files and Explorer windows on that drive before choosing **Trennen**.

The root check confirms that Windows can read the top level. Explorer can fetch more data from pCloud just to display thumbnails. For a known file, a large file or a copy with checksum verification, use **Dateien zurückholen**. The first access can take time. Check **Voraussetzungen** to see whether Windows supports mounting the drive.

## Start Windows in a VM

A virtual machine (VM) runs the backed-up Windows installation in a window. Instant startup needs a suitable local backup or an accessible NAS. A cloud-only image must first be rebuilt in a separate environment.

![A protected local image starts in an isolated VM. Changes stay separate. After successful transfer to the PC, the local VM can run without the NAS. Cloud-only images first require a rebuild.](../bilder/en/windows.png)

| Goal | Action and requirements |
| --- | --- |
| Open an application quickly | **Windows sofort starten** reads a compatible Raw-CoW image in read-only mode. Changes stay on the PC. The VM runs without networking. Keep the NAS online if it supplies the image. |
| Keep the running VM | Choose **Auf diesem PC behalten**. Wait for confirmation that the transfer has completed before disconnecting the NAS. |
| Create an independent copy from the start | **Eigenständige VM erstellen** requires space for the original disk capacity plus changes. Open the VM after verification. |
| Reopen a local VM | Choose **Lokale VM öffnen** and select the entire folder you created. Protect it like the original PC. It can contain unencrypted personal data. |

Check virtualization requirements and partition membership first. This path supports Windows with UEFI, GPT, 512-byte sectors, an NTFS system drive and a matching EFI partition. Stop if the selection is ambiguous. Similar timestamps alone do not prove that the partitions belong together. Shut Windows down normally inside the VM.

## Verify a Windows boot

After a separate [full drill](maintenance.md#plan-a-full-drill), select **Windows-Start prüfen**. Open the restored system drive and matching boot partitions. Wait for the expected Windows sign-in screen. Shut down the guest and record the tested group against the correct job under **Geräte → Vollprobe dokumentieren**. The result applies to that backup and virtual hardware. Applications, networking and booting a physical replacement device need separate checks.

[Recover UrBackup from pCloud](recovery.md) · [Set up a replacement NAS](recovery.md#continue-backups-on-a-replacement-nas) · [Create recovery media](recovery-media.md)

# When Windows will not start

[Home](../README.md) · [Overview](README.md) · [Deutsch](../de/rettungsmedium.md) · **0.15.0 R5**

A prepared USB drive boots a separate Windows environment on a compatible UEFI PC. From there you can open **urBackHive Rescue** or run the **Linux recovery VM** on the same computer. The Windows installation on the failed drive does not need to boot.

![The original ISO and matching urBackHive components form a UEFI recovery drive. After boot, choose Rescue for direct retrieval or the Linux recovery VM for a rebuild.](../bilder/en/recovery-media.png)

## Create the drive before a failure

1. **On a working Windows PC**, open the PC edition of Rescue 0.7.0 with the matching media kit. Under **Werkzeuge → Medienverwaltung → Neu erstellen** (Tools → Media management → Create), choose the original [Hiren’s BootCD PE x64 2.0.3 ISO from its publisher](https://www.hirensbootcd.org/download/) and the matching urBackHive components. Check the ISO against the publisher’s SHA-256. You do not need an older urBackHive boot image.
2. **Plan account access.** Include the prepared encrypted access archive on the drive or keep it on a separate disk. The Linux recovery VM in this boot environment needs that archive for cloud recovery. Keep the password separate. Rescue can still use local sources without the archive.
3. **Check the destination.** Select an empty, prepared FAT32 USB drive of at least 16 GB or create a new 8 GiB disk image. Check the drive model and capacity. Rescue does not format drives. Write the image as a disk image before use. Copying the file to the drive will not make it bootable.
4. **Verify and try it.** Keep an independent SHA-256 reference for the image. Try booting the intended hardware in UEFI mode with its security settings. Check the keyboard, network and drive detection.

## Start recovery

After Hiren’s PE boots, open the urBackHive launcher on the rescue drive. Drive letters may have changed. **Paket prüfen** checks the supplied programs. Identify a trusted NTFS working drive by model and capacity. Never select the failing drive as the destination. Save recovered files to persistent storage outside the temporary workspace.

| What you need | Which path to choose |
| --- | --- |
| A document in a file backup or Windows image | **Einzelne Dateien → Rescue starten** (Individual files → Start Rescue). Allow at least 6 GiB of free workspace to start, plus room for recovered files. Choose a source, open the right point and verify the recovered file. |
| A complete UrBackup server or recovery in Linux | **Linux-Notfall-VM** (Linux recovery VM). Plan for at least 12 GiB of host RAM and 14 GiB of free space to start. A full rebuild also needs room for the backups and database. The session opens on the same PC. |
| A permanent copy of a download from the Linux session | After downloading, choose **Download sichern** (save download) and wait for checksum verification. Open the destination copy before ending the session. |

pCloud requires internet access. If the connection is down as well, use a previously [verified offline copy](devices.md#the-offline-copy) with the matching key. A rescue drive by itself contains no backed-up user files.

## Update or roll back

Use media management on a PC running normal Windows. It is disabled when running from the rescue drive. Choose the drive or compatible image and check the detected revision first. R4 and R5 both use Rescue 0.7.0, so check the package revision too.

The matching kit supports switching between R4 and R5 while keeping the original Hiren files intact. Verify the medium afterwards. If a revision is unknown or a checksum differs, keep the old medium and build a fresh one on a second target. Try booting it before relying on it.

[Rescue for Windows](rescue.md) · [Full rebuild](recovery.md#rebuild-urbackup-and-its-backups-from-pcloud) · [Disaster preparedness](operations.md)

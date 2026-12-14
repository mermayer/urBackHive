# urBackHive

**UrBackup-Sicherungen nach pCloud kopieren und wiederherstellen**

**Back up and restore UrBackup with pCloud**

[Deutsch](de/README.md) · [English](en/README.md) · Version **0.13.0**

UrBackup sichert die Rechner im lokalen Netz. urBackHive legt eine verschlüsselte Kopie der Sicherungen und des zugehörigen UrBackup-Katalogs in pCloud ab. Damit kannst du eine einzelne Datei zurückholen oder nach einem NAS-Ausfall den gesamten UrBackup-Server wiederaufbauen.

UrBackup backs up computers on your local network. urBackHive stores an encrypted copy of those backups and the matching UrBackup catalog in pCloud. You can retrieve a single file or rebuild the entire UrBackup server after a NAS failure.

![Datei- und Image-Sicherungen fließen vom UrBackup-NAS verschlüsselt nach pCloud. Von dort können Daten auf einer Ersatzumgebung wiederhergestellt werden. File and image backups move from the UrBackup NAS to pCloud as encrypted copies and can be recovered on a replacement system.](bilder/ueberblick.png)

## Wegweiser / Guide

| Deutsch | English |
| --- | --- |
| [UrBackup verstehen und Lösungen vergleichen](de/README.md#wie-urbackup-funktioniert) | [How UrBackup works and how it compares](en/README.md#how-urbackup-works) |
| [Die erste Sicherung einrichten](de/sicherung.md) | [Set up your first cloud backup](en/backup.md) |
| [Btrfs, Deltas und Speicherverbrauch](de/btrfs.md) | [Btrfs, deltas and storage usage](en/btrfs.md) |
| [Wartung, Wiederherstellungsproben und E-Mail](de/wartung.md) | [Maintenance, restore checks and email alerts](en/maintenance.md) |
| [Dateien, Images und UrBackup wiederherstellen](de/wiederherstellung.md) | [Recover files, disk images and UrBackup](en/recovery.md) |
| [Auf einem Ersatz-NAS weitersichern](de/wiederherstellung.md#auf-dem-ersatz-nas-weitersichern) | [Continue backups on a replacement NAS](en/recovery.md#continue-backups-on-a-replacement-nas) |
| [Betrieb und Notfallvorsorge](de/betrieb.md) | [Operations and disaster preparedness](en/operations.md) |

## Was prüft urBackHive? / What does urBackHive check?

**Vor dem Upload** vergleicht urBackHive Stichproben mit dem Original auf dem NAS. **Nach dem Upload** kontrolliert es die gespeicherte Sicherungskette. Zusätzlich kannst du eine Datei oder einen Teil eines Images aus pCloud zurücklesen lassen. Die Proben können zwischen Rechnern wechseln. Bei Problemen kannst du dich per E-Mail benachrichtigen lassen.

**Before upload**, urBackHive compares samples against the originals on the NAS. **After upload**, it checks the stored backup chain. You can also have it read a file or part of a disk image back from pCloud. These checks can rotate between computers. You can opt in to email alerts when issues arise.

## UrBackup als Grundlage / How UrBackup works

UrBackup ist eine quelloffene Backup-Lösung für mehrere Rechner. Clients erfassen Dateien und unterstützte Volumes. Ein zentraler Server plant die Aufträge und verwaltet die Sicherungsstände. In der Weboberfläche kannst du vorhandene Stände auswählen und daraus Dateien abrufen. [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html)

UrBackup is open-source backup software for multiple computers. Clients capture files and supported volumes. A central server schedules their backups and manages recovery points. In the web interface you can select a backup point and retrieve files from it. [UrBackup feature overview](https://www.urbackup.org/features.html)

![UrBackup-Clients liefern Dateien und Volumes an einen zentralen Server. Dieser verwaltet Dateistände und Images im Sicherungsspeicher. UrBackup clients send files and volumes to a central server that maintains file versions and images in backup storage.](bilder/urbackup-ablauf.png)

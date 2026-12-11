# urBackHive

**UrBackup-Sicherungen in pCloud sichern und wiederherstellen**

**Back up and recover UrBackup backups with pCloud**

Beschriebener Stand / Documented version · **0.11.0**

## UrBackup als Grundlage / How UrBackup works

UrBackup ist eine quelloffene Backup-Lösung für mehrere Rechner. Clients erfassen Dateien und unterstützte Volumes. Ein zentraler Server plant die Aufträge und verwaltet die Sicherungsstände. In der Weboberfläche kannst du vorhandene Stände auswählen und daraus Dateien abrufen. [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html)

UrBackup is open-source backup software for multiple computers. Clients capture files and supported volumes. A central server schedules their backups and manages recovery points. In the web interface you can select a backup point and retrieve files from it. [UrBackup feature overview](https://www.urbackup.org/features.html)

![UrBackup-Clients liefern Dateien und Volumes an einen zentralen Server. Dieser verwaltet Dateistände und Images im Sicherungsspeicher. UrBackup clients send files and volumes to a central server that maintains file versions and images in backup storage.](bilder/urbackup-ablauf.png)

| Deutsch | English |
| --- | --- |
| [UrBackup im Detail · Ablauf, Vor- und Nachteile](de/README.md#wie-urbackup-funktioniert) | [UrBackup in detail · workflow, advantages and limitations](en/README.md#how-urbackup-works) |

## Die Cloud-Ergänzung / The cloud copy

urBackHive ergänzt einen vorhandenen UrBackup-Server um eine verschlüsselte Cloud-Kopie. Ein Wiederherstellungspunkt umfasst die erfassten Datei- und Image-Sicherungen sowie den dazu passenden UrBackup-Serverzustand. Die Wiederherstellung reicht vom Abruf einer einzelnen Datei bis zum Wiederaufbau des Servers auf einem Ersatzsystem.

urBackHive adds an encrypted cloud copy to an existing UrBackup server. Each recovery point includes the captured file and image backups and their matching UrBackup server state. Recovery ranges from retrieving a single file to rebuilding the server on a replacement system.

| Deutsch | English |
| --- | --- |
| [Überblick](de/README.md) | [Overview](en/README.md) |
| [Sicherung nach pCloud](de/sicherung.md) | [Backing up to pCloud](en/backup.md) |
| [UrBackup und Btrfs](de/btrfs.md) | [UrBackup and Btrfs](en/btrfs.md) |
| [Wiederherstellung](de/wiederherstellung.md) | [Recovery](en/recovery.md) |
| [Betrieb und Notfallvorsorge](de/betrieb.md) | [Operation and disaster preparedness](en/operations.md) |

![Datei- und Image-Sicherungen fließen vom UrBackup-NAS verschlüsselt nach pCloud. Von dort können Daten auf einer Ersatzumgebung wiederhergestellt werden. File and image backups move from the UrBackup NAS to pCloud as encrypted copies and can be recovered on a replacement system.](bilder/ueberblick.png)

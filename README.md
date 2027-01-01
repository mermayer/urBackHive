# urBackHive

**[Deutsch](de/README.md) · [English](en/README.md)** &nbsp; | &nbsp; urBackHive **0.15.0 R5** · urBackHive Rescue **0.7.0**

**Eine Datei zurückholen oder den ganzen Server wiederaufbauen?** UrBackup sichert deine Rechner auf dem NAS. urBackHive kopiert die Sicherungen und den passenden UrBackup-Katalog verschlüsselt nach pCloud. Mit urBackHive Rescue kannst du unter Windows auch bei ausgefallenem NAS auf geeignete Sicherungsstände zugreifen.

**Need one file or a whole server?** UrBackup backs up your computers to a NAS. urBackHive copies the backups and their matching UrBackup catalog to pCloud in encrypted form. On Windows, urBackHive Rescue can retrieve files from supported backups even if the NAS is down.

![Vom PC über UrBackup auf dem NAS zur verschlüsselten Cloud-Kopie. Rescue kann eine geprüfte Offlinekopie oder pCloud auch ohne das NAS lesen. PCs back up to a NAS, which sends an encrypted copy to pCloud. Rescue can read from pCloud or a verified offline drive without the NAS.](bilder/ueberblick.png)

## Was ist ausgefallen? · What went wrong?

| Deutsch | English |
| --- | --- |
| [Eine Datei oder ein ganzer Ordner fehlt](de/rescue.md#dateien-und-ordner-zurückholen) | [A file or folder is missing](en/rescue.md#recover-files-and-folders) |
| [Ich möchte ein Image schreibgeschützt durchsuchen](de/rescue.md#ein-image-im-explorer-öffnen) | [I want to browse an image read-only](en/rescue.md#browse-an-image-in-explorer) |
| [Windows startet nicht mehr](de/rettungsmedium.md) | [Windows will not start](en/recovery-media.md) |
| [NAS und Internet sind ausgefallen](de/geraete.md#die-offlinekopie) | [Both the NAS and internet access are down](en/devices.md#the-offline-copy) |
| [Der UrBackup-Katalog oder das ganze NAS fehlt](de/wiederherstellung.md) | [The UrBackup catalog or the entire NAS is gone](en/recovery.md) |

## Wie funktioniert es? · How does it work?

[UrBackup](https://www.urbackup.org/features.html) verwaltet die lokalen Datei- und Image-Sicherungen. Ein PC kann zum Beispiel seine Dokumente täglich und sein Systemlaufwerk sonntags sichern. Bei einem Ausfall am Mittwoch können die Dokumente in der Cloud jünger sein als das Windows-Image. Deshalb zeigt urBackHive beide Zeitpunkte pro Gerät.

[UrBackup](https://www.urbackup.org/features.html) manages local file and disk image backups. A PC might back up documents every day and its system drive on Sundays. If it fails on Wednesday, the documents in the cloud may be newer than the Windows image. urBackHive shows both dates for each computer.

![Die UrBackup-Clients senden Dateien und Volumes an einen zentralen Server. UrBackup clients send files and volumes to a central server.](bilder/urbackup-ablauf.png)

## Wegweiser · Guide

| Deutsch | English |
| --- | --- |
| [UrBackup verstehen und Lösungen vergleichen](de/README.md#wie-urbackup-funktioniert) | [How UrBackup works and how it compares](en/README.md#how-urbackup-works) |
| [Erster Upload, Zeitfenster und Aufbewahrung](de/sicherung.md) | [First upload, time windows and retention](en/backup.md) |
| [Btrfs, freier Platz und Cloud-Belegung](de/btrfs.md) | [Btrfs, free space and cloud usage](en/btrfs.md) |
| [Geräte, Löschschutz und Offlinekopie](de/geraete.md) | [Computers, deletion safeguards and offline copies](en/devices.md) |
| [Meldungen, Wiederherstellungsproben und E-Mail](de/wartung.md) | [Alerts, restore checks and email](en/maintenance.md) |
| [Wiederherstellung und Weiterbetrieb auf einem Ersatz-NAS](de/wiederherstellung.md) | [Recovery and continuing backups on a replacement NAS](en/recovery.md) |
| [Rescue für Windows und virtuelle Maschinen](de/rescue.md) | [Rescue for Windows and virtual machines](en/rescue.md) |
| [Rettungsmedium mit Hiren’s BootCD PE](de/rettungsmedium.md) | [Recovery media with Hiren’s BootCD PE](en/recovery-media.md) |
| [HTTPS, Einstellungen und Notfallvorsorge](de/betrieb.md) | [HTTPS, settings and disaster preparedness](en/operations.md) |

**Über diese Seiten.** Dieses Repository beschreibt das Konzept und die Bedienung. Die Schaubilder verwenden vereinfachte Beispiele. Für eine Wiederherstellung benötigst du deine eigenen Sicherungen, die passenden Werkzeuge und bei verschlüsselten Kopien den zugehörigen Schlüssel.

**About these pages.** This repository explains the design and how to use it. The diagrams use illustrative examples. Recovery requires your own backups, compatible tools and the matching key for encrypted copies.

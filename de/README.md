# urBackHive im Überblick

[Startseite](../README.md) · [English](../en/README.md) · **0.15.0 R5** · Rescue 0.7.0

**UrBackup** sichert die Rechner. **urBackHive** läuft auf dem NAS und hält eine verschlüsselte Kopie in pCloud bereit. **urBackHive Rescue** ist die Windows-Anwendung für die Wiederherstellung. Wenn das NAS ausfällt, kannst du mit Zugang und Schlüssel auch direkt aus pCloud lesen. Ohne Internet brauchst du eine vorher erstellte Offlinekopie.

[Erste Sicherung](sicherung.md) · [Geräte und Löschschutz](geraete.md) · [Meldungen](wartung.md) · [Rescue für Windows](rescue.md) · [Startmedium](rettungsmedium.md)

## Wie UrBackup funktioniert

UrBackup ist eine quelloffene Backup-Lösung mit einem zentralen Server und einem Client auf jedem zu sichernden Rechner. Der Server kann zum Beispiel auf einem NAS laufen. Er plant die Sicherungen, ordnet sie dem jeweiligen Rechner zu und verwaltet den Sicherungsspeicher. In seiner Weboberfläche siehst du die letzten Sicherungen, laufende Aufträge, Statistik und Fehler mehrerer Rechner an einem Ort. [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html)

![Links erfassen Clients Dateien und unterstützte Volumes. In der Mitte plant und katalogisiert der UrBackup-Server die Sicherungen. Rechts liegen die Dateistände und Abbilder im Sicherungsspeicher.](../bilder/de/urbackup-ablauf.png)

### Vom Auftrag zum Sicherungsstand

1. **Umfang und Zeitplan festlegen.** Für jeden Rechner lässt sich festlegen, welche Verzeichnisse oder Volumes gesichert werden. Datei- und Image-Sicherungen haben eigene Intervalle. Der Server startet fällige Aufträge im erlaubten Zeitfenster, wenn der Client erreichbar ist. Für Rechner außerhalb des lokalen Netzes lässt sich ein eigener Internetmodus einrichten. [UrBackup-Handbuch zu Client- und Internet-Einstellungen](https://www.urbackup.org/administration_manual.html)
2. **Daten im laufenden Betrieb erfassen.** Unter Windows nutzt UrBackup die Volumeschattenkopie VSS. Der Client liest dabei aus einem festgehaltenen Zustand, während der Rechner weiter benutzt werden kann. Unter Linux hängen die Möglichkeiten für Momentaufnahmen und Images von der Client-Version, dem Dateisystem und der Einrichtung ab. [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html) · [Client-Versionshistorie](https://www.urbackup.org/client_changelog.html)
3. **Voll- und Inkrementsicherungen speichern.** Eine Vollsicherung erfasst den ausgewählten Bestand. Bei einer inkrementellen Dateisicherung verarbeitet UrBackup vor allem neue und geänderte Dateien. Der fertige Stand lässt sich dennoch als zusammenhängender Dateibaum öffnen. Bei einem inkrementellen Image werden geänderte belegte Datenträgerbereiche übertragen. Beim ersten Lauf fällt meist die größte zu übertragende und neu gespeicherte Datenmenge an. [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html) · [UrBackup-Handbuch zu Wiederherstellung und Speicher](https://www.urbackup.org/administration_manual.html)
4. **Alte Stände verwalten.** UrBackup katalogisiert die Sicherungen nach Rechner, Typ und Zeitpunkt. Für vollständige und inkrementelle Datei- und Image-Sicherungen lassen sich eigene Mindest- und Höchstzahlen festlegen. Die Serverwartung räumt alte Stände nach diesen Regeln auf. [UrBackup-Handbuch zur Aufbewahrung](https://www.urbackup.org/administration_manual.html)

### Dateien und Laufwerke wiederherstellen

Eine **Dateisicherung** hält ausgewählte Verzeichnisse und ihre Versionen fest. In der UrBackup-Weboberfläche wählst du Rechner und Zeitpunkt. Dort kannst du Dateien einzeln herunterladen oder Ordner im Rahmen der Größenbegrenzung als ZIP abrufen. Ein **Image** ist ein Abbild der gesicherten Volumes mit Dateisystem, vorhandenen Programmen und Systemdateien, soweit sie auf diesen Volumes liegen. Startet der betroffene Rechner nach einem Laufwerksdefekt nicht mehr, kannst du ein unterstütztes Image mit einem bootfähigen UrBackup-Rettungsmedium auf ein geeignetes Ersatzlaufwerk zurückspielen. Für einen startfähigen Rechner müssen die benötigten Systempartitionen im Sicherungsumfang enthalten sein. [UrBackup-Handbuch zur Wiederherstellung](https://www.urbackup.org/administration_manual.html)

![Datei-Restore führt über Rechner, Zeitpunkt und Datei im UrBackup-Webbrowser. Image-Restore führt über das Rettungsmedium zur Auswahl von Abbild und Ersatzlaufwerk.](../bilder/de/urbackup-wiederherstellung.png)

**Beispiel.** Ein Heim-PC sichert seine Dokumente täglich und sein Systemlaufwerk sonntags. Wird am Mittwoch eine Datei versehentlich überschrieben, kannst du die Fassung vom Dienstag öffnen. Fällt das Laufwerk aus, spielst du das Sonntags-Image auf ein Ersatzlaufwerk zurück und ergänzt die neueren Dokumente aus der Dateisicherung. Wie aktuell beide Teile sind, hängt vom letzten erfolgreichen Lauf des jeweiligen Typs ab.

### Vorteile im Alltag

- **Zentrale Verwaltung für mehrere Rechner.** Ein Server bündelt Aufträge und Ergebnisse. Windows-, Linux- und macOS-Clients lassen sich für Dateisicherungen zusammen betreiben. Datei- und Image-Sicherungen können dort kombiniert werden, wo der Client und die Volumes unterstützt sind. [UrBackup-Systemunterstützung](https://www.urbackup.org/system_support.html) · [Unterstützte Image-Volumes](https://www.urbackup.org/features.html)
- **Schneller Zugang zu früheren Dateiversionen.** Bei einem versehentlichen Löschen reicht der Abruf aus einem Dateistand im lokalen Netz. Wer ein ganzes Laufwerk zurückholen muss, hat dafür den Image-Restore. [UrBackup-Handbuch zur Wiederherstellung](https://www.urbackup.org/administration_manual.html)
- **Wiederverwendung von Daten.** UrBackup kann identische Dateien mehrerer Rechner einmalig speichern und mehrfach referenzieren. Auf einem passend eingerichteten Btrfs-Speicher können mehrere Sicherungsstände zudem unveränderte Bereiche teilen. Wie viel Platz das spart, hängt von den Daten und der Einrichtung ab. [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html) · [UrBackup und Btrfs](btrfs.md)

### Nachteile und Grenzen

- **Ein eigener Server braucht Pflege.** Zusätzlich zu den Clients fallen Server-Updates, freier Speicher, Zugriffsrechte und die Kontrolle fehlgeschlagener Läufe an. Für den vollständigen Wiederaufbau des Servers gehören die aktiven Datenbankdateien und der zugehörige Sicherungsbestand zusammen. [UrBackup-Handbuch zu Betrieb und Speicher](https://www.urbackup.org/administration_manual.html)
- **Image-Unterstützung hängt vom System ab.** Die Funktionsliste nennt NTFS-Volumes unter Windows und unterstützte ext- oder XFS-Dateisysteme unter Linux. Dynamische Volumes zählen zu den Einschränkungen. Vor dem Ernstfall lässt sich prüfen, ob das Rettungsmedium das Laufwerk und das Netzwerk auf der vorgesehenen Hardware erkennt. [Unterstützte Image-Volumes](https://www.urbackup.org/features.html) · [UrBackup-Handbuch zur Image-Wiederherstellung](https://www.urbackup.org/administration_manual.html)
- **Speicherwahl und Standort zählen.** Der Sicherungsspeicher muss die von UrBackup benötigten Dateisystemfunktionen unterstützen, etwa Links im Dateibaum. Viele Versionen und große Images beanspruchen Platz. Für den Ausfall des Servers oder den Verlust des Standorts braucht es eine separate Kopie. Auch im Internetmodus sichert der Client auf den dafür eingerichteten eigenen UrBackup-Server. [UrBackup-Systemunterstützung](https://www.urbackup.org/system_support.html) · [UrBackup-Funktionsübersicht](https://www.urbackup.org/features.html)

### Vergleich mit anderen Backup-Lösungen

| Lösung | Wo sie ihre Stärke hat | Was im Betrieb dazukommt |
| --- | --- | --- |
| **UrBackup** | Zentrale Weboberfläche und lokale Datei- und Image-Sicherungen für mehrere Rechner. | Einen eigenen Server und geeigneten Speicher betreiben. Eine ausgelagerte Kopie gesondert einplanen. |
| **restic** | Verschlüsselte, deduplizierte Dateisicherungen direkt in ein Repository, etwa über SFTP oder S3. Der Ansatz passt zu skriptgesteuerten, ausgelagerten Dateisicherungen. | Zeitplanung und zentrale Überwachung kommen durch zusätzliche Werkzeuge hinzu. Für einen startfähigen System-Restore braucht es einen eigenen Ablauf. [Repository-Ziele](https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html) · [Zeitplanung und Sicherung](https://restic.readthedocs.io/en/stable/040_backup.html#scheduling-backups) |
| **Veeam Agent für Microsoft Windows Free** | Ein Windows-Rechner kann nach Zeitplan auf ein lokales Laufwerk oder eine Freigabe sichern. Das Rettungsmedium unterstützt die Wiederherstellung eines ganzen Systems. | Im eigenständigen Betrieb der Free Edition ist ein Backupjob pro Client vorgesehen. Die Einrichtung erfolgt am Windows-Rechner. [Free Edition](https://helpcenter.veeam.com/docs/agentforwindows/userguide/license_editions.html?ver=13) · [Rettungsmedium](https://helpcenter.veeam.com/docs/agentforwindows/userguide/recovery_media.html?ver=13) |
| **NAS-Snapshots, etwa auf Btrfs** | Frühere Stände bereits gespeicherter NAS-Daten lassen sich schnell verfügbar halten. Unveränderte Blöcke können gemeinsam genutzt werden. | Der Snapshot umfasst die Daten im jeweiligen NAS-Dateibaum. Für eine unabhängige Kopie braucht es eine zusätzliche Sicherung oder Replikation auf ein weiteres Speichermedium oder System. [Btrfs-Snapshots und Subvolumes](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html) |

## Die Cloud-Ergänzung mit urBackHive

UrBackup erfasst Dateien und Images der angeschlossenen Rechner und bewahrt sie für die schnelle Wiederherstellung im lokalen Netz auf. urBackHive erstellt auf dem NAS einen konsistenten Stand dieser Sicherungen und kopiert ihn verschlüsselt nach pCloud. Damit stehen Daten und UrBackup-Katalog auch dann zur Verfügung, wenn das ursprüngliche NAS ausfällt.

![UrBackup sichert Clients auf dem NAS. urBackHive erstellt daraus eine verschlüsselte pCloud-Kopie.](../bilder/de/sicherung.png)

## Was die Cloud-Kopie umfasst

| Bestandteil | Bedeutung bei der Wiederherstellung |
| --- | --- |
| Dateisicherungen | Frühere Stände von Dokumenten, Ordnern und anderen gesicherten Dateien lassen sich wieder öffnen. |
| Image-Sicherungen | Ein gesicherter Datenträger oder eine Partition kann rekonstruiert werden. Unterstützte Raw-CoW-Abbilder lassen sich für den Zugriff auf einzelne Dateien schreibgeschützt öffnen. |
| Aktiver UrBackup-Serverzustand | Datenbank, Katalog, Clientzuordnung, Einstellungen und Serveridentität ermöglichen den Wiederaufbau eines passenden UrBackup-Servers. |

Ein Cloud-Wiederherstellungspunkt hält die Daten und ihren Katalog auf demselben Stand. Eine Datei, die nach der Erfassung erstmals in UrBackup gesichert wird, gelangt mit einer späteren Erfassung in die Cloud.

## Vom ersten Lauf zum Alltag

Beim ersten Lauf entsteht eine **Vollbasis**. Sie enthält alles, was zum Wiederherstellen des ausgewählten Bestands benötigt wird. Folgende Läufe können unveränderte Stände weiterverwenden und die Änderungen als Btrfs-Deltas übertragen. Dadurch hängt der tägliche Upload vor allem davon ab, welche Sicherungen neu hinzugekommen sind und wie viel sich darin geändert hat. [Btrfs-Dokumentation zu Voll- und Änderungsübertragungen](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

urBackHive läuft eigenständig auf dem NAS. Unter **Profile** siehst du Quelle, Ziel, Zeitplan, Aufbewahrung und Uploadregeln zusammen mit dem letzten Ergebnis. Beim Anlegen und Bearbeiten öffnen die Fragezeichen Erklärungen zu den einzelnen Optionen. Die Weboberfläche bietet ein helles und ein dunkles Farbschema. Der Browser merkt sich die Auswahl.

## Was verrät der letzte Lauf?

| Deine Frage | Wo du die Antwort findest |
| --- | --- |
| Wie aktuell ist die Kopie? | In der Übersicht steht, wann urBackHive den Stand **erfasst** hat. Die Bestätigung in pCloud kann Stunden später erfolgen. |
| Welcher Rechner ist wirklich aktuell? | [Geräte](geraete.md) trennt Dateisicherungen, Images und die zu Windows gehörenden Startpartitionen. |
| Warum wartet die Bereinigung? | [Löschschutz](geraete.md#wenn-die-bereinigung-wartet) zeigt, welche Stände geschützt sind und welche Änderung zu prüfen ist. |
| Wurde die Quelle geprüft? | Die [Quellprüfung](wartung.md#die-quellprüfung-lesen) zählt verglichene und ausgelassene Stichproben. |
| Kann ich Daten zurückholen? | Unter [Meldungen](wartung.md) siehst du Bestandsprüfung, zurückgelesene Stichproben und den jeweils geprüften Stand. |
| Wie viel Platz braucht urBackHive? | **Btrfs & Speicher** zeigt die [Belegung pro Cloud-Ziel](btrfs.md#die-belegung-in-pcloud-lesen) neben dem gesamten pCloud-Konto. |

## Welcher Weg passt zum Ausfall?

- **Der PC startet nicht.** Ein vorbereitetes [UEFI-Rettungsmedium](rettungsmedium.md) bietet eine unabhängige Arbeitsumgebung. Bei erreichbarem NAS kannst du ein passendes Windows-Image auch [in einer VM starten](rescue.md#windows-in-einer-vm-starten).
- **Eine Datei fehlt.** Öffne den passenden lokalen Stand oder rufe die benötigte Datei aus pCloud ab.
- **Eine Datei steckt in einem Image.** Öffne das unterstützte Abbild schreibgeschützt und kopiere die benötigte Datei heraus.
- **Der UrBackup-Katalog ist beschädigt.** Stelle den passenden Serverzustand in einer getrennten Instanz wieder her und prüfe seine Zuordnung zu den vorhandenen Daten.
- **Das NAS ist ausgefallen.** Baue UrBackup mit Datenbank und Sicherungsdaten auf einem Ersatz-NAS oder in der Notfall-VM wieder auf. Auf dem Ersatz-NAS kannst du anschließend [die bisherige Sicherungskette prüfen und fortsetzen](wiederherstellung.md#auf-dem-ersatz-nas-weitersichern).

[Sicherung einrichten](sicherung.md) · [Btrfs verstehen](btrfs.md) · [Wiederherstellung auswählen](wiederherstellung.md) · [Notfall vorbereiten](betrieb.md)

# Was Btrfs für UrBackup bringt

[English](../en/btrfs.md) · [Überblick](README.md) · [Sicherung](sicherung.md)

UrBackup kennt einen besonderen Sicherungsmodus für Btrfs. Jede Dateisicherung kann auf dem NAS als eigenes **Subvolume** liegen. Das gibt den Sicherungsständen getrennte Dateibäume, obwohl ihre unveränderten Datenblöcke gemeinsam im selben Dateisystem liegen können. [UrBackup-Handbuch zu Btrfs](https://www.urbackup.org/ServerAdminGuide-v2.5.x.pdf#page=35)

![Zwei Btrfs-Stände teilen die Blöcke A, C und D. Der neuere Stand enthält B′, und der ältere Stand behält B.](../bilder/de/btrfs.png)

## Inkremente nutzen bestehende Datenblöcke

Für eine inkrementelle Dateisicherung kann UrBackup den bisherigen Stand als Ausgangspunkt nehmen. Btrfs erstellt dafür einen Snapshot, der vorhandene Datenblöcke gemeinsam nutzt. UrBackup arbeitet dann die hinzugekommenen, geänderten und entfernten Dateien in den neuen Stand ein. Die vorherige Sicherung bleibt aus ihrem eigenen Snapshot vollständig lesbar. [UrBackup-Handbuch zum Snapshot-Modus](https://www.urbackup.org/ServerAdminGuide-v2.5.x.pdf#page=35)

Das Verfahren heißt **Copy-on-Write**. Im Bild oben referenzieren beide Sicherungsstände A, C und D. Als sich B ändert, belegt die neue Fassung B′ zusätzlich Platz. B bleibt für den älteren Stand verfügbar. Erst wenn die letzte Referenz auf einen alten Block wegfällt, wird sein Platz wieder frei. [Btrfs-Dokumentation zu Subvolumes und Snapshots](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html)

## Was das in der Praxis bedeutet

| Vorteil | Auswirkung |
| --- | --- |
| Weniger doppelte Daten auf dem NAS | Ähnliche Sicherungsstände können große Teile ihres Inhalts gemeinsam nutzen. Ein Stand bleibt als normaler Dateibaum sichtbar. |
| Schnellerer Start eines Inkrements | Btrfs kann den vorherigen Dateibaum als Ausgangspunkt übernehmen. UrBackup kann sich anschließend auf die Änderungen konzentrieren. |
| Raw-CoW-Abbilder | Unterstützte Image-Sicherungen können aufeinander aufbauen und unveränderte Bereiche teilen. Das rekonstruierte Abbild bleibt für den Zugriff auf einzelne Dateien schreibgeschützt nutzbar. |
| Optionale Btrfs-Kompression | Das Dateisystem kann geeignete Daten transparent komprimieren. Die Platzersparnis hängt von den gespeicherten Inhalten und der Einstellung des Volumes ab. |

[UrBackup-Handbuch zu Btrfs und Raw-CoW](https://www.urbackup.org/ServerAdminGuide-v2.5.x.pdf#page=35) · [Btrfs-Dokumentation zur Kompression](https://btrfs.readthedocs.io/en/stable/Compression.html)

## Drei verschiedene Größen

1. **Logische Größe eines Sicherungsstands.** So viele Daten sieht man, wenn man den vollständigen Dateibaum oder das Image betrachtet. Derselbe Block kann in mehreren Ständen zu dieser Summe beitragen.
2. **Belegter Platz auf dem NAS.** Gemeinsam genutzte Blöcke liegen physisch nur einmal im betreffenden Dateisystem. Btrfs-Kompression kann ihre Belegung zusätzlich senken.
3. **Größe des Cloud-Uploads.** Bei der ersten Vollbasis zählt der für den Wiederaufbau nötige Bestand. Später zählt das übertragene Delta samt Serverzustand, abzüglich der erreichten Kompression und zuzüglich Verwaltungsdaten. Die gesamte pCloud-Belegung umfasst auch ältere Stände und Basisdaten.

Die drei Zahlen beantworten unterschiedliche Fragen. Für den Platz auf dem NAS ist die physische Belegung relevant. Für die Dauer des nächsten Cloud-Laufs zählt vor allem die anfallende Übertragungsmenge.

## Warum zusätzlich nach pCloud sichern?

Ein lokaler Snapshot ist schnell verfügbar und teilt die Hardware mit seiner Quelle. Die verschlüsselte Kopie auf pCloud schafft einen zweiten Speicherort für den Wiederaufbau, wenn das NAS oder sein Datenträger ausfällt. Btrfs erleichtert beide Aufgaben. Es macht lokale Stände platzsparend verfügbar und kann nach einer Vollbasis ihre Änderungen für eine getrennte Ablage liefern. [Btrfs-Dokumentation zu Snapshots](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html) · [Btrfs-Dokumentation zu Datenübertragungen](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

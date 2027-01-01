# Was Btrfs für UrBackup bringt

[Startseite](../README.md) · [Überblick](README.md) · [English](../en/btrfs.md) · **0.15.0 R5**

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

## Vier Größen, vier Fragen

1. **Wie groß ist ein Sicherungsstand?** Die logische Größe beschreibt den sichtbaren Dateibaum oder das Image. Derselbe Block kann in mehreren Ständen zu dieser Summe beitragen.
2. **Wie viel Platz belegen die Daten auf dem NAS?** Gemeinsam genutzte Blöcke belegen innerhalb des Dateisystems nur einmal Platz. Btrfs-Kompression kann den Bedarf weiter senken.
3. **Wie viel geht beim nächsten Lauf über die Leitung?** Dafür zählen die Vollbasis oder die nötigen Deltas, der zum Stand gehörende Serverzustand, die Kompression beim Upload und die Verwaltungsdaten.
4. **Wie viel belegt urBackHive in pCloud?** Dazu gehören alle noch benötigten Cloud-Daten einschließlich älterer Basen und noch nicht abgeschlossener Übertragungen. Eine gemeinsam genutzte Basis zählt im selben Ziel nur einmal.

## Warum zwei fast volle Balken harmlos sein können

Öffne **Btrfs & Speicher**. Lies zuerst den Messzeitpunkt und **Frei laut Btrfs** für das gesamte Volume. Die Detailbalken haben einen anderen Maßstab. Sie zeigen, wie viel von den bereits für Dateien und für Verwaltungsdaten zugeteilten Bereichen belegt ist. Zu den Metadaten gehören etwa Dateinamen und Verzeichniseinträge.

![Beispiel mit 1.000 GiB. Das Volume ist zu 40 Prozent belegt. Im zugeteilten Datenbereich sind 392 von 400 GiB belegt, bei den Metadaten 8 von 10 GiB. Weitere 590 GiB sind noch nicht zugeteilt.](../bilder/de/speicher.png)

Im vereinfachten Beispiel mit je einer Kopie sind **400 GiB belegt**. Von den zugeteilten 410 GiB sind 10 GiB frei. Weitere 590 GiB bilden eine **gemeinsame Reserve**. Aus ihr kann Btrfs beide Bereiche erweitern. Die 590 GiB stecken bereits in der groben Rechnung von 600 GiB freiem Platz. Wer beide Angaben addiert, zählt die Reserve doppelt. Bei mehrfach gespeicherten Metadaten oder anderen Speicherprofilen fällt die nutzbare Menge anders aus. Maßgeblich ist die Schätzung des Dateisystems. [Btrfs zur Speicherberechnung](https://btrfs.readthedocs.io/en/latest/btrfs-filesystem.html)

| Was du siehst | Wie du vorgehst |
| --- | --- |
| Große Reserve, aktueller Messwert, keine Gerätefehler | Auch bei hohem Füllstand der Detailbalken reicht zunächst ein Blick auf den Verlauf. |
| Wenig Platz oder schnell schrumpfende Reserve | Prüfe auch andere Anwendungen und Snapshots auf demselben Volume. Plane Platz für die nächste Sicherung und für eine Wiederherstellung ein. |
| Messung veraltet oder Gerätefehler gemeldet | Aktualisiere die Messung. Öffne die Fehlerzähler und vergleiche sie mit dem NAS-Protokoll. Prüfe neue oder steigende Werte auch bei viel freiem Platz. |

Die Reichweite ist eine Schätzung für das **gesamte Volume**. Sie benötigt mindestens drei Tageswerte und steigende Belegung. Unter 10 % freiem Speicher oder weniger als 14 Tagen geschätzter Reichweite warnt urBackHive. Bei der Kompressionsmessung zeigt **Referenziert** auch mehrfach verwendete Daten. Für den Platzgewinn durch Kompression vergleiche **Unkomprimiert** mit **Belegt** im selben Messbereich.

## Die Belegung in pCloud lesen

Wähle **Übersicht → urBackHive in pCloud**. Unter **Btrfs & Speicher** siehst du für jedes Ziel den Messzeitpunkt, die Dateianzahl und die Aufteilung in Datensegmente, separate Dateiindizes sowie Manifeste und Signaturen. Letztere beschreiben die gesicherten Stände und ermöglichen ihre Prüfung. Daneben zeigt urBackHive die Belegung des gesamten pCloud-Kontos.

**Rechenbeispiel.** Im Konto liegen 120 GiB, davon entfallen 50 GiB auf ein einziges urBackHive-Ziel. Die übrigen 70 GiB gehören zu anderen Inhalten. Lädt urBackHive heute 2 GiB hoch und gibt die Aufbewahrung gleichzeitig 1 GiB frei, wächst der aktive Bestand auf 51 GiB.

Papierkorb, frühere Dateirevisionen und fremde Dateien zählen nicht zur aktiven Sicherung. Bei mehreren Zielen vergleiche die Einzelwerte, weil sich Ordner überschneiden können. Achte auf den Zeitstempel. Nach einer fehlgeschlagenen Messung kann noch der letzte erfolgreiche Wert zu sehen sein. **Nicht verfügbar** bedeutet, dass ein Messwert fehlt.

[Wie die Aufbewahrung funktioniert](sicherung.md#vollbasis-folgeaufträge-und-aufbewahrung) · [Wann der freie Platz knapp wird](wartung.md#den-cloud-bestand-kontrollieren)

## Warum zusätzlich nach pCloud sichern?

Ein lokaler Snapshot ist schnell verfügbar und teilt die Hardware mit seiner Quelle. Die verschlüsselte Kopie auf pCloud schafft einen zweiten Speicherort für den Wiederaufbau, wenn das NAS oder sein Datenträger ausfällt. Btrfs erleichtert beide Aufgaben. Es macht lokale Stände platzsparend verfügbar und kann nach einer Vollbasis ihre Änderungen für eine getrennte Ablage liefern. [Btrfs-Dokumentation zu Snapshots](https://btrfs.readthedocs.io/en/stable/btrfs-subvolume.html) · [Btrfs-Dokumentation zu Datenübertragungen](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

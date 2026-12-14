# Die passende Wiederherstellung wählen

[English](../en/recovery.md) · [Überblick](README.md) · [Notfallvorsorge](betrieb.md) · [Wartung](wartung.md) · [Ersatz-NAS](#auf-dem-ersatz-nas-weitersichern)

Beginne mit dem gewünschten Ergebnis. Eine fehlende Datei, eine beschädigte Datenbank und ein ausgefallenes NAS erfordern jeweils einen anderen Umfang. In der Vorschau siehst du, was geladen wird und wie viel Speicher der Arbeitsbereich benötigt. Die Fragezeichen neben den Optionen erklären die Auswahl vor dem Start.

![Drei Wiederherstellungswege. Eine Datei aus dem passenden Stand öffnen, den UrBackup-Katalog mit der Datenbank wiederherstellen oder den vollständigen Server mit Datenbank und Sicherungen neu aufbauen.](../bilder/de/wiederherstellung.png)

| Ausgangslage | Wiederherstellungsweg | Ergebnis |
| --- | --- | --- |
| Ein Ordner oder eine Datei wurde gelöscht | Einen passenden lokalen oder bestätigten Cloud-Stand öffnen | Benötigte Dateien in ein separates Ziel herunterladen |
| Eine Datei liegt in einem Raw-CoW-Abbild | Das unterstützte Image und die Partition schreibgeschützt öffnen | Dateien aus dem Abbild kopieren |
| UrBackup-Datenbank beschädigt, Sicherungsdaten vorhanden | Passenden Serverzustand zurückholen und mit den vorhandenen Daten abgleichen | Katalog einsehen und UrBackup separat öffnen |
| NAS und Sicherungen ausgefallen | Vollständigen Wiederherstellungspunkt aus pCloud laden | UrBackup auf einem Ersatzgerät samt Sicherungsdaten neu aufbauen |

## Eine Datei aus einer Dateisicherung holen

1. Im Bereich **Wiederherstellung** die lokale Ansicht oder die pCloud-Quelle wählen. Bei einem Cloud-Abruf den bestätigten Zeitpunkt auswählen.
2. Den Rechner und den Dateistand auswählen, in dem die gewünschte Fassung vorhanden sein soll.
3. Zum gewünschten Ordner navigieren und die benötigten Dateien einzeln in ein separates Ziel herunterladen. Vor dem Ersetzen vorhandener Arbeitsdateien den Inhalt prüfen.

Der Dateibrowser bietet Downloads für einzelne Dateien. Wenn du einen ganzen Ordner brauchst, kannst du den Sicherungsstand in einen separaten Arbeitsbereich wiederherstellen und den Ordner von dort kopieren.

Beim gezielten Cloud-Abruf liest urBackHive die kompakten oder in Abschnitten gespeicherten Dateiindizes der benötigten Btrfs-Stände. So kann es nur die Segmente abrufen, aus denen sich die ausgewählte Datei zusammensetzt. Lässt sich der zugehörige schreibgeschützte Snapshot noch lesen, kann ein fehlender Index auch für eine ältere Vollbasis ergänzt werden. Dabei werden nur die Indexdaten neu hochgeladen. Fehlt ein gültiger Index für einen benötigten Datenstrom, ist der Rückweg über den ausgewählten Stand samt Basis und benötigten Deltas verfügbar. Die Vorschau zeigt den erwarteten Umfang vor dem Start.

## Dateien aus einem Image lesen

Ein Image enthält den Datenbestand eines Datenträgers oder einer Partition. Für einen verlorenen Ordner reicht oft der Zugriff auf einzelne Dateien im Abbild.

1. In der Image-Auswahl Rechner, Zeitpunkt und Laufwerk wählen. Das Abbild kann lokal vorhanden sein oder aus dem bestätigten pCloud-Stand geladen werden.
2. Eine unterstützte Partition öffnen. urBackHive bindet das Abbild **schreibgeschützt** ein.
3. Die Datei herunterladen und die Ansicht schließen, sobald der Zugriff beendet ist. Für das Zurückspielen des vollständigen Datenträgers stehen die dafür vorgesehenen UrBackup-Wiederherstellungswege zur Verfügung. [UrBackup-Handbuch zur Wiederherstellung von Images](https://www.urbackup.org/administration_manual.html)

## Nur den UrBackup-Serverzustand wiederherstellen

Wenn die Sicherungsdaten auf dem NAS noch vorhanden sind, kann die passende Datenbank aus pCloud zurückgeholt werden. Damit lassen sich gesicherte Rechner, Einstellungen und verfügbare Zeitpunkte wieder einsehen. Die Datenbank enthält die Zuordnung zu den Datei- und Image-Sicherungen. Für das Öffnen dieser Sicherungen braucht der Server die dazugehörigen Daten.

Wähle die Datenbank eines bestätigten Zeitpunkts und stelle sie in einem separaten Arbeitsbereich bereit. Ordne den dazu passenden lokalen Sicherungsbestand zu. Fehlende oder abweichende Daten lassen sich aus pCloud ergänzen. Öffne anschließend die getrennte UrBackup-Instanz und prüfe, ob die erwarteten Rechner, Sicherungsstände und Dateien erreichbar sind.

Eine spätere Übernahme in die vorhandene Installation ist ein eigener, kontrollierter Schritt. Vorab die Zuordnung zwischen Datenbank und Sicherungsdaten abgleichen, neuere lokale Stände berücksichtigen und den bisherigen Zustand für eine Rückkehr sichern. Erst nach Freigabe den Ersatzstand produktiv verwenden.

## Den UrBackup-Bestand aus pCloud wiederaufbauen

1. **Ersatzumgebung vorbereiten.** Auf einem kompatiblen Ersatz-NAS kann ein Installationsassistent die urBackHive-Dienste und den Btrfs-Arbeitsbereich vorbereiten. Alternativ lässt sich die Notfall-VM auf einem geeigneten Rechner starten. Das Wiederherstellungsziel braucht ausreichend freien Speicher für die rekonstruierten Btrfs-Daten und den Serverzustand.
2. **Zugang und Schlüssel bereitstellen.** Verbinde dich mit pCloud und öffne das passende Schlüsselpaket. Für das Lesen in der Notfall-VM genügt das Lesepaket. Für den Weiterbetrieb auf dem Ersatz-NAS brauchst du das vollständige Paket.
3. **Zeitpunkt und Umfang wählen.** Einen bestätigten Cloud-Stand wählen und den kompletten Wiederaufbau mit Datei- und Image-Sicherungen sowie UrBackup-Serverzustand starten.
4. **Daten zurückholen und zuordnen.** urBackHive lädt die für den Zeitpunkt benötigte Vollbasis und die zugehörigen Änderungen, prüft sie und setzt Daten und Katalog passend zusammen.
5. **Ersatzserver öffnen.** UrBackup zunächst getrennt öffnen. Die erwarteten Rechner und Datenstände prüfen und eine wichtige Datei öffnen. Danach kann die Ersatzinstanz für den produktiven Betrieb vorbereitet werden.
Plane **Downloadmenge und freien Platz** getrennt. Die Vorschau berücksichtigt den Platz für die wiederhergestellten Daten, den gleichzeitig benötigten Puffer und Reserven. Auch wenn eine Cloud-Kopie stark komprimiert ist, muss der vollständige Datenbestand am Ziel Platz finden.

## Auf dem Ersatz-NAS weitersichern

Ein funktionsfähiger Ersatzserver ist der erste Schritt. Danach muss urBackHive prüfen, ob die wiederhergestellten Btrfs-Stände zu den bereits vorhandenen Daten in pCloud passen. Bei erfolgreichem Abgleich lassen sich die nächsten Änderungen übertragen, ohne alle bisherigen Sicherungen erneut hochzuladen.

![Nach dem vollständigen Wiederaufbau auf dem Ersatz-NAS wird UrBackup isoliert geprüft. Eine passende Basis erlaubt die Fortsetzung. Bei gesperrter Fortsetzung zuerst die Zuordnung prüfen. Eine neue Vollbasis erfordert eine eigene Freigabe.](../bilder/de/ersatz-nas.png)

### Vor der Freigabe

1. **Nur ein aktiver Server.** Halte das alte NAS vom Clientnetz getrennt. Lass den automatischen Cloud-Zeitplan auf dem Ersatz-NAS zunächst ausgeschaltet.
2. **Vollständig wiederherstellen.** Wähle im NAS-Assistenten Btrfs für die Sicherungsdaten und eine geeignete ext4-Ablage für die UrBackup-Datenbank. Stelle den gesamten Stand in einem eigenen Arbeitsbereich wieder her. Für die spätere Fortsetzung benötigst du das vollständige Schlüsselpaket, mit dem urBackHive neue Sicherungsstände signieren kann.
3. **Isoliert kontrollieren.** Öffne den wiederhergestellten UrBackup-Server getrennt vom produktiven Netz. Prüfe Clients, Sicherungszeitpunkte und den Inhalt einer wichtigen Datei. Behalte die schreibgeschützten Stände des vollständigen Wiederaufbaus. Eine einzelne zurückgeholte Datei oder nur der Katalog reichen als Grundlage nicht aus.
4. **Zuordnung prüfen.** Wähle im Assistenten **Erfassung anbinden**. Öffne anschließend **Profile → Ersatz-NAS prüfen → Inkrementelle Fortsetzung prüfen**. Vergleiche Quelle, pCloud-Ziel und Zeitpunkt in der Vorschau. Die Prüfung startet keinen Upload.

### Was bedeutet das Ergebnis?

| Ergebnis | Wie du vorgehst |
| --- | --- |
| Der Stand passt zur Cloud-Kopie. | Wähle **Fortsetzung bestätigen**. Für bereits zugeordnete Daten können die nächsten Änderungen als Deltas übertragen werden. Neue Clients oder Laufwerke ohne passende Basis benötigen eventuell eine eigene Vollübertragung. |
| Die Fortsetzung bleibt gesperrt. | Lass den Zeitplan aus. Prüfe Profil, pCloud-Ordner, Verbindung und die Einbindung der wiederhergestellten Daten. Wiederhole die Prüfung, sobald die Ursache behoben ist. |
| Du willst bewusst neu beginnen. | **Neue Sicherungskette vorbereiten** zeigt die Alternative. Erst **Neue Vollbasis ausdrücklich erlauben** gibt sie frei. Plane genügend Zeit und Speicher für einen möglicherweise vollständigen Upload ein. |

**Was bleibt erhalten?** Bei beiden Freigabewegen schützt urBackHive die bisherigen Cloud-Stände vor der automatischen Bereinigung. Sie können dadurch mehr Speicher belegen, als die normale Aufbewahrung erwarten lässt.

**Nach der Freigabe** kannst du den Zeitplan aktivieren. Warte die erste neue Clientsicherung und die nächste bestätigte Cloud-Kopie ab. Hole anschließend je eine Datei aus einem früheren und dem neuen Stand zurück und prüfe ihren Inhalt. Die [automatische Wiederherstellungsprobe](wartung.md) ergänzt diese gezielte Kontrolle.
Ein vollständiger Wiederaufbau benötigt Platz für die rekonstruierten Daten. Die verschlüsselte Cloud-Größe gibt eine Orientierung für den Download. Die Vorschau für den Arbeitsbereich ist der Maßstab für den freien Speicher auf dem Ersatzgerät.

[Notfallvorsorge](betrieb.md) · [Die Rolle der Btrfs-Basis verstehen](btrfs.md)

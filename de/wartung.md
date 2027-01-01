# Meldungen und Wiederherstellungsproben

[Startseite](../README.md) · [Überblick](README.md) · [English](../en/maintenance.md) · **0.15.0 R5**

**Wie viel weiß ich über meinen letzten Stand?** Unter **Meldungen** findest du die aktuellen Befunde und den nächsten Schritt. Dieser Menüpunkt ersetzt **Wartung**. Das **Protokoll** zeigt auch inzwischen erledigte Ereignisse. Eine Meldung kann mehrere Hinweise zu einem Gerät bündeln.

Prüfe zuerst den Rechner und den Zeitpunkt. Die letzte Bestandsprüfung, eine Dateiprobe und der letzte tatsächliche Windows-Start können drei verschiedene Stände betreffen.

![Quellvergleich und Bestandsprüfung kontrollieren unterschiedliche Dinge. Die Leseprobe holt Daten zurück, die Vollprobe baut den Server getrennt auf und erst ein beobachteter Start bestätigt die Windows-Anmeldung.](../bilder/de/wartung.png)

## Die Quellprüfung lesen

Bei der Erfassung vergleicht urBackHive ausgewählte Dateien aus der Momentaufnahme mit den zugehörigen schreibgeschützten Originalen auf dem NAS. SHA-256 liefert für jeden Vergleich einen digitalen Fingerabdruck. Die Anzeige zählt **Stichproben**, keine Rechner oder Sicherungsstände.

| Beispiel | Bedeutung | Sinnvoller nächster Schritt |
| --- | --- | --- |
| 10 von 10 verglichen | Alle ausgewählten Stichproben stimmen überein. | Prüfe, ob auch die Cloud-Kopie bestätigt wurde. |
| 8 von 10 verglichen | Zwei Vergleiche fehlen. Die Quelle war etwa nicht mehr erreichbar oder hatte sich zwischenzeitlich geändert. | Lies den Grund im Protokoll und kontrolliere den betroffenen Stand. |
| 0 von 10 verglichen | Für diesen Stand liegt kein erfolgreicher Quellvergleich vor. Das allein belegt keinen Datenverlust. | Prüfe die Verfügbarkeit der Originale und hole eine wichtige Datei aus genau diesem Stand zurück. |
| Prüfsummen weichen bei stabiler Quelle ab | Die Daten stimmen beim Vergleich nicht überein. urBackHive gibt die Erfassung nicht frei. | Bewahre die letzte bestätigte Kopie auf und kläre die Ursache auf dem NAS. |

Eine spätere Bestandsprüfung kann den ursprünglichen Quellvergleich nicht nachholen. In Übersicht, Profil und Protokoll bleibt er dem damaligen Auftrag zugeordnet.

## Den Cloud-Bestand kontrollieren

**Bestand prüfen** kontrolliert die Signaturen der Sicherungspunkte, benötigte Basen und Deltas, lokale Basis-Snapshots, Segmentprüfsummen und separate Dateiindizes. Für die Segmente werden die Prüfsummen von pCloud abgefragt. Das spart den vollständigen Rückdownload. Fehlt ein Direktindex, kann der Abruf einzelner Dateien eingeschränkt sein. Bei intakter Sicherungskette bleibt der [Wiederaufbau im Arbeitsbereich](wiederherstellung.md) möglich.

Die automatische Bestandsprüfung ist für pCloud standardmäßig aktiv. Sie wartet auf laufende Aufträge und prüft nach abgeschlossenen Läufen sowie ungefähr täglich im Leerlauf. Bei aktivem Zeitplan erscheint ein Hinweis, wenn der jüngste bestätigte Stand älter als 36 Stunden ist.

Für eine pausierte Bereinigung öffne **Sperre prüfen**. [Was vor einer Bestätigung zu klären ist](geraete.md#wenn-die-bereinigung-wartet). Bei einer Speicherwarnung vergleiche [freien Platz und Messzeit](btrfs.md). Unter **Abhängigkeiten und Notfallpaket** siehst du, warum ältere Stände noch benötigt werden. Die Kontrolle einer extern gelagerten Kopie bleibt deine Aufgabe.

## Daten aus pCloud zurücklesen

Öffne **Meldungen → Prüfergebnisse und Wiederherstellungsproben** beim Profil. Dort kannst du auch einzelne Prüfungen anstoßen. Für den Zeitplan öffne **Prüfplan und E-Mail**. **Schutzregeln** legt Umfang, Grenzwerte und Budget für das jeweilige Profil fest.

| Prüfung | Was verglichen wird | Was offen bleibt |
| --- | --- | --- |
| **Datei testen** | Vollständige indexierte Datei bis 64 MiB mit derselben Datei auf dem NAS per SHA-256. Für größere Dateien kann eine Teilprobe bis 1 MiB erlaubt werden. | Bei einer Teilprobe alle übrigen Bereiche. Bei einer vollständigen Probe alle anderen Dateien. |
| **Image testen** | Bis zu 64 KiB aus einem belegten Bereich eines Raw-CoW-Abbilds. Reine Nullblöcke werden übersprungen. | Dateisystem und Startfähigkeit. |
| **NTFS prüfen** | Zugehörige Startbereiche und ausgewählte Windows-Systemdateien im passenden Systemabbild. | Ob das Betriebssystem tatsächlich startet. |
| **Vollprobe** | Datenbank und Sicherungsbestand werden in einem getrennten Bereich wiederaufgebaut. | Die Kontrolle in UrBackup und der [beobachtete Windows-Start](rescue.md#den-windows-start-prüfen) sind eigene Schritte. |

### Umfang und Datenverbrauch planen

- **Zeitplan.** Aktiviere die Automatik. Wähle für Dateien und Images getrennt zwischen manueller Anforderung, täglich, alle 7 oder alle 30 Tage. Bei einer neuen Einrichtung beginnen beide auf Anforderung. Auch manuelle oder fehlgeschlagene Versuche beeinflussen die nächste Fälligkeit.
- **Auswahl.** Mit **Clients abwechselnd prüfen** kommen bisher ungeprüfte Rechner zuerst an die Reihe. Bei Images wechseln auch die Partitionen. Pro Runde lassen sich 1 bis 12 Dateien berücksichtigen. Bei Bedarf hinterlegst du pro Gerät eine wichtige Datei. Prüfe, ob sie tatsächlich verglichen wurde.
- **Ergebnis.** Fehlen beispielsweise Index oder passender NAS-Stand, bleibt die Probe offen. Ein Erfolg auf einem anderen Rechner erledigt diesen Hinweis nicht. Sieh unter **Stand und Prüfsumme** nach, welche Datei oder welcher Bereich geprüft wurde.
- **Monatsbudget.** Pro Profil gilt es gemeinsam für manuelle und automatische Datei-, Image- und NTFS-Stichproben. 0 bedeutet keine zusätzliche Monatsgrenze. Je Datei- oder Blockprobe können bis zu 1.152 MiB, pro NTFS-Probe bis zu 8 GiB gelesen werden. Bestandsprüfungen, Vollproben, normale Wiederherstellungen und Offlinekopien werden gesondert übertragen.

**Beispiel für einen langsamen Anschluss.** Eine zurückgeholte Datei kann nur 2 MiB groß sein und trotzdem den Abruf eines 512-MiB-Segments auslösen. Vergleiche deshalb geprüfte Dateigröße und heruntergeladene Daten. Bei einer Dateiprobe pro Woche und drei geeigneten Rechnern dauert eine vollständige Runde ungefähr drei Wochen.

### Eine Vollprobe einplanen

Wähle **Nur erinnern**, wenn du den vollständigen Download selbst starten möchtest. Möglich sind Abstände von 30, 90 oder 180 Tagen. Für die automatische Durchführung brauchst du eine ausdrückliche Freigabe, ein separates Testvolume und ein Limit für die geplante Datenmenge. Prüfe Platz, Verbindung und mögliche Zusatzübertragungen vor der Freigabe. Die nächste fällige Prüfung kann bereits den Download auslösen.

Unter **Geräte → Vollprobe vorbereiten** kannst du den Wiederaufbau gezielt vorbereiten. Prüfe danach in der getrennten Instanz den Katalog und öffne eine wichtige Datei. Dokumentiere den richtigen Auftrag unter **Vollprobe dokumentieren**. Für ein Windows-System gehört dazu die beobachtete Anmeldung des getesteten Images. Gib den Testbereich erst nach der Kontrolle frei.

## Warnungen per E-Mail erhalten

1. Öffne **Meldungen → Prüfplan und E-Mail**. Aktiviere **Bei Problemen per E-Mail informieren** und trage die Daten des Mailanbieters, Absender und Empfänger ein.
2. Wähle **Testmail senden**. Kontrolliere Posteingang und Spam-Ordner. Die Annahme durch den Mailserver beweist noch keine Zustellung.
3. Übernimm die Einstellungen mit **Speichern**. **Abbrechen** verwirft die Eingaben. Eine bereits versandte Testmail bleibt versandt.

**Warnung oder Bericht?** Die Warnung fasst neue Hinweise zusammen. Ein täglicher oder wöchentlicher Bericht kann zusätzlich Rechnernamen und Sicherungszeitpunkte enthalten. Wähle dafür einen vertrauenswürdigen Empfänger. Für eine [Offlinekopie](geraete.md#die-offlinekopie) und die externe Rettungsausrüstung solltest du auch den letzten erfolgreichen Lesetest kontrollieren.

**Wenn das NAS ausfällt**, kann es selbst keine Warnmail mehr versenden. Optional gibt es Push über ntfy und ein externes Lebenszeichen. Hierfür müssen die Ziele zuerst administrativ eingerichtet werden. Das Lebenszeichen kommt alle fünf Minuten. Ein unabhängiger Empfänger kann bei Ausbleiben alarmieren. Ein eingetroffenes Lebenszeichen sagt lediglich, dass der Dienst sich gemeldet hat.

[Geräte und Löschschutz](geraete.md) · [Eine bestimmte Datei zurückholen](wiederherstellung.md#eine-datei-aus-einer-dateisicherung-holen) · [Notfallvorsorge](betrieb.md)

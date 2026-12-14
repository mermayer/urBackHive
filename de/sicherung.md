# UrBackup nach pCloud sichern

[English](../en/backup.md) · [Überblick](README.md) · [Wiederherstellung](wiederherstellung.md) · [Wartung](wartung.md)

urBackHive sichert einen zusammengehörigen UrBackup-Stand nach pCloud. Die Erfassung erfolgt auf dem NAS. Während der Übertragung arbeitet UrBackup bereits wieder mit dem lokalen Sicherungsbestand.

![Vier Schritte zur Cloud-Sicherung. urBackHive wartet auf das Ende der laufenden UrBackup-Arbeiten, erfasst Sicherungen und Datenbank, überträgt die verschlüsselte Kopie und bestätigt den Cloud-Stand.](../bilder/de/sicherung.png)

## Voraussetzungen

| Bereitstellen | Dafür wird es gebraucht |
| --- | --- |
| Ein eingerichteter UrBackup-Server | Er erstellt und verwaltet die Sicherungen der Rechner. |
| Ein Btrfs-Speicher für die UrBackup-Sicherungsdaten | Dort kann urBackHive konsistente, schreibgeschützte Momentaufnahmen für die Übertragung erzeugen. Die aktive UrBackup-Datenbank kann auf einem eigenen Volume liegen. |
| Ein pCloud-Konto mit ausreichend Speicher | Es nimmt die verschlüsselten Stände auf. Für die Vollbasis und später noch benötigte Änderungen muss Platz vorhanden sein. |
| Das separat aufbewahrte Wiederherstellungsschlüsselpaket | Es ermöglicht das Entschlüsseln auf einem Ersatzgerät. Die pCloud-Anmeldung dient dem Zugriff auf die Ablage. |

## Ein Profil einrichten

1. **Quelle und Ziel wählen.** Im Profil den UrBackup-Bestand als Quelle und das eingerichtete pCloud-Ziel angeben. Ein eigener Cloud-Ordner hält die Backupkette zusammen.
2. **Erfassung einplanen.** Das Zeitfenster so legen, dass die UrBackup-Sicherungen und die regelmäßige Wartung vorher abschließen können. Bis zum eingestellten Ende wartet urBackHive auf einen freien UrBackup-Server. Die Wartefrist betrifft die Erfassung. Ein bereits laufender Upload hat sein eigenes Zeitfenster.
3. **Übertragung begrenzen.** Ein eigenes Uploadfenster und Geschwindigkeitsgrenzen passend zum Internetanschluss einstellen. Im stärker genutzten Zeitraum kann ein niedrigeres Limit gelten.
4. **Format wählen.** Bei wenig Platz auf dem NAS lässt sich der Upload in einzelnen Segmenten vorbereiten. Wer den gesamten Export puffern möchte, braucht Platz für die komplette verschlüsselte Übertragung. Die Segmentgröße ist einstellbar. Zstandard lässt sich für Vollbasis und Deltas getrennt wählen.
5. **Aufbewahrung festlegen.** Als Vorgabe bleiben die drei jüngsten bestätigten Stände und bis zu zwei zusätzliche ältere Wochenstände verfügbar. Die Anzahl ist einstellbar. Benötigte Basen und Deltas werden bei der Bereinigung berücksichtigt.

## Was bei einem Lauf passiert

**Erfassen.** urBackHive prüft, ob noch UrBackup-Arbeiten laufen. Sobald der Server frei ist, hält urBackHive ihn für die Erfassung kurz kontrolliert an. Es erfasst die abgeschlossenen Btrfs-Sicherungsstände und den dazu passenden aktiven Serverzustand mit Datenbank, Katalog, Einstellungen und Serveridentität. Die zusätzliche Datenbankkopie aus der regulären UrBackup-Wartung bleibt auf dem NAS. Nach der Erfassung startet UrBackup wieder.

**Quelle prüfen.** Sobald UrBackup wieder läuft, vergleicht urBackHive ausgewählte Dateien des eingefrorenen Stands mit den schreibgeschützten Originalen. Eine bestätigte Abweichung stoppt die Freigabe. Konnte ein Vergleich nicht stattfinden, weist der Auftrag die ausgelassenen Stichproben aus. [So liest du das Ergebnis](wartung.md#die-quellprüfung-lesen)

**Übertragen.** urBackHive verschlüsselt die für den Wiederherstellungspunkt benötigten Daten vor dem Versand. Optionale Zstandard-Kompression kann die Übertragungsmenge senken. Der Upload erfolgt in Segmenten. Bei einer Pause oder einer unterbrochenen Verbindung kann derselbe Auftrag die bereits bestätigten Segmente weiterverwenden. Ein unterbrochenes Segment kann erneut übertragen werden. Im segmentierten Modus kann der lokale Puffer kleiner bleiben als die Vollbasis. Bei einer ausstehenden pCloud-Bestätigung behält urBackHive den betroffenen Teil im Puffer. Lass den Puffer bestehen und prüfe den [Auftragsstatus](betrieb.md#bei-einer-unterbrechung).

**Dateien indexieren.** Beim Export geeigneter Btrfs-Vollbasen und Deltas baut urBackHive automatisch einen Dateiindex auf. Dieser beschreibt, in welchen Segmenten die benötigten Dateidaten liegen. Kleine Indizes stehen im verschlüsselten Inhaltsverzeichnis des Sicherungspunkts. Größere Indizes speichert urBackHive in mehreren verschlüsselten Abschnitten. Fehlt für einen Datenstrom ein Index, erscheint ein Hinweis. Der betroffene Stand lässt sich weiterhin über seine Btrfs-Basis und die benötigten Deltas wiederherstellen.

**Bestätigen.** urBackHive prüft die benötigten Cloud-Objekte anhand ihrer Prüfsummen und veröffentlicht einen signierten Abschluss für den Wiederherstellungspunkt. Die Auftragsanzeige unterscheidet wartende, laufende und abgeschlossene Arbeit. Beim ersten Lauf kann die Bestätigung entsprechend der Datenmenge und des Uploadlimits längere Zeit dauern. Danach kontrolliert die [automatische Wartung](wartung.md) den Bestand. Die Rückleseproben für Dateien und Images lassen sich gesondert planen.

## Vollbasis, Folgeaufträge und Aufbewahrung

Eine neue Cloud-Kette beginnt mit der **Vollbasis**. Sie bildet den Ausgangspunkt des Wiederaufbaus. Sobald eine passende Basis vorhanden ist, können Folgeaufträge native **Btrfs-Deltas** übertragen. Ein Delta enthält Änderungen zwischen zwei festgehaltenen Datenständen, darunter neue Daten, geänderte Bereiche und Metadaten. Für vollständig unveränderte Stände kann eine bestehende Übertragung weiterverwendet werden. [Btrfs-Dokumentation zu Voll- und Änderungsübertragungen](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

**Was gilt als unverändert?** Eine neue Momentaufnahme kann die Kennzeichnung des ursprünglichen Btrfs-Stands ändern. Wenn die Herkunft noch passt, kann urBackHive diesen Stand mit der geschützten Vorgängerversion auf dem NAS vergleichen. Zeigt Btrfs keinerlei Änderungen, lässt sich die frühere Übertragung weiterverwenden. Selbst bei gleichen Dateiinhalten können geänderte Zeitstempel ein kleines Delta verursachen. Ein neuer Rechner ohne passenden Vorgänger benötigt eine eigene Basis.

Die Aufbewahrung gibt vor, welche Zeitpunkte zur Auswahl stehen. Eine ältere Basis kann weiterhin Speicher in pCloud belegen, weil ein neuerer Punkt sie für seinen Wiederaufbau benötigt. UrBackup verwaltet die lokale Aufbewahrung, urBackHive verwaltet die bestätigten Cloud-Stände und ihre Abhängigkeiten. Cloud-Bereinigungen über die Aufbewahrung durchführen, damit die benötigte Kette erhalten bleibt. Ist die Cloud-Ablage vorübergehend nicht prüfbar, stellt urBackHive die Bereinigung zurück und meldet das im Protokoll.

**Beispiel für die Wochenstände.** Liegen die drei jüngsten Punkte auf Montag, Dienstag und Mittwoch, kann der letzte bestätigte Stand der Vorwoche als zusätzlicher Wochenstand bleiben. Ist der Sonntag noch einer der drei jüngsten Punkte, zählt seine Woche bereits als abgedeckt. Bei der Auswahl weiterer Wochen zählt die Zeitzone des Profils. Benötigte Basen können älter sein als alle sichtbaren Zeitpunkte.

**Beispiel.** Ein Rechner sichert einen neuen Dateistand am Nachmittag. Beim nächsten geplanten Lauf hält urBackHive diesen abgeschlossenen Stand zusammen mit der passenden Datenbank fest. Bei vorhandener Basis gehen die Änderungen verschlüsselt nach pCloud. Die zugehörigen Dateiversionen werden nach der Bestätigung über den neuen Wiederherstellungspunkt auswählbar.

[Speicher und Upload richtig einordnen](btrfs.md) · [Betrieb und Notfallvorsorge](betrieb.md)

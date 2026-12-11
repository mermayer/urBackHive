# UrBackup nach pCloud sichern

[English](../en/backup.md) · [Überblick](README.md) · [Wiederherstellung](wiederherstellung.md)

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
2. **Erfassung einplanen.** Das Zeitfenster so legen, dass die UrBackup-Sicherungen und die regelmäßige Wartung vorher abschließen können. Bis zum eingestellten Ende wartet urBackHive auf einen freien UrBackup-Server.
3. **Übertragung begrenzen.** Ein eigenes Uploadfenster und Geschwindigkeitsgrenzen passend zum Internetanschluss einstellen. Im stärker genutzten Zeitraum kann ein niedrigeres Limit gelten.
4. **Aufbewahrung festlegen.** Als Vorgabe bleiben die drei jüngsten bestätigten Stände und bis zu zwei zusätzliche ältere Wochenstände verfügbar. Die Anzahl ist einstellbar. Benötigte Basen und Deltas werden bei der Bereinigung berücksichtigt.

## Was bei einem Lauf passiert

**Erfassen.** urBackHive prüft, ob noch UrBackup-Arbeiten laufen. Sobald der Server frei ist, hält urBackHive ihn für die Erfassung kurz kontrolliert an. Es erfasst die abgeschlossenen Btrfs-Sicherungsstände und den dazu passenden aktiven Serverzustand mit Datenbank, Katalog, Einstellungen und Serveridentität. Die zusätzliche Datenbankkopie aus der regulären UrBackup-Wartung bleibt auf dem NAS. Nach der Erfassung startet UrBackup wieder.

**Übertragen.** urBackHive verschlüsselt die für den Wiederherstellungspunkt benötigten Daten vor dem Versand. Optionale Zstandard-Kompression kann die Übertragungsmenge senken. Der Upload erfolgt in Segmenten. Bei einer Pause oder einer unterbrochenen Verbindung kann derselbe Auftrag die bereits bestätigten Segmente weiterverwenden. Ein unterbrochenes Segment kann erneut übertragen werden. Im segmentierten Modus kann der lokale Puffer kleiner bleiben als die Vollbasis.

**Dateien indexieren.** Beim Export geeigneter Btrfs-Vollbasen und Deltas baut urBackHive automatisch einen Dateiindex auf. Dieser beschreibt, in welchen Segmenten die benötigten Dateidaten liegen. Kleine Indizes stehen im verschlüsselten Inhaltsverzeichnis des Sicherungspunkts. Größere Indizes speichert urBackHive ab 0.11.0 in mehreren verschlüsselten Abschnitten. Fehlt für einen Datenstrom ein Index, erscheint ein Hinweis. Der betroffene Stand lässt sich weiterhin über seine Btrfs-Basis und die benötigten Deltas wiederherstellen.

**Bestätigen.** urBackHive prüft die benötigten Cloud-Objekte anhand ihrer Prüfsummen und veröffentlicht einen signierten Abschluss für den Wiederherstellungspunkt. Die Auftragsanzeige unterscheidet wartende, laufende und abgeschlossene Arbeit. Beim ersten Lauf kann die Bestätigung entsprechend der Datenmenge und des Uploadlimits längere Zeit dauern.

## Vollbasis, Folgeaufträge und Aufbewahrung

Eine neue Cloud-Kette beginnt mit der **Vollbasis**. Sie bildet den Ausgangspunkt des Wiederaufbaus. Sobald eine passende Basis vorhanden ist, können Folgeaufträge native **Btrfs-Deltas** übertragen. Ein Delta enthält Änderungen zwischen zwei festgehaltenen Datenständen, darunter neue Daten, geänderte Bereiche und Metadaten. Für vollständig unveränderte Stände kann eine bestehende Übertragung weiterverwendet werden. [Btrfs-Dokumentation zu Voll- und Änderungsübertragungen](https://btrfs.readthedocs.io/en/stable/Send-receive.html)

Die Aufbewahrung gibt vor, welche Zeitpunkte zur Auswahl stehen. Eine ältere Basis kann weiterhin Speicher in pCloud belegen, weil ein neuerer Punkt sie für seinen Wiederaufbau benötigt. UrBackup verwaltet die lokale Aufbewahrung, urBackHive verwaltet die bestätigten Cloud-Stände und ihre Abhängigkeiten. Cloud-Bereinigungen über die Aufbewahrung durchführen, damit die benötigte Kette erhalten bleibt. Ist die Cloud-Ablage vorübergehend nicht prüfbar, stellt urBackHive die Bereinigung zurück und meldet das im Protokoll.

**Beispiel.** Ein Rechner sichert einen neuen Dateistand am Nachmittag. Beim nächsten geplanten Lauf hält urBackHive diesen abgeschlossenen Stand zusammen mit der passenden Datenbank fest. Bei vorhandener Basis gehen die Änderungen verschlüsselt nach pCloud. Die zugehörigen Dateiversionen werden nach der Bestätigung über den neuen Wiederherstellungspunkt auswählbar.

[Speicher und Upload richtig einordnen](btrfs.md) · [Betrieb und Notfallvorsorge](betrieb.md)

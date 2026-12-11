# Betrieb und Notfallvorsorge

[English](../en/operations.md) · [Überblick](README.md) · [Wiederherstellung](wiederherstellung.md)

Ein bestätigter Cloud-Stand schützt den UrBackup-Bestand bei einem Ausfall des NAS. Für den Wiederaufbau brauchst du zusätzlich eine startfähige Umgebung, Zugriff auf pCloud und das persönliche Schlüsselpaket. Diese Dinge lassen sich vor einem Ausfall zusammenstellen.

## Das persönliche Notfallpaket

| Bestandteil | Im Notfall gebraucht für |
| --- | --- |
| Passende Notfall-VM oder Installationspaket für ein Ersatz-NAS | Eine Umgebung starten, die den gesicherten UrBackup-Stand wieder lesen kann |
| Persönliches, geschütztes Wiederherstellungsschlüsselpaket | Die verschlüsselte Sicherung öffnen und prüfen |
| Zugangsmöglichkeit zum pCloud-Konto und Kenntnis des Sicherungsordners | Den bestätigten Cloud-Stand finden und herunterladen |
| Anleitung und verfügbarer Arbeitsbereich | Zwischen Einzelabruf und vollständigem Wiederaufbau wählen und ausreichend Platz bereitstellen |

Bewahre eine Kopie des Notfallpakets außerhalb des NAS auf, etwa auf einem geschützten externen Datenträger. Die Informationen zum Entsperren des Schlüsselpakets separat verfügbar halten. So lassen sich Zugriff und Entschlüsselung auch nach dem Verlust des ursprünglichen Geräts wieder zusammenführen.

Das Notfallpaket soll zur eingesetzten UrBackup-Version und zur erwarteten Wiederherstellungsumgebung passen. Nach einer Änderung des Servers die benötigte Rettungsumgebung und die Anleitung überprüfen.

## Zeitplan und Übertragung im Alltag

- Das Erfassungsfenster nach den üblichen Client-Sicherungen und der UrBackup-Wartung einplanen. Den Fortschritt aktiver UrBackup-Aufgaben beim Planen berücksichtigen.
- Uploadgrenzen nach Netzlast einstellen. Ein großzügigeres Zeitfenster eignet sich für die erste Vollbasis. Änderungen im Alltag lassen sich über die Btrfs-Basis weitergeben.
- In der Übersicht **Zeitpunkt der Erfassung** und **Bestätigung in pCloud** im Blick behalten. Bei einem langsamen Upload kann der Abschluss deutlich später liegen als der gesicherte Datenstand.
- Wird eine Übertragung unterbrochen, denselben Auftrag fortsetzen. Bereits bestätigte Teile können wiederverwendet werden. Eine Pause kann die Internetverbindung während einer langen Übertragung freigeben.
- Freien Platz sowohl am NAS als auch im pCloud-Konto kontrollieren. Auf dem NAS können ältere, noch benötigte Snapshots Datenblöcke belegen. In pCloud gilt das für benötigte Basen und Deltas.

## Weboberfläche und Protokoll

Die Übersicht zeigt laufende Aufträge und den letzten bestätigten Cloud-Stand. Im Protokoll stehen auch Wechsel der Uploadlimits nach Zeitplan, Übertragungsunterbrechungen und fehlende Dateiindizes. Die Speicheransichten helfen dabei, die Btrfs-Belegung auf dem NAS und den Füllstand des pCloud-Kontos einzuschätzen. Die Uploadanzeige weist die Kompression anhand der bereits verarbeiteten Segmente aus.

Das sichtbare Protokoll lässt sich als Text exportieren. Mit Einrichtungsrechten kannst du **Protokoll und Übersicht leeren**. Danach zeigt die Übersicht laufende und seit dem Leeren neu abgeschlossene Aufträge. Der letzte bestätigte Cloud-Stand bleibt sichtbar. Die für Fortsetzung, Wiederherstellung und Aufbewahrung benötigten Auftragsdaten bleiben verfügbar.

## UrBackup-Server aktualisieren

Für einen unterstützten UrBackup-Docker-Einzelcontainer kann die Weboberfläche nach einem Update suchen und es nach Freigabe installieren. Der Wechsel erfolgt bei ruhenden Aufträgen. urBackHive sichert den Serverzustand, prüft die Weboberfläche nach dem Start und hält den bisherigen Stand für eine kontrollierte Rückkehr bereit. Bei Docker-Compose-Installationen erfolgt die Aktualisierung über die Compose-Konfiguration.

Nach einem erfolgreichen Wechsel erinnert die Oberfläche mit **Notfallpaket aktualisieren** daran, die Rettungsumgebung auf die neue UrBackup-Version abzustimmen. Der Hinweis bleibt sichtbar, bis du die Aktualisierung des Pakets bestätigst.

## Wenn etwas wiederhergestellt werden muss

1. Den benötigten Rechner, die richtige Datei und den Zeitraum bestimmen. Bei einem einzelnen verlorenen Dokument den gezielten Abruf wählen.
2. Vor dem Download den Wiederherstellungsumfang und den freien Zielplatz prüfen. Bei einem Komplettausfall ein Ersatzsystem mit separat verfügbarem Arbeitsbereich verwenden.
3. Sicherungszeitpunkt und Dateiinhalte nach dem Abruf kontrollieren. Beim gesamten Server zunächst die getrennte Instanz öffnen und den erwarteten UrBackup-Katalog mit den wiederhergestellten Sicherungen abgleichen.
4. Vor einer produktiven Übernahme den bisherigen Datenbestand und die Servereinstellungen für einen Rückweg aufbewahren. Einen abgeschlossenen Restore erst dann zum produktiven Stand machen, wenn alles Benötigte darin erreichbar ist.

[Wiederherstellungswege im Detail](wiederherstellung.md) · [Cloud-Sicherung einrichten](sicherung.md)

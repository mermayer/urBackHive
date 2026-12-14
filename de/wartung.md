# Wartung und Wiederherstellungsproben

[English](../en/maintenance.md) · [Überblick](README.md) · [Sicherung](sicherung.md) · [Wiederherstellung](wiederherstellung.md)

**Welche Aussage gilt für meinen letzten Stand?** Eine bestätigte Cloud-Kopie und eine gelungene Wiederherstellungsprobe können verschiedene Zeitpunkte betreffen. Vergleiche unter **Wartung** zuerst den Stand der letzten Sicherung mit dem Stand der letzten Probe.

![Die Quellprüfung vergleicht Original und Snapshot. Die Bestandsprüfung kontrolliert die Cloud-Kette. Eine Wiederherstellungsprobe liest eine Datei oder einen Image-Block zurück und vergleicht ihn mit dem NAS.](../bilder/de/wartung.png)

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

**Speicher und Wiederaufbau.** Die Wartung zeigt den freien Platz auf dem Btrfs-Volume und im gesamten pCloud-Konto. Sie warnt bei weniger als 10 % freiem Platz oder einer geschätzten Restlaufzeit unter 14 Tagen. Für die Schätzung braucht es mindestens drei Tageswerte und steigende Belegung. Auch andere Daten im Konto beeinflussen die Prognose. Unter **Abhängigkeiten und Notfallpaket** siehst du, warum ältere Stände noch gebraucht werden und ob die vorgesehene UrBackup-Version passt. Eine separat gelagerte Offlinekopie musst du selbst auf Aktualität prüfen.

## Daten aus pCloud zurücklesen

Unter **Wartung → Prüfungen und Meldungen** kannst du beide Proben unabhängig voneinander planen. Die Schaltflächen beim Profil starten eine einzelne Probe.

| Aktion | Was aus pCloud zurückkommt | Was ein Erfolg belegt |
| --- | --- | --- |
| **Datei testen** | Eine vollständige, indexierte Datei bis 1 MiB | Die SHA-256-Prüfsumme der zurückgelesenen Datei stimmt mit der Datei im passenden NAS-Snapshot überein. |
| **Image testen** | Bis zu 64 KiB aus einem belegten Bereich eines Raw-CoW-Abbilds | Der geprüfte Block stimmt per SHA-256 mit dem lokalen Block überein. Leere Bereiche und reine Nullblöcke werden übersprungen. |

Für die Image-Probe bleibt das Abbild geschlossen. Ob ein Betriebssystem startet, lässt sich erst mit einer entsprechenden Systemwiederherstellung prüfen. Auch für die Funktionsprüfung des gesamten UrBackup-Servers brauchst du einen [isolierten Wiederaufbau](wiederherstellung.md#den-urbackup-bestand-aus-pcloud-wiederaufbauen).

**Zeitplan und Clientwechsel**

1. Aktiviere **Automatisch prüfen** für geplante Proben. Wähle je Prüfart **Nur auf Anforderung**, **Täglich**, **Alle 7 Tage** oder **Alle 30 Tage**. Bei einer neuen Einrichtung stehen beide Proben auf Anforderung. Jeder Versuch setzt das jeweilige Intervall neu in Gang, auch ein manueller oder fehlgeschlagener.
2. Lass **Clients abwechselnd prüfen** eingeschaltet, wenn mehrere Rechner gesichert werden. Pro Profil und Prüfart kommt zuerst ein noch ungeprüfter Rechner an die Reihe, danach der am längsten nicht geprüfte. Bei Images wechseln auch die Partitionen. Ohne Wechsel zählt der neueste passende Stand über alle Rechner.
3. Öffne **Letzte Prüfung je Client und Partition**. Dort siehst du, welcher Rechner wann geprüft wurde. Die erfolgreiche Prüfung eines anderen Rechners hebt eine bestehende Warnung nicht auf.

**Beispiel mit drei Rechnern.** Bei einer Dateiprobe alle sieben Tage kommt pro Termin ein Rechner an die Reihe. Sind alle drei durchgehend verfügbar und geeignet, dauert eine Runde etwa drei Wochen. Für eine bestimmte Datei aus einem bestimmten Stand verwende die [gezielte Wiederherstellung](wiederherstellung.md#eine-datei-aus-einer-dateisicherung-holen).

**Datenverbrauch.** Eine kleine Datei kann über mehrere verschlüsselte Segmente verteilt sein. Für jede Probe gilt ein Leselimit von 1.152 MiB. Sind beide Proben fällig, sind das zusammen bis zu 2.304 MiB. Die Bestandsprüfung und der zusätzliche Netzwerkverkehr kommen hinzu. Fehlt eine passende lokale Referenz, ein geeigneter Inhalt oder ein benötigter Index, bleibt die Probe unbestätigt. Das gilt auch beim Erreichen des Leselimits ohne vollständigen Vergleich.

## Warnungen per E-Mail erhalten

1. Wähle **Wartung → Prüfungen und Meldungen → Bei Problemen per E-Mail informieren**. Die Benachrichtigung ist anfangs ausgeschaltet.
2. Trage die SMTP-Daten deines Anbieters, Absender und Empfänger ein. Wähle passend zum Anbieter TLS auf Port 465 oder STARTTLS auf Port 587.
3. Klicke auf **Testmail senden**. Kontrolliere Posteingang und Spam-Ordner. Die Annahme durch den Mailserver ist der erste Schritt, der Eingang beim Empfänger der zweite.
4. Übernimm die Einstellungen mit **Speichern**. **Abbrechen** oder die Escape-Taste verwirft Änderungen. Eine bereits versandte Testmail bleibt versandt.

Bei neuen Warnungen nennt die Nachricht das Profil und die Anzahl der Hinweise. Details findest du unter **Wartung** und im **Protokoll**. Die Warnmail enthält keine Dateinamen oder Zugangsdaten. Wenn du die Benachrichtigung ausschaltest und speicherst, entfernt urBackHive die hinterlegten Mail-Einstellungen. Wenn das NAS ganz ausfällt, kann es selbst keine Warnmail mehr senden.

[Speicherplatz einordnen](btrfs.md#die-belegung-in-pcloud-lesen) · [Für einen NAS-Ausfall vorsorgen](betrieb.md)

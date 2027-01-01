# Ist jeder Rechner geschützt?

[Startseite](../README.md) · [Überblick](README.md) · [English](../en/devices.md) · **0.15.0 R5**

Ein erfolgreicher Upload um 05:00 Uhr sagt, dass die Cloud-Kopie angekommen ist. Wie aktuell die Kopie ist, zeigt das **Datum der UrBackup-Sicherung** unter **Geräte**. Suchst du die Urlaubsfotos von gestern, prüfe zuerst das Datum für diesen Rechner. Öffne dann den Fotoordner im passenden Sicherungsstand.

![Vereinfachte Zeitachse. Das Systemabbild stammt vom Sonntag, die Dokumente vom Dienstag und die Cloud-Erfassung vom Mittwoch. Das Windows-Image ist dadurch weiterhin vom Sonntag.](../bilder/de/geraete.png)

## Geräte richtig lesen

| Anzeige | Was du daraus ableiten kannst |
| --- | --- |
| Dateien und Images | Prüfe beide Uhrzeiten. Eine aktuelle Dateisicherung kann mit einem mehrere Tage alten Systemabbild kombiniert sein. |
| NAS und pCloud | **In pCloud** zeigt, welche der lokal gefundenen Stände im jüngsten geprüften Cloud-Punkt enthalten sind. Eine spätere UrBackup-Sicherung kann noch auf die nächste Erfassung warten. |
| Alter und Überwachung | Unter **Überwachung anpassen** wählst du Fristen je Rechner. Bei einem reinen Dateirechner bleibt die Imagefrist auf 0. Für einen absichtlich stillgelegten PC kannst du die Überwachung pausieren. Die eigentliche Sicherung steuerst du weiter in UrBackup. |
| Windows als System wiederherstellen | Aktiviere die Option und setze eine Imagefrist. Prüfe, ob das Systemlaufwerk und die zugehörigen Startpartitionen zusammenpassen. Ein neues Image eines Datenlaufwerks macht das Windows-Image nicht aktueller. |
| Windows gestartet | Der Eintrag bezieht sich auf die dokumentierte Startprobe der gezeigten Sicherung. Ein neueres Image braucht seinen eigenen Nachweis. |

**Beispiel.** Am Mittwoch fällt die SSD aus. Das Systemabbild vom Sonntag enthält die damals installierten Programme. Spiele anschließend die Dokumente vom Dienstag in einen getrennten Ordner zurück. Programme, die erst Montag installiert wurden, können im Image fehlen.

## Wenn die Bereinigung wartet

**Meldungen** führt von einem Problem zur betroffenen Sicherung. Unter **Schutzregeln** legst du pro Profil fest, ab wann viele fehlende Dateien, stark veränderte Daten oder ein hoher Zuwachs eine Untersuchung auslösen. Auch ein verschwundener Rechner oder eine fehlende Image-Partition verdient Aufmerksamkeit.

![Bei ungewöhnlichen Änderungen wartet die automatische Bereinigung. Schütze den letzten guten Stand, kläre die Ursache und prüfe eine Datei. Nur bei erklärtem Befund bestätigen und den Bestand erneut prüfen.](../bilder/de/loeschschutz.png)

1. **Sperre prüfen.** Vergleiche die beiden Zeitpunkte, betroffene Rechner und den Grund. Bei einem neuen PC kann der erste Upload groß sein. Prüfe trotzdem, ob bei anderen Rechnern Dateien fehlen. Umbenennungen können wie gelöschte Pfade aussehen.
2. **Letzten guten Stand schützen.** Öffne **Meldungen → Löschschutz, Offlinekopie und Bestätigungen**. Ein geschützter Stand hält auch die für ihn benötigten Basen und Deltas fest. Vor einer längeren Rettung kannst du einen Stand mit **Für Rescue reservieren** für 24 Stunden, drei oder sieben Tage sichern. Verlängere rechtzeitig. Die Windows-Anwendung reserviert ihn nicht selbst.
3. **Ursache prüfen.** Öffne eine wichtige Datei aus der betroffenen Zeit. Sind die Veränderungen unerwartet, lass die Sperre bestehen. Prüfe bei Lücken die Verbindung, das richtige pCloud-Konto, den Zielordner und den Papierkorb. Beginne keine neue Vollbasis, um den Hinweis zu beseitigen.
4. **Nur nachvollziehbare Änderungen bestätigen.** Die Bestätigung gilt für den angezeigten Vergleich und die zugehörigen Regeln. Wähle danach **Bestand prüfen**. Ein geänderter Grenzwert allein erledigt keinen offenen Befund. Ein manuell geschützter Stand bleibt geschützt.

Eine angehaltene automatische Cloud-Bereinigung lässt weitere Sicherungen grundsätzlich zu. **Schutz aufheben** beendet den manuellen Schutz. Ob Daten tatsächlich entfallen dürfen, hängt weiterhin von Aufbewahrung, Mindestalter und Abhängigkeiten ab. Fehlen die Regeln selbst, nutze **Schutzregeln wiederherstellen** nur, wenn eine passende frühere Fassung angeboten wird. Kontrolliere die Markierungen, bevor du die Bereinigung wieder zulässt.

## Die Offlinekopie

Eine Offlinekopie enthält **echte verschlüsselte Sicherungsdaten**. Ein Rettungsstick enthält die Werkzeuge, mit denen du darauf zugreifen kannst. Wenn Internet und NAS gleichzeitig ausfallen, brauchst du die Offlinekopie, den passenden Schlüssel und einen PC, auf dem du Rescue direkt oder vom Rettungsstick starten kannst.

![Der bestätigte Cloud-Stand und seine Vorgänger gelangen auf die externe Platte. Nach dem Lesen und Prüfen die Platte trennen. Rescue öffnet geeignete Stände mit dem passenden Schlüssel auch ohne Internet.](../bilder/de/offline.png)

- **Vorbereiten.** Verwende eine separate, auch unter Windows lesbare Platte. Der NAS-Administrator richtet sie einmal als eigenes Offlineziel ein. Plane Platz für den gewählten Stand einschließlich der benötigten Vorgänger ein. Die erste Kopie kann einen vollständigen Download erfordern.
- **Kopieren.** Unter **Meldungen → Löschschutz, Offlinekopie und Bestätigungen** den Stand auswählen und **Offlinekopie erstellen** wählen. Das Prüfbudget für Stichproben gilt hier nicht. Nach einem Abbruch denselben Stand und Datenträger wählen. Bei einem Konflikt die vorhandene Kopie erhalten und ein anderes leeres Ziel verwenden.
- **Prüfen und trennen.** Kontrolliere nach dem Rücklesen die Kennung der Platte, den Zeitpunkt und das Ergebnis. Probiere den Zugriff auf eine wichtige Datei aus. Wirf die Platte anschließend sicher aus und verwahre sie getrennt. Ältere Offlinekopien bleiben erhalten.
- **Ohne Internet lesen.** In [Rescue für Windows](rescue.md) **Offlinekopie** wählen, den Profilordner auf der Platte öffnen und den passenden Schlüssel entsperren. Für den direkten Zugriff auf Dateien und unterstützte Images muss der zugehörige Dateiindex verfügbar sein.

[Prüfergebnisse verstehen](wartung.md) · [Größe der Cloud-Kopie](btrfs.md) · [Rettungsmedium vorbereiten](rettungsmedium.md)

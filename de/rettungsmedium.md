# Wenn Windows nicht mehr startet

[Startseite](../README.md) · [Überblick](README.md) · [English](../en/recovery-media.md) · **0.15.0 R5**

Ein vorbereitetes USB-Medium startet eine eigene Windows-Umgebung auf einem geeigneten UEFI-PC. Von dort kannst du **urBackHive Rescue** aufrufen oder auf demselben Rechner die **Linux-Notfall-VM** starten. Das funktioniert auch, wenn Windows auf der Systemplatte nicht mehr startet.

![Die Original-ISO und die passenden urBackHive-Komponenten ergeben ein UEFI-Medium. Nach dem Start führt der schnelle Weg zu Rescue, der Weg zum Wiederaufbau über die Linux-Notfall-VM.](../bilder/de/rettungsmedium.png)

## Vor dem Ausfall erstellen

1. **Am funktionierenden Windows-PC** die PC-Ausgabe von Rescue 0.7.0 mit passendem Medienbausatz öffnen. Unter **Werkzeuge → Medienverwaltung → Neu erstellen** die unveränderte [Hiren’s BootCD PE x64 2.0.3 vom Anbieter](https://www.hirensbootcd.org/download/) und die zugehörigen urBackHive-Komponenten wählen. Prüfe die ISO anhand der vom Anbieter angegebenen SHA-256. Ein früheres urBackHive-Startabbild wird nicht benötigt.
2. **Zugang planen.** Du kannst den vorbereiteten verschlüsselten Medienzugang mitnehmen oder auf einer zweiten Platte getrennt halten. Für die Cloud-Rettung mit der Linux-Notfall-VM in dieser Startumgebung brauchst du ihn. Bewahre das Passwort getrennt auf. Ohne den Zugang bleiben die lokalen Rettungswege von Rescue nutzbar.
3. **Ziel kontrollieren.** Wähle einen leeren, vorbereiteten FAT32-USB-Stick ab 16 GB oder erstelle eine neue 8-GiB-Abbilddatei. Prüfe das Laufwerk anhand von Modell und Kapazität. Rescue formatiert keine Platte. Eine Abbilddatei muss später als Datenträgerabbild geschrieben werden. Das Kopieren der Datei auf einen Stick macht ihn noch nicht startfähig.
4. **Prüfen und ausprobieren.** Sichere den unabhängigen SHA-256-Vergleichswert für das Abbild. Probiere den UEFI-Start am vorgesehenen Gerät mit dessen Sicherheitseinstellungen aus. Prüfe insbesondere Tastatur, Netzwerk und Erkennung der Datenträger.

## Im Ernstfall starten

Öffne nach dem Start von Hiren’s PE den urBackHive-Starter auf dem Rettungsmedium. Laufwerksbuchstaben können sich ändern. **Paket prüfen** kontrolliert die mitgebrachten Programme. Wähle eine vertrauenswürdige NTFS-Arbeitsplatte anhand von Modell und Größe. Die ausgefallene Platte darf kein Ziel sein. Verwende für die geretteten Dateien einen dauerhaften Speicherort außerhalb des temporären Arbeitsbereichs.

| Ich brauche … | Welchen Weg wähle ich? |
| --- | --- |
| Ein Dokument aus einer Datei- oder Windows-Image-Sicherung | **Einzelne Dateien → Rescue starten**. Plane für den Start mindestens 6 GiB freien Arbeitsbereich und zusätzlich den Zielplatz ein. Wähle die Quelle, öffne den gewünschten Stand und prüfe die gerettete Datei. |
| Den ganzen UrBackup-Server oder die Wiederherstellung über die Linux-Umgebung | **Linux-Notfall-VM**. Plane mindestens 12 GiB Arbeitsspeicher am PC und 14 GiB freien Platz für den Start ein. Der komplette Wiederaufbau benötigt zusätzlich Platz für die Daten und die Datenbank. Die Sitzung öffnet sich auf demselben Rechner. |
| Eine Datei aus der Linux-Sitzung dauerhaft am PC | Nach dem Download **Download sichern** wählen und den Prüfsummenvergleich abwarten. Öffne die Zielkopie, bevor du die Sitzung beendest. |

Für pCloud muss die Internetverbindung funktionieren. Ist auch das Internet ausgefallen, verwende eine zuvor [geprüfte Offlinekopie](geraete.md#die-offlinekopie) mit passendem Schlüssel. Ein Rettungsstick allein enthält keine gesicherten Benutzerdateien.

## Aktualisieren und zurückkehren

Nutze die Medienverwaltung im normalen Windows auf dem PC. Sie ist auf dem gestarteten Rettungsstick gesperrt. Wähle den Stick oder ein kompatibles Abbild aus und kontrolliere zuerst die erkannte Fassung. R4 und R5 verwenden beide Rescue 0.7.0. Vergleiche deshalb auch den Paketstand.

Der passende Medienbausatz kann zwischen R4 und R5 wechseln. Die ursprünglichen Hiren-Dateien bleiben dabei erhalten. Prüfe das Medium nach dem Wechsel. Bei unbekannter Fassung oder abweichender Prüfsumme bewahre das bisherige Medium auf und erstelle auf einem zweiten Ziel eine frische Fassung. Prüfe den Start erneut, bevor du dich darauf verlässt.

[Rescue für Windows](rescue.md) · [Vollständiger Wiederaufbau](wiederherstellung.md#den-urbackup-bestand-aus-pcloud-wiederaufbauen) · [Notfallvorsorge](betrieb.md)

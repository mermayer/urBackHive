# urBackHive Rescue für Windows

[Startseite](../README.md) · [Überblick](README.md) · [English](../en/rescue.md) · **0.15.0 R5**

Rescue 0.7.0 führt dich auf einem Windows-PC durch die Wiederherstellung. **Wegweiser** hilft bei der Auswahl. Die Fragezeichen erklären Voraussetzungen, Folgen und Grenzen der jeweiligen Aktion. Wenn Windows auf dem betroffenen Computer ausgefallen ist, kannst du einen zweiten geeigneten PC oder ein vorbereitetes [Rettungsmedium](rettungsmedium.md) verwenden.

![Vier mögliche Quellen führen zur Dateiauswahl in Rescue. Eine einzelne Datei oder ein Ordner wird geprüft kopiert. Ein geeignetes NTFS-Image kann alternativ schreibgeschützt im Explorer geöffnet werden.](../bilder/de/rescue.png)

## Welche Quelle ist erreichbar?

| Quelle | Was du bereithältst | Besonderheit |
| --- | --- | --- |
| PC oder Netzlaufwerk | Ordner der abgeschlossenen UrBackup-Sicherung oder des lokalen Abbilds | Lass die Quelle während der Rettung unverändert. |
| NAS über SFTP | Erreichbares NAS, bekannte Serveridentität und Leserechte | Vergleiche den Fingerabdruck über einen unabhängigen Weg. Halte die Verbindung während des Lesens aufrecht. |
| pCloud | Internet, gültiger Kontozugang und passendes Schlüsselpaket mit Passwort | Ein gespeicherter Zugang oder eine direkte Anmeldung per Browser ist möglich. Für den direkten Abruf brauchst du weder das NAS noch pCloud Drive. |
| [Offlinekopie](geraete.md#die-offlinekopie) | Geprüfte externe Platte, Profilordner, Schlüssel und Passwort | Geeignete Dateien und Images sind ohne NAS und Internet lesbar. |

Ein Cloud-Konto gibt Zugriff auf die verschlüsselten Daten. Zum Öffnen brauchst du zusätzlich den passenden Schlüssel. Über **Cloud-Stände prüfen** kannst du dich vor der Auswahl vergewissern, dass die erwarteten Zeitpunkte erreichbar sind. Bei pCloud und Offlinekopie muss für den Direktabruf ein passender Index vorhanden sein. Fehlt er, wähle einen anderen geeigneten Stand oder den [Wiederaufbau](wiederherstellung.md).

## Dateien und Ordner zurückholen

1. **Dateien zurückholen** wählen, Quelle öffnen und Rechner, Datum und Sicherungsart prüfen. Bei einem Image die passende NTFS-Partition auswählen.
2. Zur Datei navigieren oder **Diesen Ordner retten** für einen vollständigen Unterordner wählen. Kontrolliere die Vorschau. Die Größe der geretteten Dateien, der erwartete Transfer und der lokale Puffer sind drei unterschiedliche Angaben.
3. Einen eigenen lokalen Zielordner außerhalb der Sicherung wählen. Rescue schreibt die Kopie in einen neuen Ordner und vergleicht pro Datei die gelesenen und geschriebenen Inhalte per SHA-256.
4. Öffne eine gerettete Datei und kontrolliere das Protokoll auf ausgelassene Dateien oder fehlende Zeitangaben. Behalte das Original, bis du mit dem Ergebnis zufrieden bist.

**Beispiel.** Du brauchst die letzte Fassung eines Fotoalbums. Wähle den Stand vor dem versehentlichen Löschen, kopiere den ganzen Unterordner und öffne einige Bilder. Die Prüfung bestätigt die kopierten Bytes. Ob du die richtige Fassung gewählt hast, erkennst du am Inhalt.

Neue Indizes können leere Ordner und verfügbare Änderungszeiten erhalten. Bei älteren Indizes können diese Angaben fehlen. Berechtigungen, Eigentümer, zusätzliche NTFS-Datenströme und Verknüpfungen gehören nicht zum Umfang der einfachen Dateikopie. Für einen vollständigen Systemzustand brauchst du die passende Image- oder Serverwiederherstellung.

## Ein Image im Explorer öffnen

Wähle **Image als Laufwerk öffnen**, ein unterstütztes NTFS-Image und einen freien Laufwerksbuchstaben. Warte auf **Stammverzeichnis geprüft**. Mit **Explorer öffnen** durchsuchst du das Laufwerk schreibgeschützt. Schließe vor **Trennen** alle Fenster und Dateien des Laufwerks.

Die Prüfung des Stammverzeichnisses bestätigt, dass Windows die oberste Verzeichnisebene lesen kann. Der Explorer kann schon für Vorschaubilder weitere Daten aus pCloud laden. Für eine bekannte Datei, große Dateien oder eine Kopie mit Prüfsummenvergleich ist **Dateien zurückholen** meist die bessere Wahl. Der erste Zugriff kann dauern. Prüfe unter **Voraussetzungen**, ob dein Windows den Laufwerkszugriff unterstützt.

## Windows in einer VM starten

Eine virtuelle Maschine (VM) führt das gesicherte Windows in einem Fenster aus. Der Direktstart benötigt einen passenden lokalen oder erreichbaren NAS-Stand. Ein Image in pCloud allein kann hier nicht direkt starten. Stelle es zuerst vollständig in einer getrennten Umgebung wieder her.

![Ein geschützter lokaler Stand startet in einer isolierten VM. Änderungen liegen separat. Nach erfolgreicher Übernahme auf dem PC lässt sich die lokale VM auch ohne NAS öffnen. Ein Cloud-Stand braucht zuerst einen Wiederaufbau.](../bilder/de/windows.png)

| Ziel | Funktion und Voraussetzungen |
| --- | --- |
| Kurz eine Anwendung öffnen | **Windows sofort starten** liest ein geeignetes Raw-CoW-Abbild schreibgeschützt. Änderungen landen separat auf dem PC. Die VM läuft ohne Netzwerk. Das NAS muss bei einer NAS-Quelle erreichbar bleiben. |
| Die laufende VM behalten | Mit **Auf diesem PC behalten** die Übernahme starten. Erst nach bestätigtem Abschluss kann das NAS getrennt werden. |
| Von Anfang an eine unabhängige Kopie erstellen | **Eigenständige VM erstellen** benötigt Platz für den ursprünglichen Plattenumfang und Änderungen. Nach der Prüfung die VM öffnen. |
| Eine übernommene VM wiederverwenden | **Lokale VM öffnen** und den vollständigen selbst erstellten Ordner auswählen. Schütze ihn wie den Original-PC. Er kann unverschlüsselte persönliche Daten enthalten. |

Prüfe vorher die Virtualisierungsvoraussetzungen und die Zuordnung der Partitionen. Unterstützt wird hier ein Windows-System mit UEFI, GPT, 512-Byte-Sektoren, NTFS-Systemlaufwerk und passender EFI-Partition. Bei uneindeutiger Zuordnung abbrechen. Ein ähnlicher Zeitstempel allein reicht nicht. Fahre Windows in der VM regulär herunter.

## Den Windows-Start prüfen

Nach einer getrennten [Vollprobe](wartung.md#eine-vollprobe-einplanen) wählst du **Windows-Start prüfen**. Öffne das wiederhergestellte Systemlaufwerk mit den zugehörigen Startpartitionen. Warte, bis die erwartete Windows-Anmeldung erscheint. Fahre den Gast herunter und dokumentiere die geprüfte Gruppe beim zugehörigen Auftrag unter **Geräte → Vollprobe dokumentieren**. Dieses Ergebnis gilt für den getesteten Stand und die virtuelle Hardware. Anwendungen, Netzwerk und ein Start auf einem physischen Ersatzgerät brauchen eigene Kontrollen.

[UrBackup aus pCloud retten](wiederherstellung.md) · [Neues NAS einrichten](wiederherstellung.md#auf-dem-ersatz-nas-weitersichern) · [Rettungsmedium erstellen](rettungsmedium.md)

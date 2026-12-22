# MatTalk Desktop 0.3.3 auf macOS und Linux

Die Desktop-Pakete enthalten die .NET-Laufzeit und die Bibliotheken für Spracherkennung und Sprechertrennung. FFmpeg, FFprobe und FFplay müssen auf dem Computer installiert sein. Beim ersten lokalen Transkribieren fragt MatTalk vor dem Laden der Sprachmodelle nach. Für eine spätere Offline-Nutzung das gewünschte Modell bei bestehender Internetverbindung laden und mit einer Beispieldatei testen.

| Zielsystem | Archiv | Programm |
| --- | --- | --- |
| Mac mit Apple Silicon | `MatTalk-osx-arm64.zip` | `MatTalk.app` |
| Mac mit Intel-Prozessor | `MatTalk-osx-x64.zip` | `MatTalk.app` |
| Linux auf x86-64 | `MatTalk-linux-x64.tar.gz` | `MatTalk/MatTalk.Desktop` |

## macOS

Das passende ZIP-Archiv entpacken und die gesamte Datei `MatTalk.app` in den Ordner „Programme“ verschieben. Auch ein Archiv mit der Endung `.tar.gz` enthält das vollständige App-Paket. Bei der ersten Aufnahme den Mikrofonzugriff erlauben. Die FFmpeg-Installation muss AVFoundation für den Mikrofoneingang unterstützen. MatTalk sucht die Werkzeuge auch in `/opt/homebrew/bin` und `/usr/local/bin`.

Für diese Ausgabe liegt keine Apple-Notarisierung vor. macOS kann den Start verhindern. Die zugehörigen Lizenztexte stehen in `MatTalk.app/Contents/Resources/Komponenten.md` und `Notices.txt`.

## Linux

Eine grafische Sitzung mit X11 oder XWayland und PulseAudio oder einem PipeWire-System mit PulseAudio-Kompatibilität verwenden. MatTalk benötigt `pactl` für die Geräteauswahl und eine FFmpeg-Version mit dem Eingang `pulse`. Das Archiv mit ausführbaren Dateirechten entpacken und den gesamten Ordner zusammenlassen.

```sh
tar -xzf MatTalk-linux-x64.tar.gz
./MatTalk/MatTalk.Desktop
```

Die Lizenztexte stehen in `Komponenten.md` und `Notices.txt` im entpackten Ordner.

## Erster Test

1. **Beispiel mit drei Stimmen ausprobieren** wählen und den Modelldownload bestätigen. Ohne bereits vorhandene Modelle bietet MatTalk Whisper Small an (ca. 687 MB). Unter **Einstellungen → Allgemein** gibt es auch Base (ca. 255 MB) und Large v3 Turbo (ca. 621 MB). Für deutsche Sätze mit englischen Fachbegriffen empfehlen wir **Deutsch** und **Turbo**. Eigene Begriffe lassen sich mit Kommas getrennt eintragen.
2. Nach der Transkription auf eine Zeitmarke klicken und die Wiedergabe prüfen.
3. Über **Neue Aufnahme** das Mikrofon auswählen und eine kurze eigene Aufnahme erstellen. Auf macOS und Linux steht die Mikrofonaufnahme zur Verfügung. Die getrennte Aufnahme von Systemton und Mikrofon ist eine Windows-Funktion.

## Stimmprofile und MatCloud

Um Stimmen wiederzuerkennen, einen klaren Gesprächsbeitrag auswählen, auf den Namen klicken und mit Zustimmung der Person die Option zum Merken aktivieren. Der Vergleich findet auf dem Gerät statt. Kurze, undeutliche oder überlappende Beiträge können unbenannt bleiben. Erkannte Namen vor der Weitergabe prüfen.

Der Profilabgleich ist freiwillig. Aufnahmen und Transkripte bleiben bei diesem Vorgang auf dem Gerät. Löschungen werden auf verbundene Geräte übertragen.

1. **MatLauncher aktualisieren** und dort bei MatCloud anmelden. Wenn „Neue Apps gleich verbinden“ aktiv ist, übernimmt MatTalk die Anmeldung nach der Installation. Bei einer bestehenden Installation in MatTalk unten links **Bei MatCloud anmelden → Anmeldung vom MatLauncher übernehmen** wählen und das Konto im Launcher bestätigen. Eine vorhandene MatTalk-Anmeldung bleibt erhalten.
2. **Erster PC** – unten links **MatCloud** öffnen, das Einverständnis der beteiligten Personen bestätigen und **Abgleich aktivieren** wählen. Den **Wiederherstellungsschlüssel** sicher aufbewahren.
3. **Weiterer PC** – mit demselben Konto in MatTalk den Abgleich aktivieren und **Freigabe anfragen** wählen. Auf einem bereits eingerichteten PC **MatCloud → PC freigeben** öffnen. Nur bestätigen, wenn die Zahlen auf beiden Bildschirmen übereinstimmen. Das Zeitfenster beträgt fünf Minuten. Beide PCs benötigen MatTalk 0.3.2 oder neuer. Ist kein eingerichteter PC mehr verfügbar, lässt sich der gesicherte Schlüssel unter **Wiederherstellungsschlüssel verwenden** eingeben.
4. MatTalk gleicht beim Start, nach Änderungen und im Leerlauf etwa alle zwei Minuten ab. Mit **Jetzt abgleichen** kann man den Abgleich sofort starten. Ohne Verbindung funktionieren die bereits gespeicherten Stimmen lokal.

MatTalk speichert die Stimmprofile und die zugehörige Verbindung im lokalen Benutzerdatenordner verschlüsselt. Die versteckte Datei `.mattalk-voices.key` enthält den Schlüssel für diesen lokalen Speicher. Sie darf nur für das eigene Benutzerkonto zugänglich sein. Diese Datei ist vom persönlichen Schlüssel für den MatCloud-Abgleich zu unterscheiden. Wer ein Backup mit Datenbank und lokaler Schlüsseldatei besitzt, kann die darin gespeicherten Profile und Verbindungsdaten entschlüsseln. Die Gesprächsbibliothek und die Aufnahmen liegen ohne zusätzliche Verschlüsselung im selben Datenordner.

Die separaten Zugangsdaten für den Gesprächsserver, MatAI und den MatDo-Webhook gelten auf diesen Plattformen nur für die aktuelle Sitzung. Nach einem Neustart diese Verbindungen bei Bedarf erneut einrichten.

## Erweiterte Konfiguration

Beim Start aus dem Terminal kann `MATTALK_DATA` den Benutzerdatenordner und `MATTALK_MODELS` das Modellverzeichnis festlegen. `MATTALK_FFMPEG` kann auf den vollständigen Pfad zum FFmpeg-Programm zeigen. FFprobe und FFplay sollten daneben liegen.

Die Archive wurden unter Windows für die jeweiligen Zielsysteme erstellt. Bitte Mikrofonzugriff, Aufnahme und Wiedergabe vor dem ersten Gespräch auf dem eigenen Gerät prüfen.

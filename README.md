# MatTalk Desktop

MatTalk nimmt Gespräche auf, erstellt ein durchsuchbares Transkript und erkennt bekannte Stimmen auf Wunsch wieder. Mit Ollama oder MatAI kannst du ein Protokoll erstellen oder Fragen zum Gespräch stellen. Für die lokale Transkription brauchst du kein Konto.

![Transkript mit automatisch erkannten Stimmen in einem synthetischen Hörbeispiel](docs/images/recognized.png)

## Installation

Im **MatLauncher** den Store öffnen, nach **MatTalk** suchen und **Installieren** wählen. Über den Launcher installierte Ausgaben bekommen dort auch ihre Updates.

Bei der Erstinstallation über MatLauncher wählst du Autostart, Verhalten beim Schließen und unter Windows auch die Desktop-Verknüpfung. Bei einem Update bleiben die Optionen erhalten. Du findest sie unter **Einstellungen → Start**. Autostart und Tray sind anfangs ausgeschaltet. MatTalk startet keine Aufnahme von selbst.

Für Online-Gespräche unter Windows **Neue Aufnahme → Mikrofon und PC-Ton** wählen. Unter **Wiedergabegerät** das Headset oder die Lautsprecher der Konferenz-App auswählen. **Alle Wiedergabegeräte (ohne MatTalk)** erfasst auf unterstützten Systemen auch andere Programme und Benachrichtigungen. Prüfe während der Wiedergabe den eigenen Pegel für **PC-Ton**. Bei **PC-Ton** allein bleibt das Mikrofon aus.

Direkte Downloads der [aktuellen Version](https://github.com/Real-TTX/MatTalkDesktop/releases/tag/release-channel)

| System | Installation |
|---|---|
| Windows x64 | [Windows-Installer](https://github.com/Real-TTX/MatTalkDesktop/releases/download/release-channel/MatTalk-win-x64.msi) |
| Mac mit Apple Silicon | [App als ZIP](https://github.com/Real-TTX/MatTalkDesktop/releases/download/release-channel/MatTalk-osx-arm64.zip) |
| Mac mit Intel-Prozessor | [App als ZIP](https://github.com/Real-TTX/MatTalkDesktop/releases/download/release-channel/MatTalk-osx-x64.zip) |

Der Windows-Installer ist unsigniert. Windows enthält Whisper Base und Small. Falls FFmpeg fehlt, bietet MatTalk vor der ersten lokalen Transkription einen geprüften Download an (ca. 119 MB). Auf dem Mac sind FFmpeg, FFprobe und FFplay separat zu installieren. MatTalk lädt die Sprachmodelle dort nach Bestätigung. Für macOS liegt keine Apple-Notarisierung vor. [Hinweise zu macOS und Linux](docs/unix.md)

## Erste Aufnahme

1. Zum Ausprobieren **Beispiel mit drei Stimmen ausprobieren** anklicken. Eigene Dateien über **Datei importieren** öffnen.
2. Für ein Gespräch das Einverständnis aller Beteiligten einholen. Unter **Neue Aufnahme** die Tonquelle wählen. Windows kann Mikrofon und PC-Ton getrennt aufnehmen.
3. Nach der Transkription über die Zeitmarken nachhören. Mit dem Stift einzelne Beiträge korrigieren. Namen, Zusagen und Fristen vor der Weitergabe prüfen.
4. Unter **Protokoll** eigene Notizen schreiben oder in **Einstellungen → KI** ein Sprachmodell einrichten. Die Ausgabe lässt sich als Word-Dokument, PDF, Text, Markdown, SRT oder JSON exportieren.

## Deutsche Gespräche mit englischen Fachbegriffen

Unter **Einstellungen → Allgemein** die Sprache auf **Deutsch** stellen. Die automatische Modellwahl nutzt zuerst ein installiertes Turbo, sonst Small und zuletzt Base. Für Namen und Fachbegriffe gibt es **Whisper Large v3 Turbo**. Der einmalige Download umfasst etwa 621 MB. Die Verarbeitung läuft lokal und kann länger dauern als die Aufnahme.

Im Feld **Eigene Begriffe für Turbo** kannst du Namen und Fachbegriffe mit Kommas trennen, etwa „MatCloud, Code Review, CI/CD“. Die Liste bleibt auf diesem Computer. Sie unterstützt die Erkennung und garantiert keine bestimmte Schreibweise.

## Stimmen auf mehreren PCs erkennen

Klicke in einem klaren, mindestens fünf Sekunden langen Beitrag auf den Sprechernamen. Trage einen Namen ein und aktiviere mit Zustimmung der Person **Stimme mit Einverständnis der Person für später merken**. Ohne Häkchen gilt der Name nur im aktuellen Gespräch. Automatisch eingetragene Namen sind mit **Erkannt** markiert. Du kannst sie anklicken und die Zuordnung aufheben.

Wähle bei demselben Namen **Probe ergänzen**, um eine weitere klare Aufnahme mit der vorhandenen zu kombinieren. Das kann bei wechselnden Headsets helfen. **Ersetzen** verwirft die bisherige Probe. MatTalk prüft kurze Antworten zusätzlich anhand eines weiteren passenden Beitrags. Ähnliche Stimmen und gleichzeitiges Sprechen bleiben mögliche Fehlerquellen.

![Stimmprofile und optionaler MatCloud-Abgleich](docs/images/profiles.png)

**Der Abgleich ist zunächst aus.** Er ist unabhängig vom Server für Gespräche.

1. **MatLauncher aktualisieren** und dort bei MatCloud anmelden. Wenn „Neue Apps gleich verbinden“ aktiv ist, übernimmt MatTalk die Anmeldung nach der Installation. Bei einer bestehenden Installation in MatTalk unten links **Bei MatCloud anmelden → Anmeldung vom MatLauncher übernehmen** wählen und das Konto im Launcher bestätigen. Eine vorhandene MatTalk-Anmeldung bleibt erhalten.
2. **Erster PC** – unten links **MatCloud** öffnen, das Einverständnis der beteiligten Personen bestätigen und **Abgleich aktivieren** wählen. Den **Wiederherstellungsschlüssel** sicher aufbewahren.
3. **Weiterer PC** – mit demselben Konto in MatTalk den Abgleich aktivieren und **Freigabe anfragen** wählen. Auf einem bereits eingerichteten PC **MatCloud → PC freigeben** öffnen. Nur bestätigen, wenn die Zahlen auf beiden Bildschirmen übereinstimmen. Das Zeitfenster beträgt fünf Minuten. Beide PCs benötigen MatTalk 0.3.2 oder neuer. Ist kein eingerichteter PC mehr verfügbar, lässt sich der gesicherte Schlüssel unter **Wiederherstellungsschlüssel verwenden** eingeben.
4. MatTalk gleicht beim Start, nach Änderungen und im Leerlauf etwa alle zwei Minuten ab. Mit **Jetzt abgleichen** kann man den Abgleich sofort starten. Ohne Verbindung funktionieren die bereits gespeicherten Stimmen lokal.

MatTalk verschlüsselt Namen und Stimmmerkmale vor der Übertragung. MatCloud erhält verschlüsselte Daten, Änderungszeiten und Geräteinformationen. Für die PC-Freigabe leitet MatCloud eine mit dem öffentlichen Schlüssel des neuen PCs verschlüsselte Kopie weiter. Der persönliche Schlüssel liegt nur auf den beteiligten Geräten im Klartext vor. Beim Profilabgleich werden keine Aufnahmen, Transkripte oder Protokolle übertragen. Unabhängig davon können Namen Teil von exportierten oder an einen KI-Dienst gesendeten Texten sein.

Der Abgleich umfasst alle gespeicherten Profile und Löschungen. Bei gleichem Namen gilt die neuere Stimmprobe. Verwende für Personen mit demselben Vornamen unterschiedliche Anzeigenamen. **Pausieren** unterbricht den Abgleich auf diesem PC. **Abmelden** löscht die lokale Anmeldung und den lokalen Schlüssel. Bereits gespeicherte Profile und Namen in bestehenden Transkripten bleiben erhalten. Zum Löschen von Profilen auf allen verbundenen Geräten lösche sie unter **Stimmen** bei aktivem Abgleich und warte auf die Bestätigung des Abgleichs.

## Lokale Daten

Die Bibliothek liegt unter Windows in `%LOCALAPPDATA%/MatTalk`. Die Deinstallation lässt sie bestehen. Die Profildaten und die Verbindung zu MatCloud sind für das Windows-Benutzerkonto geschützt. Auf dem Mac gehört die lokale Schlüsseldatei zur Bibliothek, sichere daher den ganzen Ordner vertraulich. Aufnahmen und Transkripte sind lokal nicht gesondert verschlüsselt. Kurze Einwürfe, ähnliche Stimmen, Raumhall und Überschneidungen können zu falschen oder fehlenden Zuordnungen führen.

[Komponenten und Lizenzen](docs/Komponenten.md)

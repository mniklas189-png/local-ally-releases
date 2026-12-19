# Local Ally – Downloads

**Local Ally** ist ein lokaler Sprachassistent für Windows. Er hört zu, erkennt Sprache
direkt auf deinem PC und steuert ihn: Programme öffnen, Lautstärke, Fenster, Medien,
Timer, Diktat, eigene Sprachbefehle und Workflows – auf Deutsch und Englisch.

Website: <https://localally.app/>

## Herunterladen

Die aktuelle Version liegt unter [Releases](https://github.com/mniklas189-png/local-ally-releases/releases/latest).

1. `LocalAlly-<version>-windows-x64.zip` herunterladen
2. Entpacken (z. B. nach `C:\Programme\LocalAlly` oder auf den Desktop)
3. `LocalAlly\LocalAlly.exe` starten

Keine Installation, kein Python, kein Konto nötig. Die Sprachmodelle für Deutsch,
Englisch und Bosnisch sowie die Stimme sind bereits enthalten – Local Ally funktioniert
nach dem Entpacken komplett offline.

**Hinweis:** Die `.exe` ist nicht signiert. Windows SmartScreen zeigt deshalb beim ersten
Start eventuell „Der Computer wurde durch Windows geschützt“. Über **Weitere Informationen →
Trotzdem ausführen** startet die App.

## Systemanforderungen

- Windows 10 / 11 (64-Bit)
- Mikrofon
- ca. 1 GB freier Speicherplatz

## Datenschutz

Spracherkennung, Programm-Index und Einstellungen bleiben auf deinem PC. Der optionale
**KI-Modus** ist ab Werk aus. Wer ihn mit einem eigenen API-Schlüssel einschaltet, schickt
Fragen, die kein Befehl sind, als Text an den gewählten KI-Anbieter.

## Enthaltene Modelle

Die Downloads enthalten Modelle von Drittanbietern mit ihren eigenen Lizenzen:

- Spracherkennung Deutsch und Englisch: Kroko ASR Community-Modelle von Banafo ([Kroko-ASR](https://huggingface.co/Banafo/Kroko-ASR), Lizenz CC BY-SA), im [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)-Format
- Spracherkennung Bosnisch: Whisper tiny von OpenAI (MIT-Lizenz), im sherpa-onnx-Format
- Stimme: Supertonic 3 (BigScience Open RAIL-M, Lizenztext liegt im Download unter `_internal/models/tts/supertonic-3/LICENSE`)

Der Quellcode von Local Ally ist privat; dieses Repository enthält nur die fertigen Downloads.

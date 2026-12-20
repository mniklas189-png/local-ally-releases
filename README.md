# Local Ally – Downloads

**Local Ally** ist ein lokaler Sprachassistent für Windows und Linux. Er hört zu, erkennt Sprache
direkt auf deinem PC und steuert ihn: Programme öffnen, Lautstärke, Fenster, Medien,
Timer, Diktat, eigene Sprachbefehle und Workflows – auf Deutsch und Englisch.

Website: <https://localally.app/>

## Herunterladen

- **Windows:** [Version 0.2.0](https://github.com/mniklas189-png/local-ally-releases/releases/tag/v0.2.0)
- **Linux:** [Version 0.3.0](https://github.com/mniklas189-png/local-ally-releases/releases/tag/v0.3.0)

### Windows

1. `LocalAlly-<version>-windows-x64.zip` herunterladen
2. Entpacken (z. B. nach `C:\Programme\LocalAlly` oder auf den Desktop)
3. `LocalAlly\LocalAlly.exe` starten

### Linux

1. `LocalAlly-<version>-linux-x64.zip` herunterladen
2. Entpacken, z. B. `unzip LocalAlly-0.3.0-linux-x64.zip -d ~/Programme`
3. `~/Programme/LocalAlly/LocalAlly` starten

Keine Installation, kein Python, kein Konto nötig. Die Sprachmodelle für Deutsch,
Englisch und Bosnisch sowie die Stimme sind bereits enthalten – Local Ally funktioniert
nach dem Entpacken komplett offline.

**Hinweis (Windows):** Die `.exe` ist nicht signiert. Windows SmartScreen zeigt deshalb beim ersten
Start eventuell „Der Computer wurde durch Windows geschützt“. Über **Weitere Informationen →
Trotzdem ausführen** startet die App.

## Systemanforderungen

- Windows 10 / 11 (64-Bit) **oder** Linux x86_64 mit glibc 2.35 oder neuer
  (z. B. Ubuntu 22.04, Debian 12, Fedora 36, Linux Mint 21, aktuelles Arch)
- Mikrofon
- ca. 1 GB freier Speicherplatz (beim ersten Start kopiert Local Ally die Modelle in den Datenordner, dafür nochmal ca. 650 MB)

### Linux: was zusätzlich hilft

Local Ally nutzt unter Linux gängige Bordmittel. Fehlt eines, sagt die App das und macht den Rest weiter:

| Funktion | Braucht |
|---|---|
| Lautstärke, Audiogerät | `pactl` (PipeWire oder PulseAudio) |
| Musik steuern | `playerctl` |
| Fenster wechseln/minimieren/schließen | `wmctrl`, `xdotool` – nur unter X11, nicht unter Wayland |
| Helligkeit | `brightnessctl` |
| Sperren, Herunterfahren, Energiesparen | `loginctl`, `systemctl` |
| Globale Tastenkürzel | X11 (unter Wayland nur eingeschränkt) |

## Datenschutz

Spracherkennung, Programm-Index und Einstellungen bleiben auf deinem PC. Der optionale
**KI-Modus** ist ab Werk aus. Wer ihn mit einem eigenen API-Schlüssel einschaltet, schickt
Fragen, die kein Befehl sind, als Text an den gewählten KI-Anbieter.

## Lizenzen

Local Ally enthält Software und Modelle anderer Urheber. Alle Lizenztexte stehen in
[THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt) und liegen jedem Release bei.

- Spracherkennung Deutsch und Englisch: [Kroko ASR Community](https://huggingface.co/Banafo/Kroko-ASR) von Banafo, CC BY-SA, im [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)-Format
- Spracherkennung Bosnisch: Whisper tiny von OpenAI, MIT
- Stimme: Supertonic 3 von Supertone, BigScience Open RAIL-M. **Wer Local Ally nutzt, muss die Nutzungsbeschränkungen aus „Attachment A“ dieser Lizenz einhalten.**
- Oberfläche: [Made with Slint](https://slint.dev)
- pynput, python-xlib und libsndfile: LGPL, unverändert enthalten und austauschbar

Es gelten außerdem die [Nutzungsbedingungen](https://localally.app/nutzung.html).

Der Quellcode von Local Ally ist privat; dieses Repository enthält nur die fertigen Downloads.

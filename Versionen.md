*[English version](Releases)*

# Versionen

Alle Versionen mit Download: [GitHub Releases](https://github.com/suriport/OpenBuilds-PCB-CONTROL/releases)

## PCB-Control 1.1.0

[Release v1.1.0](https://github.com/suriport/OpenBuilds-PCB-CONTROL/releases/tag/v1.1.0)

Erste veröffentlichte Version von PCB-Control. PCB-Control ist ein Fork von
[Groove Control](https://github.com/ivomirb/GrooveControl) 1.0.0, angepasst an das Fräsen von Leiterplatten.
Alle Funktionen von Groove Control bleiben erhalten, dazu kommen:

- Gerber-to-G-code-Assistent mit pcb2gcode (in der macOS-App enthalten) – [[Gerber to G-code Wizard]]
- Reiter *Cam* mit Fadenkreuz, Drehen, Spiegeln, Zoom und Set Cam Zero X/Y – [[Kamera und Set Cam Zero]]
- Schutz vor Zugriffen fremder Webseiten – [[Zugriffsschutz]]
- Eigene Tooltips und Dateidialog ohne Filter auf macOS, ungültige Jog-Override-Werte werden ignoriert – [[Kleinere Änderungen]]
- PCB-Control-Logo im Startbild, eigenes App-Icon, Links zum PCB-Control-Repo und zu diesem Wiki
- Die Update-Suche schaut in den PCB-Control-Releases nach (siehe unten)

**Download:** `PCB-Control-1.1.0.dmg` – macOS, Intel (x64). Die App ist nur ad-hoc signiert und nicht
notarisiert: beim ersten Start per Rechtsklick → *Öffnen* starten.

## Update-Suche

- Die Suche beim Start ist standardmäßig **aus**. Einschalten: **Settings → „Check for updates on startup“**.
- Sie fragt `latest-mac.yml` im neuesten Release dieses Repos ab und vergleicht die Version mit der installierten.
- Auf macOS wird ein Update nicht selbst installiert: Die App meldet die neue Version und öffnet die Release-Seite.
- Welche Version installiert ist und was neu ist, steht unter **Help & Troubleshooting** („What's new in this version“,
  aus `CHANGELOG.txt`).

## Neue Version veröffentlichen (für Entwickler)

1. Versionsnummer setzen: `npm version <x.y.z> --no-git-tag-version`
2. Oben in `CHANGELOG.txt` einen Eintrag `v<x.y.z>` mit den Änderungen anlegen.
3. App bauen (siehe [[macOS-App bauen]]); in `dist-pcb/` liegen danach `.dmg`, `.dmg.blockmap` und `latest-mac.yml`.
4. Commit pushen, dann Release mit Tag `v<x.y.z>` anlegen und **alle drei Dateien** hochladen, z. B.:
   `gh release create v<x.y.z> --repo suriport/OpenBuilds-PCB-CONTROL --target master dist-pcb/PCB-Control-<x.y.z>.dmg dist-pcb/PCB-Control-<x.y.z>.dmg.blockmap dist-pcb/latest-mac.yml`
   Ohne `latest-mac.yml` findet die Update-Suche die neue Version nicht.

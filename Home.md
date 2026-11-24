<p align="center"><img src="https://raw.githubusercontent.com/wiki/suriport/OpenBuilds-PCB-CONTROL/images/pcb-control-logo.png" alt="PCB-Control" width="320"></p>

# PCB-Control

*[English version](PCB-Control-(English))*

**PCB-Control** ist eine Host-Software für CNC-Maschinen mit **Grbl**, **grblHAL** und **FluidNC**
(USB-Seriell oder Telnet/WLAN), angepasst an das **Fräsen von Leiterplatten**.

Grundlage ist [GrooveControl](https://github.com/ivomirb/GrooveControl), ein aktiv gepflegter
Nachfolger von OpenBuilds CONTROL. PCB-Control übernimmt dessen Funktionen (Job-Simulator,
Höhenkarte, Makro-Manager, Origin-History usw.) und ergänzt sie um Werkzeuge für die Leiterplatten-Fertigung.

> ⚠️ PCB-Control steuert eine echte Maschine mit rotierendem Werkzeug. Neue Funktionen immer zuerst
> ohne Werkzeug, mit hochgefahrenem Z und Hand am Not-Aus ausprobieren.

**Aktuelle Version: [1.1.0](https://github.com/suriport/OpenBuilds-PCB-CONTROL/releases/latest)** (macOS, Intel) – Download und Änderungen: [[Versionen]]

## Neue Funktionen gegenüber GrooveControl

| Funktion | Wo in der App | Seite |
|---|---|---|
| Gerber-Dateien direkt in G-Code umwandeln (mit pcb2gcode) | Menüband → Wizards & Tools → *Gerber to G-code Wizard (pcb2gcode)* | [[Gerber to G-code Wizard]] |
| Webcam mit Fadenkreuz, Nullpunkt per Kamera setzen | Settings → *Hardware*, Arbeitsbereich → Reiter *Cam* | [[Kamera und Set Cam Zero]] |
| Schutz vor Zugriffen fremder Webseiten auf die Maschine | automatisch | [[Zugriffsschutz]] |
| Kleinere Verbesserungen (macOS-Dateidialog, Tooltips auf macOS, Jog-Override-Fehler) | – | [[Kleinere Änderungen]] |

Antworten auf häufige Fragen (z. B. „gnea“ in der Firmware-Anzeige): [[Hinweise und FAQ]]

## Für Entwickler

- [[macOS-App bauen]] – lokale `.dmg` mit mitgeliefertem pcb2gcode
- [[Entwicklung und GrooveControl-Updates]] – Start, Debugging, Updates aus GrooveControl übernehmen

## Abweichungen vom Original auf einen Blick

- Name „PCB-Control“ (Fenstertitel, `package.json`, App-ID `pcb.control`, mobile Jog-Seite).
  Intern bleibt `APP_NAME` = „Groove Control“, weil Makros darauf prüfen.
- Die automatische Update-Suche ist standardmäßig **aus** (`enableUpdates: false`); eingeschaltet sucht sie
  in den PCB-Control-Releases ([[Versionen]]).
- Alle eigenen Erweiterungen liegen möglichst in eigenen Dateien (`app/js/pcb/`, `src/pcb2gcode.js`,
  `build/pcb-mac-x64.cjs`, `build/bundle-pcb2gcode.mjs`), damit Updates von GrooveControl leicht
  übernommen werden können.

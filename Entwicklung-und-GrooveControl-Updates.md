# Entwicklung und GrooveControl-Updates

*[English version](Development-and-GrooveControl-Updates)*

## Starten

```bash
nvm use
npm install
npm run run-local
```

Mit Debug-Ausgaben: `DEBUGCONTROL=true npm run run-local`

- Webserver-Port: 3020, sonst 3000/3200/3220; fest einstellen mit `GROOVE_WEB_PORT`.
- Es läuft immer nur **eine Instanz**. Läuft schon eine (auch eine alte), beendet sich ein neuer Start sofort und still.
- Es gibt keine automatischen Tests – Änderungen in der App prüfen, möglichst ohne Maschine oder mit
  gesicherter Maschine (Spindel aus, Werkzeug raus, Z oben, Hand am Not-Aus).
- Statische Analyse mit ESLint (`eslint.config.mjs`).

## Wo liegen die PCB-Control-Erweiterungen?

| Datei | Inhalt |
|---|---|
| `app/js/pcb/gerberwizard.js` | Oberfläche des [[Gerber to G-code Wizard]] |
| `src/pcb2gcode.js` | Backend: pcb2gcode suchen und ausführen (`POST /pcb2gcode`) |
| `app/js/pcb/camera.js` | [[Kamera und Set Cam Zero]] |
| `app/js/pcb/tooltips.js` | eigene Tooltips auf macOS |
| `src/server.js` | [[Zugriffsschutz]] (Token- und Herkunftsprüfung) |
| `build/pcb-mac-x64.cjs`, `build/bundle-pcb2gcode.mjs` | [[macOS-App bauen]] |

In GrooveControl-Dateien sind Änderungen klein gehalten und mit `PCB-Control` kommentiert.

## Updates von GrooveControl übernehmen

```bash
git fetch groove
git checkout -b merge-groove
git merge groove/master
```

- Nie direkt auf `master` mergen.
- Vorher die Änderungen durchsehen und alles markieren, was Maschinenbefehle erzeugt, sendet oder
  deren Zustand verwaltet (Jog, Stop/Reset, Feed Hold, Alarm, Overrides, Queue/Streaming,
  Höhenkarte, Zugriffsschutz).
- Danach an der gesicherten Maschine testen.

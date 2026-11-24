# macOS-App bauen

*[English version](Building-the-macOS-App)*

PCB-Control kann lokal als Intel-macOS-App (`.dmg`) gebaut werden – ad-hoc signiert, ohne
Apple-Entwicklerkonto, nichts wird veröffentlicht.

## Voraussetzungen

- Node 26 (`nvm use` im Projektordner), danach `npm install`
- Xcode Command Line Tools (`otool`, `install_name_tool`, `codesign`)
- Für den mitgelieferten pcb2gcode: ein mit **MacPorts** gebautes pcb2gcode samt Bibliotheken

## 1. pcb2gcode mitliefern (optional, einmalig)

```bash
node build/bundle-pcb2gcode.mjs
```

Optional mit Pfad zum pcb2gcode-Programm als Argument
(Vorgabe: `~/Projekte/build-pcb2gcode/pcb2gcode/build/pcb2gcode`).

Das Skript kopiert pcb2gcode mit allen Bibliotheken aus `/opt/local` nach `vendor/pcb2gcode/mac-x64`,
biegt die Bibliotheksverweise auf „neben dem Programm“ um, signiert alles neu (ad-hoc) und sammelt
die Lizenztexte (pcb2gcode ist GPL-3, die Bibliotheken GPL/LGPL/MIT/BSD-ähnlich).
`vendor/` ist nicht in git.

Ohne diesen Schritt funktioniert die App auch; der [[Gerber to G-code Wizard]] sucht dann ein
installiertes pcb2gcode.

## 2. App bauen

```bash
npx electron-builder --mac dmg --x64 --publish never --config build/pcb-mac-x64.cjs
```

Ergebnis: `dist-pcb/PCB-Control-<version>.dmg`

`build/pcb-mac-x64.cjs` übernimmt die `build`-Einstellungen aus `package.json` und ändert nur:

- pcb2gcode aus `vendor/pcb2gcode/mac-x64` als Extra-Ressource (außerhalb von `app.asar`, weil Programme
  aus dem Archiv nicht gestartet werden können)
- Ausgabeordner `dist-pcb`, ad-hoc-Signatur, keine Veröffentlichung
- alte Builds und `vendor/` werden nicht in die App gepackt

Die App hat die Kamera-Berechtigung (`build/entitlements.mac.plist`) für [[Kamera und Set Cam Zero]].

Das App-Icon kommt aus `build/pcb/icon.icns` (erzeugt aus dem PCB-Control-Icon); `build/pcb-mac-x64.cjs` setzt es für App und `.dmg`.

## Hinweis

Da die App nicht notarisiert ist, muss sie beim ersten Start per Rechtsklick → *Öffnen* gestartet werden.

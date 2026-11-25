# Kleinere Änderungen

*[English version](Minor-Changes)*

## Dateidialog auf macOS ohne Filter

Mit Dateityp-Filtern findet die Suche im macOS-Öffnen-Dialog keine Dateien (z. B. `*.nc`).
Auf macOS wird der Dialog deshalb ohne Filter angezeigt; Windows und Linux behalten die Filter.

## Eigene Tooltips auf macOS

Unter macOS 26 zeigt Electron die normalen Tooltips nicht an – damit fehlten z. B. alle Hilfetexte
hinter den Fragezeichen. PCB-Control zeichnet Tooltips auf macOS deshalb selbst
(`app/js/pcb/tooltips.js`, erscheinen nach ½ Sekunde). Windows und Linux nutzen weiter die
System-Tooltips.

## Ungültige Jog-Override-Werte werden ignoriert

Der Jog-Override-Regler (`#jro`) hatte einmal den Wert „undefined“ gespeichert. Dadurch wurde jeder
Jog-Befehl zu `F NaN` und Grbl antwortete mit *error 2* – Jog ging gar nicht mehr.

Jetzt gilt:

- Ein ungültiger gespeicherter Wert beim Start wird durch **100 %** ersetzt (wie bei einer Neuinstallation).
- Ein ungültiger Wert während des Betriebs wird ignoriert, der letzte gültige Wert bleibt.
- Gültig sind Zahlen von 1 bis 100 %.

## Name, Logo und Updates

- Sichtbarer Name **PCB-Control** (Fenster, App, mobile Jog-Seite).
- Eigenes Logo im Startbild (`app/js/pcb/splash.js`) und eigenes App-Icon; kein Groove-Control-Logo in der Titelleiste.
- Help & Troubleshooting: **PCB Control** führt zum GitHub-Repo, **PCB Control Docs** zu diesem Wiki; Groove Forum entfernt.
- Heightmap → Documentation öffnet die Seite [[Höhenkarte]] in diesem Wiki.
- Eigene Tray-Icons (Windows/Linux) und „Quit PCB-Control“ im Tray- bzw. Dock-Menü.
- Die automatische Update-Suche beim Start ist standardmäßig **aus** (Settings → „Check for updates on startup“).
  Sie sucht in den PCB-Control-Releases, nicht mehr bei GrooveControl – siehe [[Versionen]].

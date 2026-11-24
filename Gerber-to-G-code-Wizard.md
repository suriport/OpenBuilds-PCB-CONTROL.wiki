# Gerber to G-code Wizard

*[English version](Gerber-to-G-code-Wizard-(English))*

Der Assistent wandelt die Fertigungsdateien einer Leiterplatte (Gerber und Excellon) direkt in
PCB-Control in G-Code um. Dafür nutzt er das Kommandozeilenprogramm
[pcb2gcode](https://github.com/pcb2gcode/pcb2gcode).

**Öffnen:** Menüband → *Wizards & Tools* → **Gerber to G-code Wizard (pcb2gcode)**

> Der Assistent sendet **nichts an die Maschine**. Er erzeugt nur G-Code-Dateien, die man in den
> G-code Editor lädt oder speichert. Der Job wird wie gewohnt gestartet.

## pcb2gcode

Oben im Dialog steht, welches pcb2gcode verwendet wird und in welcher Version.
Gesucht wird in dieser Reihenfolge:

1. ein Programm, das man selbst mit **Select pcb2gcode…** ausgewählt hat,
2. das mit der macOS-App mitgelieferte pcb2gcode (Anzeige: *built into PCB-Control*, siehe [[macOS-App bauen]]),
3. der `PATH` sowie `/opt/local/bin` (MacPorts), `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin`.

Wird nichts gefunden, ist *Generate G-code* gesperrt. Dann pcb2gcode installieren oder mit
*Select pcb2gcode…* auswählen. Der Pfad lässt sich nur über diesen Dateidialog auf dem Rechner
mit PCB-Control setzen – nicht aus dem Netzwerk.

## Dateien

Mindestens eine Datei, alle aus demselben Export der Platine:

| Feld | Beispiele |
|---|---|
| Front copper | `*-F_Cu.gbr`, `*.GTL` |
| Back copper | `*-B_Cu.gbr`, `*.GBL` |
| Board outline | `*-Edge_Cuts.gbr`, `*.GKO`, `*.GM1` |
| Drill file | Excellon, `*.drl`, `*.xln` |

## Parameter

Alle Werte in mm, mm/min, U/min bzw. Sekunden. Z0 ist die Kupferoberfläche, Tiefen sind daher **negativ**.
Die Werte werden pro Rechner gespeichert; **Default values** stellt die Vorgaben wieder her.

### Isolation milling (Kupferseiten)

| Feld | Vorgabe | Bedeutung |
|---|---|---|
| Tool diameter | 0,2 mm | Wirksame Schnittbreite des Gravierstichels in Frästiefe |
| Isolation width | 0 mm | Mindestbreite des entfernten Kupfers um die Leiterbahnen; 0 = eine Bahn |
| Overlap | 50 % | Überlappung, falls mehrere Bahnen nötig sind |
| Milling depth | −0,05 mm | Frästiefe |
| Feed / Plunge feed | 200 / 50 mm/min | Vorschub / Eintauchvorschub |
| Spindle | 10000 U/min | |

### General

| Feld | Vorgabe | Bedeutung |
|---|---|---|
| Safe height | 2 mm | Z für Eilgänge |
| Tool change height | 20 mm | Z für die Werkzeugwechsel-Pause (M0), nicht kleiner als Safe height |
| Spindle spin-up | 1 s | Wartezeit nach dem Einschalten der Spindel |
| Zero at lower left | an | Linke untere Ecke der Platine liegt auf X0 Y0 |

### Board outline (Kontur)

| Feld | Vorgabe | Bedeutung |
|---|---|---|
| Cutter diameter | 1 mm | Fräserdurchmesser |
| Cut depth | −1,7 mm | Endtiefe: Plattendicke plus etwas Zugabe |
| Depth per pass | 0,6 mm | Zustellung pro Durchgang |
| Feed / Plunge feed | 150 / 50 mm/min | |
| Spindle | 10000 U/min | |
| Zero at board edge | aus | X0 Y0 liegt an der linken unteren Ecke der **fertigen Platinenkante** (siehe unten) |

### Drilling (von der Vorderseite)

| Feld | Vorgabe | Bedeutung |
|---|---|---|
| Drill depth | −1,8 mm | Endtiefe |
| Plunge feed | 50 mm/min | |
| Spindle | 10000 U/min | |
| One drill for all holes | aus | Alle Löcher mit einem Bohrer, nur ein Stopp (M0) am Anfang. pcb2gcode nennt dort die größte Lochgröße – einfach den gewünschten Bohrer einsetzen. |

Ohne *One drill for all holes* hält das Programm für jede Bohrergröße mit **M0** an.
**Nach jedem Werkzeugwechsel Z-Nullpunkt neu setzen!**

### Zero at board edge

Normalerweise legt pcb2gcode X0 Y0 an die Außenkante der Fräserbahn – also um etwa
Fräserdurchmesser + halbe Linienbreite der Kontur neben die eigentliche Platinenkante.
Mit dieser Option misst PCB-Control die Kontur in einem schnellen Vorlauf aus und verschiebt alle
Lagen so, dass X0 Y0 genau die linke untere Ecke der fertigen Platine ist. Die Fräserbahn der
Kontur läuft dann außerhalb (um den Fräserradius versetzt). Braucht eine Outline-Datei und gilt für alle Lagen.

## Für Grbl 1.1 fest eingestellt

Diese pcb2gcode-Optionen sind immer gesetzt, weil Grbl 1.1 die Befehle sonst nicht versteht:

- metrische Ein- und Ausgabe
- kein `G64` (Bahnüberschleifen), kein `M6` (statt Werkzeugwechsel: Pause mit `M0`)
- kein `G81` (Bohrzyklus), kein `G91.1`
- Bohren und Konturfräsen von der Vorderseite (`--drill-side=front`, `--cut-side=front`)

Ungültige oder unplausible Werte (z. B. positive Tiefen, Tool change height unter Safe height)
werden vor dem Start abgelehnt.

## Ergebnis

Nach **Generate G-code** erscheint eine Liste der erzeugten Dateien:

- **Load** lädt die Datei in den G-code Editor (danach Anzeige *loaded* mit Uhrzeit),
- **Save…** speichert sie.

Dateien, Einstellungen und Ergebnisse bleiben erhalten, bis PCB-Control beendet wird. So kann man nach dem
Fräsen der Kupferseite den Assistenten wieder öffnen und die nächste Datei (Bohren, Kontur) laden.
Das pcb2gcode-Protokoll und die verwendete Kommandozeile werden ebenfalls angezeigt.

## Typischer Ablauf

1. Platine aufspannen, Gravierstichel einsetzen, X/Y-Nullpunkt setzen (z. B. mit [[Kamera und Set Cam Zero]]), Z antasten.
2. Optional: Höhenkarte (Heightmap Tools) aufnehmen und anwenden.
3. Assistent öffnen, Dateien wählen, *Generate G-code*, Kupferseite mit **Load** laden, Job starten.
4. Bohrer einsetzen, Z neu nullen, Bohrdatei laden und starten.
5. Konturfräser einsetzen, Z neu nullen, Konturdatei laden und starten.

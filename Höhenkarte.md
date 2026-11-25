*[English version](Heightmap)*

# Höhenkarte (Heightmap Tool)

Leiterplatten-Rohlinge sind nie ganz eben. Schon wenige Zehntel Millimeter Wölbung reichen, damit ein
V-Stichel an einer Stelle nicht durch das Kupfer kommt und an einer anderen zu tief schneidet.
Die Höhenkarte misst die Oberfläche an vielen Punkten ab und passt die Z-Werte im G-Code daran an.

Das Werkzeug stammt unverändert aus GrooveControl. Die ausführliche Originalbeschreibung (englisch, mit Video):
[Heightmap Tool im GrooveControl-Wiki](https://github.com/ivomirb/GrooveControl/wiki/Heightmap-Tool)

> ⚠️ Die Höhenkarte verändert die Z-Koordinaten, bevor der G-Code an die Maschine geht. Ergebnis vor dem
> Start immer in der 3D-Ansicht prüfen und die ersten Male mit der Hand am Not-Aus fräsen.

## Einschalten

Menüband → Wizards & Tools → **Heightmap Tools**. Danach gibt es im Reiter **3D View** den Knopf
**Heightmap** mit allen Befehlen. Das muss nur einmal gemacht werden.

## Ablauf

1. **G-Code mit Z-Nullpunkt auf der Kupferoberfläche** erzeugen (z. B. mit dem [[Gerber to G-code Wizard]]) und laden.
2. Platine aufspannen, **X/Y-Nullpunkt** setzen (z. B. mit [[Kamera und Set Cam Zero]]).
3. **Heightmap → Heightmap Settings**: Mit **Auto Size** wird der Bereich aus dem geladenen G-Code übernommen.
   Punktanzahl und Antastwerte einstellen (siehe unten).
4. **Antasten vorbereiten**: Bei Leiterplatten dient das Kupfer selbst als Kontakt – eine Klemme an die
   Kupferfläche, die andere an den Fräser bzw. die Spannzange. Die Kabel müssen den ganzen Bereich erreichen.
5. Zum **Anchor Point** fahren und **Heightmap → Generate Heightmap** wählen. Die Maschine tastet zuerst den
   Ankerpunkt und dann alle Rasterpunkte mit `G38.2` an. Danach erscheint das Gitter in der 3D-Ansicht.
6. Optional **Save Heightmap** – die Karte wird als CSV-Datei gespeichert und kann mit **Load Heightmap** wieder geladen werden.
7. **Apply Heightmap**: Der G-Code wird in kurze Stücke zerlegt, die der Oberfläche folgen.
   Mit **Revert G-code changes** lässt sich das rückgängig machen (wenn *Preserve Original Lines* an ist).
8. Ergebnis in der 3D-Ansicht prüfen (View, Simulate).
9. Falls nötig Werkzeug wechseln, am **Ankerpunkt** Z neu nullen und den Job starten.

Bei mehreren Dateien (z. B. Isolationsfräsen, Bohren, Ausschneiden) jede Datei laden und die Höhenkarte
jeweils neu anwenden.

## Einstellungen

**Grid Dimensions** – wo angetastet wird (Werkstück-Koordinaten):
- **Start**, **Size**: linke vordere Ecke und Größe des Bereichs; **Auto Size** übernimmt sie aus dem G-Code.
- **Probe Point Count**: Anzahl der Punkte in X und Y. In der Richtung mit mehr Wölbung mehr Punkte nehmen.
- **Anchor Point**: Hier wird die Bezugshöhe gemessen. Genau hier muss später auch das Werkzeug genullt werden.
- Änderungen in diesem Abschnitt löschen eine vorhandene Höhenkarte.

**Z Probe Settings** – wie angetastet wird:
- **Seek**: wie weit nach unten gesucht wird. **Feed**: Antastgeschwindigkeit (langsamer = genauer).
- **Retract**: Rückzug zwischen den Punkten; größer als die zu erwartende Wölbung wählen.
- **Horizontal Move**: Geschwindigkeit zwischen den Punkten. Berührt die Sonde dabei etwas, wird abgebrochen.

**Toolpath Settings** – wie der G-Code angepasst wird (gelten global für alle Höhenkarten):
- **Min Segment Length**, **Z Threshold**, **Arc Threshold**: wie fein Linien und Bögen zerlegt werden.
- **Apply To Rapids**: auch Eilgänge (`G0`) anpassen – nur bei sehr unebener Fläche und kleinem Sicherheitsabstand nötig.
- **Preserve Original Lines**: Originalzeilen als Kommentar behalten, Voraussetzung für *Revert G-code changes*.

Die Einstellungen aus *Grid Dimensions* und *Z Probe Settings* werden in der Höhenkarten-Datei mitgespeichert.

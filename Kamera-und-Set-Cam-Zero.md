# Kamera und Set Cam Zero

*[English version](Camera-and-Set-Cam-Zero)*

Eine an der Maschine montierte Webcam zeigt das Werkstück mit Fadenkreuz. Damit lässt sich der
X/Y-Nullpunkt genau auf eine Marke, eine Bohrung oder die Platinenecke legen.

## Einrichten

Settings → Reiter **Hardware**:

- **Enable Camera** – erst dann erscheint im Arbeitsbereich der Reiter **Cam** (neben 3D View, Console, Macros, G-code Editor).
- **Camera** – Kamera auswählen; der Knopf mit den Pfeilen sucht erneut nach Kameras.
  Beim ersten Mal fragt das System nach der Kamera-Berechtigung.
- **Offset X / Y** – Abstand von der Spindel zur Bildmitte der Kamera in Maschinenkoordinaten (mm).

Die Einstellungen werden pro Rechner gespeichert. Die macOS-App hat die nötige Kamera-Berechtigung.

### Offset bestimmen

1. Mit einem spitzen Werkzeug eine kleine Markierung in ein Reststück ritzen (oder eine Bohrung setzen) und sich die Maschinenposition (MCS) merken.
2. Ohne Z abzusenken so jogen, dass die Markierung genau unter dem Fadenkreuz liegt.
3. Jetzt die Maschinenposition der Spindel ablesen. Der Offset ist die Differenz:
   Marke bei X = 100 geritzt, Marke liegt unter dem Fadenkreuz bei Spindel X = 60 → Offset X = 100 − 60 = **+40**.
   Genauso für Y.

Merkregel: **Offset = Position der Marke − Position der Spindel, während die Marke unter dem Fadenkreuz liegt.**

## Reiter „Cam“

Live-Bild mit Werkzeugleiste:

| Knopf | Funktion |
|---|---|
| Fadenkreuz | ein/aus |
| Drehen | um 90° |
| Spiegeln | horizontal / vertikal |
| Zoom − / Anzeige / Zoom + | Vergrößerung (auch per Mausrad); Klick auf die Anzeige setzt auf 1× zurück |

Drehung, Spiegelung und Zoom bleiben gespeichert. Das Bild läuft nur, solange der Reiter sichtbar ist.

## Set Cam Zero X / Y

1. Maschine so jogen, dass der gewünschte Nullpunkt genau unter dem Fadenkreuz liegt.
2. **Set Cam Zero X** und/oder **Set Cam Zero Y** klicken.

Gesendet wird derselbe Befehl wie bei *Set Zero* in der Positionsanzeige, nur mit dem Kamera-Offset:

```
G10 P0 L20 X<-Offset X>
G10 P0 L20 Y<-Offset Y>
```

Die aktuelle Spindelposition bekommt also den Wert −Offset – dadurch wird der Punkt unter dem
Fadenkreuz zu 0. Bei Zoll-Modus (`G20`) wird umgerechnet.

- **Die Maschine bewegt sich dabei nicht.**
- Die Knöpfe sind nur aktiv, wenn die Maschine **verbunden und im Leerlauf** ist (kein Job, keine Pause, kein Alarm).
- Der Tooltip zeigt den Offset und den genauen Befehl, der gesendet wird.

> Nach dem Setzen zur Kontrolle *Goto X0 Y0* fahren (Z vorher hoch!) und prüfen, ob die Spindel über dem gewünschten Punkt steht.

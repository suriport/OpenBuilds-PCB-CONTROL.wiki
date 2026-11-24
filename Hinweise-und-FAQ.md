# Hinweise und FAQ

*[English version](Notes-and-FAQ)*

## Was bedeutet „gnea“ bei Firmware?

Auf der Seite **Help & Troubleshooting** steht unter *Communications → Firmware* zum Beispiel:

```
gnea 1.1h (20190825)
```

Die Anzeige setzt sich aus drei Teilen zusammen:

| Teil | Herkunft |
|---|---|
| `gnea` | Plattform. Interner Name von GrooveControl für das normale Grbl, nach dem GitHub-Projekt [gnea/grbl](https://github.com/gnea/grbl). Die anderen Plattformen heißen `grblHAL` und `FluidNC`. |
| `1.1h` | Version, wie die Steuerung sie auf `$I` meldet (`[VER:1.1h.20190825:]`) |
| `(20190825)` | Build-Datum aus derselben Antwort |

PCB-Control zeigt also genau an, was die Steuerung meldet. Steht dort z. B. `1.1hLaser (20260721)`, dann
läuft auf der Steuerung eine angepasste Grbl-Variante, die sich selbst so nennt
(Begrüßung `Grbl 1.1hLaser ['$' for help]`). Das ist kein Fehler der App; die Mindestversion 1.1 wird
trotzdem richtig erkannt.

Selbst nachprüfen: Reiter **Console**, `$I` eingeben und senden (fragt nur Informationen ab, die Maschine bewegt sich nicht).

# Gerber to G-code Wizard

*[Deutsche Version](Gerber-to-G-code-Wizard)*

The wizard converts the manufacturing files of a PCB (Gerber and Excellon) into G-code right inside
PCB-Control. It uses the command line program [pcb2gcode](https://github.com/pcb2gcode/pcb2gcode).

**Open:** Ribbon → *Wizards & Tools* → **Gerber to G-code Wizard (pcb2gcode)**

> The wizard sends **nothing to the machine**. It only creates G-code files, which you load into the
> G-code Editor or save. You start the job as usual.

## pcb2gcode

The top of the dialog shows which pcb2gcode is used and its version. It is searched in this order:

1. a program you selected yourself with **Select pcb2gcode…**,
2. the pcb2gcode shipped with the macOS app (shown as *built into PCB-Control*, see [[Building the macOS App]]),
3. the `PATH` plus `/opt/local/bin` (MacPorts), `/opt/homebrew/bin`, `/usr/local/bin`, `/usr/bin`.

If nothing is found, *Generate G-code* is disabled. Install pcb2gcode or select it with
*Select pcb2gcode…*. The path can only be set through this file dialog on the computer running
PCB-Control – not from the network.

## Files

At least one file, all from the same board export:

| Field | Examples |
|---|---|
| Front copper | `*-F_Cu.gbr`, `*.GTL` |
| Back copper | `*-B_Cu.gbr`, `*.GBL` |
| Board outline | `*-Edge_Cuts.gbr`, `*.GKO`, `*.GM1` |
| Drill file | Excellon, `*.drl`, `*.xln` |

## Parameters

All values in mm, mm/min, RPM or seconds. Z0 is the copper surface, so depths are **negative**.
Values are stored per computer; **Default values** restores the defaults.

### Isolation milling (copper layers)

| Field | Default | Meaning |
|---|---|---|
| Tool diameter | 0.2 mm | Effective cutting width of the engraving bit at the milling depth |
| Isolation width | 0 mm | Minimum width of copper removed around the tracks; 0 = a single pass |
| Overlap | 50 % | Overlap between passes if more than one pass is needed |
| Milling depth | −0.05 mm | Milling depth |
| Feed / Plunge feed | 200 / 50 mm/min | |
| Spindle | 10000 RPM | |

### General

| Field | Default | Meaning |
|---|---|---|
| Safe height | 2 mm | Z for rapid moves |
| Tool change height | 20 mm | Z for the tool change pause (M0), not below Safe height |
| Spindle spin-up | 1 s | Dwell after starting the spindle |
| Zero at lower left | on | The lower left corner of the board is at X0 Y0 |

### Board outline

| Field | Default | Meaning |
|---|---|---|
| Cutter diameter | 1 mm | |
| Cut depth | −1.7 mm | Final depth: board thickness plus a little |
| Depth per pass | 0.6 mm | |
| Feed / Plunge feed | 150 / 50 mm/min | |
| Spindle | 10000 RPM | |
| Zero at board edge | off | X0 Y0 is at the lower left corner of the **finished board edge** (see below) |

### Drilling (from the front side)

| Field | Default | Meaning |
|---|---|---|
| Drill depth | −1.8 mm | Final depth |
| Plunge feed | 50 mm/min | |
| Spindle | 10000 RPM | |
| One drill for all holes | off | All holes with one bit, only one stop (M0) at the start. pcb2gcode names the largest hole size there – just insert the bit you want. |

Without *One drill for all holes* the program stops with **M0** for each drill size.
**Set Z zero again after every tool change!**

### Zero at board edge

Normally pcb2gcode puts X0 Y0 at the outer edge of the cutter path – about cutter diameter plus
half the line width of the outline away from the actual board edge. With this option PCB-Control
measures the outline in a quick pre-run and shifts all layers so that X0 Y0 is exactly the lower left
corner of the finished board. The outline cutter path then runs outside of it (offset by the cutter
radius). Needs an outline file and applies to all layers.

## Fixed for Grbl 1.1

These pcb2gcode options are always set, because Grbl 1.1 does not understand the commands otherwise:

- metric input and output
- no `G64` (path blending), no `M6` (tool change: pause with `M0` instead)
- no `G81` (drill cycle), no `G91.1`
- drilling and outline cutting from the front side (`--drill-side=front`, `--cut-side=front`)

Invalid or implausible values (e.g. positive depths, tool change height below safe height) are
rejected before running.

## Result

After **Generate G-code** a list of the generated files appears:

- **Load** loads the file into the G-code Editor (then shows *loaded* with the time),
- **Save…** saves it.

Files, settings and results are kept until PCB-Control is closed. After milling the copper layer you
can open the wizard again and load the next file (drilling, outline). The pcb2gcode log and the
command line used are shown as well.

## Typical workflow

1. Clamp the board, insert the engraving bit, set X/Y zero (e.g. with [[Camera and Set Cam Zero]]), probe Z.
2. Optional: record and apply a heightmap (Heightmap Tools).
3. Open the wizard, select the files, *Generate G-code*, **Load** the copper layer, start the job.
4. Insert the drill, zero Z again, load and start the drill file.
5. Insert the outline cutter, zero Z again, load and start the outline file.

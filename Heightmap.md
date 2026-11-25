*[Deutsche Version](Höhenkarte)*

# Heightmap Tool

PCB blanks are never perfectly flat. A warp of a few tenths of a millimetre is enough for a V-bit to miss the
copper in one place and cut too deep in another. The heightmap measures the surface at many points and adjusts
the Z values in the G-code to follow it.

The tool comes unchanged from GrooveControl. The detailed original description (with video):
[Heightmap Tool in the GrooveControl wiki](https://github.com/ivomirb/GrooveControl/wiki/Heightmap-Tool)

> ⚠️ The heightmap changes Z coordinates before the G-code is sent to the machine. Always check the result in
> the 3D view before starting, and for the first few times mill with a hand on the emergency stop.

## Turning it on

Ribbon → Wizards & Tools → **Heightmap Tools**. The **3D View** tab then has a **Heightmap** button with all
commands. This is only needed once.

## Workflow

1. Create G-code with **Z zero on the copper surface** (e.g. with the [[Gerber to G-code Wizard (English)]]) and load it.
2. Clamp the board and set the **X/Y zero** (e.g. with [[Camera and Set Cam Zero]]).
3. **Heightmap → Heightmap Settings**: **Auto Size** takes the area from the loaded G-code.
   Set the point count and probe values (see below).
4. **Prepare probing**: on a PCB the copper itself is the contact – one clip on the copper, the other on the
   bit or collet. The wires must reach the whole area.
5. Jog to the **Anchor Point** and choose **Heightmap → Generate Heightmap**. The machine probes the anchor
   point first and then every grid point with `G38.2`. The grid then appears in the 3D view.
6. Optionally **Save Heightmap** – it is stored as a CSV file and can be loaded again with **Load Heightmap**.
7. **Apply Heightmap**: the G-code is split into short pieces that follow the surface.
   **Revert G-code changes** undoes this (if *Preserve Original Lines* is on).
8. Check the result in the 3D view (View, Simulate).
9. Change the tool if needed, zero Z again at the **anchor point** and start the job.

With several files (e.g. isolation milling, drilling, outline) load each file and apply the heightmap to each.

## Settings

**Grid Dimensions** – where to probe (work coordinates):
- **Start**, **Size**: front left corner and size of the area; **Auto Size** takes them from the G-code.
- **Probe Point Count**: number of points in X and Y. Use more points in the direction with more warp.
- **Anchor Point**: the reference height is measured here. The tool must later be zeroed at exactly this spot.
- Changes in this section clear an existing heightmap.

**Z Probe Settings** – how to probe:
- **Seek**: how far down to search. **Feed**: probing speed (slower = more accurate).
- **Retract**: lift between points; choose more than the expected warp.
- **Horizontal Move**: speed between points. If the probe touches something on the way, probing is aborted.

**Toolpath Settings** – how the G-code is adjusted (global for all heightmaps):
- **Min Segment Length**, **Z Threshold**, **Arc Threshold**: how finely lines and arcs are split.
- **Apply To Rapids**: also adjust rapid moves (`G0`) – only needed for very uneven surfaces with little clearance.
- **Preserve Original Lines**: keep the original lines as comments, needed for *Revert G-code changes*.

The *Grid Dimensions* and *Z Probe Settings* are stored in the heightmap file.

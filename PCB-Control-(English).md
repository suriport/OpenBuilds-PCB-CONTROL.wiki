<p align="center"><img src="https://raw.githubusercontent.com/wiki/suriport/OpenBuilds-PCB-CONTROL/images/pcb-control-logo.png" alt="PCB-Control" width="320"></p>

# PCB-Control

*[Deutsche Version](Home)*

**PCB-Control** is host software for CNC machines running **Grbl**, **grblHAL** and **FluidNC**
(USB serial or Telnet/WiFi), adapted for **milling printed circuit boards**.

It is based on [GrooveControl](https://github.com/ivomirb/GrooveControl), an actively maintained
successor of OpenBuilds CONTROL. PCB-Control keeps all of its features (job simulator, heightmap,
macro manager, origin history, etc.) and adds tools for making PCBs.

> ⚠️ PCB-Control controls a real machine with a spinning tool. Always try new features first
> without a tool, with Z raised and a hand on the emergency stop.

**Current version: [1.1.0](https://github.com/suriport/OpenBuilds-PCB-CONTROL/releases/latest)** (macOS, Intel) – download and changes: [[Releases]]

## New features compared to GrooveControl

| Feature | Where in the app | Page |
|---|---|---|
| Convert Gerber files directly into G-code (with pcb2gcode) | Ribbon → Wizards & Tools → *Gerber to G-code Wizard (pcb2gcode)* | [[Gerber to G-code Wizard (English)]] |
| Webcam with crosshair, set the work zero with the camera | Settings → *Hardware*, workspace → *Cam* tab | [[Camera and Set Cam Zero]] |
| Protection against foreign web pages accessing the machine | automatic | [[Access Protection]] |
| Minor improvements (macOS file dialog, tooltips on macOS, jog override bug) | – | [[Minor Changes]] |

Answers to common questions (e.g. "gnea" in the firmware display): [[Notes and FAQ]]

## For developers

- [[Building the macOS App]] – local `.dmg` with pcb2gcode included
- [[Development and GrooveControl Updates]] – running, debugging, merging updates from GrooveControl

## Differences from the original at a glance

- Name "PCB-Control" (window titles, `package.json`, app ID `pcb.control`, mobile jog page).
  Internally `APP_NAME` stays "Groove Control" because macros check for it.
- The automatic update check is **off** by default (`enableUpdates: false`); when turned on it looks at
  the PCB-Control releases ([[Releases]]).
- All own extensions live in separate files where possible (`app/js/pcb/`, `src/pcb2gcode.js`,
  `build/pcb-mac-x64.cjs`, `build/bundle-pcb2gcode.mjs`), so updates from GrooveControl are easy to merge.

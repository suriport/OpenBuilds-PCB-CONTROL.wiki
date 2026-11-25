# Minor Changes

*[Deutsche Version](Kleinere-Änderungen)*

## File dialog on macOS without filters

With file type filters, the search in the macOS open dialog finds no files (e.g. `*.nc`).
On macOS the dialog is therefore shown without filters; Windows and Linux keep the filters.

## Own tooltips on macOS

On macOS 26 Electron does not show the normal tooltips – so all help texts behind the question marks
were missing. PCB-Control therefore draws tooltips itself on macOS (`app/js/pcb/tooltips.js`,
they appear after half a second). Windows and Linux keep using the system tooltips.

## Invalid jog override values are ignored

The jog override slider (`#jro`) once stored the value "undefined". This turned every jog command
into `F NaN` and Grbl answered with *error 2* – jogging stopped working completely.

Now:

- An invalid stored value at startup is replaced by **100 %** (as on a fresh install).
- An invalid value during operation is ignored and the last valid value is kept.
- Valid values are numbers from 1 to 100 %.

## Name, logo and updates

- Visible name **PCB-Control** (windows, app, mobile jog page).
- Own logo on the start screen (`app/js/pcb/splash.js`) and own app icon; no Groove Control logo in the title bar.
- Help & Troubleshooting: **PCB Control** opens the GitHub repo, **PCB Control Docs** this wiki; Groove Forum removed.
- Heightmap → Documentation opens the [[Heightmap]] page in this wiki.
- Own tray icons (Windows/Linux) and "Quit PCB-Control" in the tray or Dock menu.
- The automatic update check on startup is **off** by default (Settings → "Check for updates on startup").
  It looks at the PCB-Control releases, no longer at GrooveControl – see [[Releases]].

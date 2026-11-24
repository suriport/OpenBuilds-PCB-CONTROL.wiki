*[Deutsche Version](Versionen)*

# Releases

All versions with downloads: [GitHub Releases](https://github.com/suriport/OpenBuilds-PCB-CONTROL/releases)

## PCB-Control 1.1.0

[Release v1.1.0](https://github.com/suriport/OpenBuilds-PCB-CONTROL/releases/tag/v1.1.0)

First published version of PCB-Control. PCB-Control is a fork of
[Groove Control](https://github.com/ivomirb/GrooveControl) 1.0.0, adapted for milling printed circuit boards.
It keeps all features of Groove Control, plus:

- Gerber to G-code wizard using pcb2gcode (included in the macOS app) – [[Gerber to G-code Wizard (English)]]
- *Cam* tab with crosshair, rotate, mirror, zoom and Set Cam Zero X/Y – [[Camera and Set Cam Zero]]
- Protection against access from foreign web pages – [[Access Protection]]
- Own tooltips and file dialog without filters on macOS, invalid jog override values are ignored – [[Minor Changes]]
- PCB-Control logo on the start screen, own app icon, links to the PCB-Control repository and this wiki
- The update check looks at the PCB-Control releases (see below)

**Download:** `PCB-Control-1.1.0.dmg` – macOS, Intel (x64). The app is only ad-hoc signed and not
notarized: open it the first time with right-click → *Open*.

## Update check

- The check on startup is **off** by default. Turn it on in **Settings → "Check for updates on startup"**.
- It reads `latest-mac.yml` from the latest release of this repository and compares the version with the installed one.
- On macOS an update is not installed automatically: the app reports the new version and opens the release page.
- The installed version and what is new are shown under **Help & Troubleshooting** ("What's new in this version",
  from `CHANGELOG.txt`).

## Publishing a new version (for developers)

1. Set the version: `npm version <x.y.z> --no-git-tag-version`
2. Add an entry `v<x.y.z>` with the changes at the top of `CHANGELOG.txt`.
3. Build the app (see [[Building the macOS App]]); `dist-pcb/` then contains the `.dmg`, `.dmg.blockmap` and `latest-mac.yml`.
4. Push the commit, then create a release with tag `v<x.y.z>` and upload **all three files**, e.g.:
   `gh release create v<x.y.z> --repo suriport/OpenBuilds-PCB-CONTROL --target master dist-pcb/PCB-Control-<x.y.z>.dmg dist-pcb/PCB-Control-<x.y.z>.dmg.blockmap dist-pcb/latest-mac.yml`
   Without `latest-mac.yml` the update check does not find the new version.

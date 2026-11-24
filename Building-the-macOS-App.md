# Building the macOS App

*[Deutsche Version](macOS-App-bauen)*

PCB-Control can be built locally as an Intel macOS app (`.dmg`) – ad-hoc signed, no Apple developer
account needed, nothing is published.

## Requirements

- Node 26 (`nvm use` in the project folder), then `npm install`
- Xcode Command Line Tools (`otool`, `install_name_tool`, `codesign`)
- For the shipped pcb2gcode: a pcb2gcode built with **MacPorts** including its libraries

## 1. Ship pcb2gcode (optional, once)

```bash
node build/bundle-pcb2gcode.mjs
```

Optionally pass the path to the pcb2gcode program as an argument
(default: `~/Projekte/build-pcb2gcode/pcb2gcode/build/pcb2gcode`).

The script copies pcb2gcode with all libraries from `/opt/local` into `vendor/pcb2gcode/mac-x64`,
changes the library references to "next to the program", signs everything again (ad-hoc) and
collects the license texts (pcb2gcode is GPL-3, the libraries are GPL/LGPL/MIT/BSD-like).
`vendor/` is not in git.

The app also works without this step; the [[Gerber to G-code Wizard (English)]] then looks for an
installed pcb2gcode.

## 2. Build the app

```bash
npx electron-builder --mac dmg --x64 --publish never --config build/pcb-mac-x64.cjs
```

Result: `dist-pcb/PCB-Control-<version>.dmg`

`build/pcb-mac-x64.cjs` takes the `build` settings from `package.json` and only changes:

- pcb2gcode from `vendor/pcb2gcode/mac-x64` as an extra resource (outside of `app.asar`, because
  programs cannot be started from inside the archive)
- output folder `dist-pcb`, ad-hoc signature, nothing published
- old builds and `vendor/` are not packed into the app

The app has the camera entitlement (`build/entitlements.mac.plist`) for [[Camera and Set Cam Zero]].

The app icon comes from `build/pcb/icon.icns` (made from the PCB-Control icon); `build/pcb-mac-x64.cjs` sets it for the app and the `.dmg`.

## Note

Since the app is not notarized, start it the first time with right-click → *Open*.

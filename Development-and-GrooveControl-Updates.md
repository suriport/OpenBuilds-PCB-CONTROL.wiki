# Development and GrooveControl Updates

*[Deutsche Version](Entwicklung-und-GrooveControl-Updates)*

## Running

```bash
nvm use
npm install
npm run run-local
```

With debug output: `DEBUGCONTROL=true npm run run-local`

- Web server port: 3020, otherwise 3000/3200/3220; set a fixed one with `GROOVE_WEB_PORT`.
- Only **one instance** can run. If one is already running (even an old one), a new start quits immediately and silently.
- There are no automated tests – check changes in the app, preferably without a machine or with a
  secured machine (spindle off, tool removed, Z raised, hand on the emergency stop).
- Static analysis with ESLint (`eslint.config.mjs`).

## Where are the PCB-Control extensions?

| File | Contents |
|---|---|
| `app/js/pcb/gerberwizard.js` | UI of the [[Gerber to G-code Wizard (English)]] |
| `src/pcb2gcode.js` | Backend: find and run pcb2gcode (`POST /pcb2gcode`) |
| `app/js/pcb/camera.js` | [[Camera and Set Cam Zero]] |
| `app/js/pcb/tooltips.js` | own tooltips on macOS |
| `src/server.js` | [[Access Protection]] (token and origin check) |
| `build/pcb-mac-x64.cjs`, `build/bundle-pcb2gcode.mjs` | [[Building the macOS App]] |

Changes in GrooveControl files are kept small and marked with a `PCB-Control` comment.

## Merging updates from GrooveControl

```bash
git fetch groove
git checkout -b merge-groove
git merge groove/master
```

- Never merge directly into `master`.
- Review the changes first and flag everything that creates or sends machine commands or manages
  their state (jog, stop/reset, feed hold, alarm, overrides, queue/streaming, heightmap, access protection).
- Then test on the secured machine.

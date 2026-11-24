# Notes and FAQ

*[Deutsche Version](Hinweise-und-FAQ)*

## What does "gnea" mean under Firmware?

On the **Help & Troubleshooting** page, *Communications → Firmware* shows for example:

```
gnea 1.1h (20190825)
```

The display has three parts:

| Part | Origin |
|---|---|
| `gnea` | Platform. GrooveControl's internal name for standard Grbl, after the GitHub project [gnea/grbl](https://github.com/gnea/grbl). The other platforms are `grblHAL` and `FluidNC`. |
| `1.1h` | Version as reported by the controller on `$I` (`[VER:1.1h.20190825:]`) |
| `(20190825)` | Build date from the same answer |

So PCB-Control shows exactly what the controller reports. If it says e.g. `1.1hLaser (20260721)`, the
controller runs a customized Grbl variant that calls itself that (greeting `Grbl 1.1hLaser ['$' for help]`).
This is not a bug in the app; the minimum version 1.1 is still detected correctly.

Check it yourself: **Console** tab, type `$I` and send it (only queries information, the machine does not move).

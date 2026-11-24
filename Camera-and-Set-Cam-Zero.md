# Camera and Set Cam Zero

*[Deutsche Version](Kamera-und-Set-Cam-Zero)*

A webcam mounted on the machine shows the workpiece with a crosshair. This lets you put the X/Y
zero exactly on a mark, a hole or the corner of the board.

## Setup

Settings → **Hardware** tab:

- **Enable Camera** – only then the **Cam** tab appears in the workspace (next to 3D View, Console, Macros, G-code Editor).
- **Camera** – select the camera; the button with the arrows searches for cameras again.
  The first time, the system asks for camera permission.
- **Offset X / Y** – distance from the spindle to the center of the camera image in machine coordinates (mm).

Settings are stored per computer. The macOS app has the required camera permission.

### Finding the offset

1. Scratch a small mark into a scrap piece with a pointed tool (or drill a hole) and note the machine position (MCS).
2. Without lowering Z, jog until the mark is exactly under the crosshair.
3. Now read the machine position of the spindle. The offset is the difference:
   mark scratched at X = 100, mark is under the crosshair with the spindle at X = 60 → Offset X = 100 − 60 = **+40**.
   Same for Y.

Rule of thumb: **Offset = position of the mark − position of the spindle while the mark is under the crosshair.**

## "Cam" tab

Live image with a toolbar:

| Button | Function |
|---|---|
| Crosshair | on/off |
| Rotate | by 90° |
| Mirror | horizontally / vertically |
| Zoom − / display / Zoom + | magnification (also with the mouse wheel); clicking the display resets to 1× |

Rotation, mirroring and zoom are remembered. The image only runs while the tab is visible.

## Set Cam Zero X / Y

1. Jog the machine until the desired zero point is exactly under the crosshair.
2. Click **Set Cam Zero X** and/or **Set Cam Zero Y**.

This sends the same command as *Set Zero* in the position display (DRO), but with the camera offset:

```
G10 P0 L20 X<-Offset X>
G10 P0 L20 Y<-Offset Y>
```

So the current spindle position gets the value −offset, which makes the point under the crosshair
zero. In inch mode (`G20`) the value is converted.

- **The machine does not move.**
- The buttons are only enabled while the machine is **connected and idle** (no job, no pause, no alarm).
- The tooltip shows the offset and the exact command that will be sent.

> After setting the zero, check it with *Goto X0 Y0* (raise Z first!) and verify that the spindle is above the intended point.

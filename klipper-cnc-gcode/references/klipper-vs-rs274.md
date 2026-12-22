# How Klipper reads CAM G-code

Read this when a line is reported as skipped, partly lost or refused and you need the reason.

| CAM line | Klipper sees | Result |
|---|---|---|
| `G01 X1 Y2` | command `G01` | skipped |
| `G00 S10000`, then a bare `M3` | `G00`; then `M3` without `S` | the speed is lost |
| `S12000M03` | command `S12000` | skipped, the spindle stays off |
| `F120.0` alone | command `F120.0` | skipped, the old feed stays |
| `X2Y17` (modal move) | command `X2` | skipped |
| `M5 (Spindle stop.)` | command `M5 (` | skipped, the spindle keeps running |
| `M3 S12000 (on)` | `S` = `12000 (` | runs, but a macro that reads the value as a number gets its default |
| `G0 Z2 ( retract )` | `Z` = `2 (` | error, the job stops |
| `G21 G90` | command `G21` with a parameter `G90` | the second command is lost |
| `M6`, `M0` | unknown | the stop does not happen |
| `G4 P1.0` | 1 millisecond | often meant as 1 second |

## Words in the output of `check`

| Word | Meaning | What to do |
|---|---|---|
| skipped | unknown to Klipper, the whole line is ignored | convert |
| error | Klipper stops the job at this line | convert |
| partly lost | the first command runs, the rest of the line does not | convert |
| other meaning | runs, but does something else than in RS-274 (`G28`, short `G4 P`) | decide by hand |
| DANGER | a move ends below Z0 while the spindle is off | never run this file |

A converted file with a very short intended dwell can show "other meaning" when you check it again. `convert` knows the unit, a second `check` does not.

## Refused by `convert`, and the usual way out

| Refused | Way out in the CAM program |
|---|---|
| canned cycles `G81`-`G89` | expand drill cycles to plain moves |
| `G28` | end with a normal move to a safe Z |
| `G43`, tool length offsets | one file per tool, set Z again after each change |
| `G92` | set the work zero on the machine, outside the job |
| arcs with `R`, or with absolute centres (`G90.1`) | incremental `I J` arcs, or straight segments |
| variables, expressions, `O` words | a plain post-processor |

Sources: [Klipper dispatcher](https://github.com/Klipper3d/klipper/blob/master/klippy/gcode.py), [gcode_move.py](https://github.com/Klipper3d/klipper/blob/master/klippy/extras/gcode_move.py), [LinuxCNC order of execution](https://linuxcnc.org/docs/html/gcode/overview.html).
The story behind it: [Klipper silently skips CAM G-code](https://github.com/Sepehr-dev632/notes-from-the-bench/tree/main/klipper-silently-skips-cam-gcode).

---
name: klipper-cnc-gcode
description: Check and convert CAM G-code (FlatCAM, pcb2gcode, Vectric, Fusion, any RS-274 or GRBL/Mach3 post) before it runs on a CNC, router or PCB mill driven by Klipper. Use this skill whenever somebody wants to run, upload, fix or review a .nc, .ngc, .tap or .gcode file from a CAM program on Klipper, Mainsail, Fluidd or Moonraker, writes a post-processor or upload script for such a machine, or reports symptoms like "the job finished but nothing moved", "the spindle did not start", "the bit was dragged through the work", or "Unknown command" in klippy.log. Use it even if the file looks normal, because Klipper skips lines it does not know and still reports the job as complete.
license: MIT, except scripts/replay_with_klipper.py (GPL-3.0-or-later)
compatibility: Python 3, standard library only. The optional replay needs a local Klipper checkout.
---

# CAM G-code on Klipper

Klipper compares the first word of a line as text. `G00`, `M03`, `S12000M03` and a bare `X2Y17` are unknown to it, and an unknown command only prints a console line: the job goes on and ends as "complete". The dangerous case is a *half*-understood file, for example when the plunges run and the spindle command does not. So never judge a file by reading it, and never judge a job by its status. Run the scripts.

Run the commands from this skill's folder, or use full paths.

## Workflow

1. **Get the machine's config if you can.** `M3`, `M5`, `M8` and `M9` exist in Klipper only as macros. Pass `--config printer.cfg`. Without it the script assumes the usual macros exist; tell the user that this is an assumption.

2. **Check the source file.**
   ```
   python scripts/camklip.py check job.nc --config printer.cfg
   ```
   Exit code 0 means that every line runs as written. Otherwise report the counts that matter to the user: moves in the file against moves executed, and any `DANGER` line.

3. **Convert it, if the check failed.**
   ```
   python scripts/camklip.py convert job.nc job.gcode --dwell s --stops drop --config printer.cfg
   ```
   Two options are decisions about the machine. Do not guess them:
   - `--dwell s|ms`: the unit of `G4 P` in the source. Find it in the CAM program's documentation or ask. A wrong choice makes spindle spin-up 1000 times too short or too long.
   - `--stops drop|MACRO`: what `M0`, `M1` and `M6` should do. `drop` removes a tool-change stop, so use it only when the file really has one tool. Otherwise name a macro that pauses.

   `--rapid` is the speed of `G0` in mm/min (default 1500). It must be within what the machine can do.

4. **If it says `REFUSED`, change the source, not the script.** The message names the line. Canned cycles, `G28`, `G43`, `G92`, `R` arcs and expressions are refused because a wrong translation moves the tool to the wrong place. Usually another post-processor setting in the CAM program solves it. See [references/klipper-vs-rs274.md](references/klipper-vs-rs274.md).

5. **Optional, stronger: replay through Klipper's real parser** when a Klipper checkout is on this PC. It needs no printer:
   ```
   python scripts/replay_with_klipper.py /path/to/klipper job.gcode
   ```
   Use the version that the machine runs, if possible.

6. **Hand over with the limits.** Say what was checked, and recommend a first run in the air, 5 mm above the work, with a hand on the emergency stop. Afterwards: `grep "Unknown command" klippy.log`.

Do not upload or start a job yourself unless the user asked for exactly that. These scripts never contact a machine.

## Traps when you write G-code or a post-processor for Klipper

- One command per line, no leading zeros: `M3 S12000`, never `S12000M03`.
- Comments with `;`. A `( )` comment can turn `M5` into an unknown command, and the spindle keeps running.
- `G0` is not a rapid: it shares the last `F` with `G1`. Give each travel move its own feed and restore the cutting feed after it.
- `G4 P` is in milliseconds.
- `G28` starts homing.
- Do not test with a list of forbidden words. It finds only the mistakes that somebody already knew. Count skipped lines and executed moves instead.

## Example

[examples/drill.ngc](examples/drill.ngc) drills three holes. As it is, only part of it runs and the bit goes down with the spindle off:

```
python scripts/camklip.py check examples/drill.ngc
python scripts/camklip.py convert examples/drill.ngc drill.gcode --dwell s --stops drop
```

## What was tested

- Unit tests: `python -m unittest test_camklip` in `scripts/`.
- Line splitting and verdicts against Klipper's own parser: 100,000 random lines on each of two versions (v0.13.0-740 and master of 11 December 2026), no difference.
- Output of FlatCAM 8.994, pcb2gcode 2.4.0 and one Vectric job, replayed on a PC.
- **Not tested:** a converted file on a real machine, other post-processors, files with several tools on a machine.
- The scripts do not know travel limits, clamps or stock. They compare end points, not arc centres or feeds.

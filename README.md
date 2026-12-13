# LarpBench

[Português](README.pt-BR.md)

In-game F4 menu for standardized performance tests: the same 6 routes, time of day, weather and speed on every machine, so results can be compared. Source code: https://github.com/NaoNerfaMeuQ/larp-neo-xess-rtx3060/tree/main/bench (GPL-3.0-or-later).

## Install
With the game closed, copy the `mods\` folder into your Neo folder (next to `bin\`). In game, F4 opens the menu. Made for game build 1.0.2.1.

- `mods\LarpBench.dll` - the mod
- `mods\LarpBench.ini` - time of day, weather, route speed, warm-up
- `mods\routes\route-1..6.txt` - the routes (plain text: `t_ms x y z yaw pitch`)
- `bench-fps.ps1` - joins the report (`mods\bench\bench-*.txt`) with `logs\play.log` and prints FPS per scene

Usage: `powershell -ExecutionPolicy Bypass -File bench-fps.ps1 -Report mods\bench\bench-YYYYMMDD-HHMMSS.txt -Log logs\play.log`

The bench only measures; it does not change graphics or memory settings.

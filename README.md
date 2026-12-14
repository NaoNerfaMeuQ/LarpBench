# LarpBench

[Português](README.pt-BR.md)

In-game F4 menu for standardized performance tests: the same 6 routes, time of day, weather and speed on every machine, so results can be compared. Source code: https://github.com/NaoNerfaMeuQ/larp-neo-xess-rtx3060/tree/main/bench (GPL-3.0-or-later).

## Install
With the game closed, copy the `mods\` folder into your Neo folder (next to `bin\`). In game, F4 opens the menu. Made for game build 1.0.2.1.

- `mods\LarpBench.dll` - the mod
- `mods\LarpBench.ini` - time of day, weather, route speed (25-300%), warm-up, repeats (1-10)
- `mods\routes\route-1..6.txt` - the routes (plain text: `t_ms x y z yaw pitch`)
- `bench-fps.ps1` - joins the report (`mods\bench\bench-*.txt`) with the Neo log and prints FPS per scene (works with and without frame generation) and, with repeats, the mean and spread per route

Usage: `powershell -ExecutionPolicy Bypass -File bench-fps.ps1 -Report mods\bench\bench-YYYYMMDD-HHMMSS.txt` (it reads `logs\play.log` and `logs\play.log.err`; or pass `-Log <file>`).

F4 menu: *Route speed* goes from 25% to 300% (above 100% the run is shorter but streams harder, so compare runs only at the same speed). *Repeats* plays the whole set of routes 1-10 times in a row; every run is listed in the report, and a large spread between runs of the same route means they are not comparable. The log keeps 5 s averages, so the script reports the slowest 5 s window, not a per-frame 1% low.

The bench only measures; it does not change graphics or memory settings.

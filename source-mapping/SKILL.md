---
name: source-mapping
description: Generate or revise Source 1 maps in this Source_Maps workspace, compile VMFs and BSPs for Half-Life 2 or Garry's Mod, and inspect the results with the project viewer. Use for brush layouts, spawns, visibility, lighting and live map iteration. Excludes Source 2.
---

# Source mapping

Work from the project root containing build.py and viewer.py. Use the project Python at `.venv\Scripts\python.exe`. See README.md for installation and supported formats.

## Author

- Identify the target game, play space, spawn count, important views and circulation before detailing. Use the user's named source if provided. For a new map, create a separate `maps/gm_name.py` with a `create()` function returning an srctools VMF. See maps/gm_tideworks.py for an example. Treat build/ as disposable output.
- Use Z up, integer coordinates, convex solids and aligned boundaries. Seal the playable area with structural world brushes. Use func_detail for trim and steps inside that seal. Check both sides of openings, the path from every start, and space above and below stairs and decks. Place info_player_start above walkable floors with clear standing space. Pick materials from the target game's mounted content.
- Prefer a loop or alternate path when the brief calls for exploration. Keep large clear areas when the brief calls for sandbox building. Use landmarks, changes of height and lighting to orient the player.
- Keep the generator deterministic. For hand-authored VMFs edit the original source in maps/ directly. If given only a BSP, inspect it and explain the limits of the compiled data.

## Inspect and deliver

Substitute the actual file and game in these PowerShell commands.

```powershell
.\.venv\Scripts\python.exe viewer.py maps\gm_name.py --game hl2 --capture build\review
.\.venv\Scripts\python.exe build.py maps\gm_name.py --game hl2
```

- Use `--game gmod` for Garry's Mod. An HL2 build only establishes HL2 compilation. If the requested compiler is unavailable, identify the missing target. A compatible shared-content preview may still be useful if clearly labeled.
- Review orbit, plan and spawn PNGs. Check the compiled world for gaps, blocked paths, misplaced starts and missing geometry. The preview uses symbolic colours, synthetic lighting and a free camera. Check collision, actual materials, lighting, props and game logic in the target game when possible.
- Read the compile output for leaks, missing materials, invalid solids and compile errors. Correct them in the source. A previous successful BSP can remain after a failed compile. Verify that the new build succeeded before citing the output.
- Report source, target, full BSP and what was actually tested. Keep playtest installation separate from building, and publish only when requested.

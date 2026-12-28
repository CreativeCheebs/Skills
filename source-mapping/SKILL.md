---
name: source-mapping
description: Generate or revise Source 1 maps in this Source_Maps workspace, compile VMFs and BSPs for Half-Life 2 or Garry's Mod, and inspect the results with the project viewer. Use for brush layouts, spawns, visibility, lighting and live map iteration. Excludes Source 2.
---

# Source mapping

First inspect the project and its instructions. If it provides `build.py`, `viewer.py` and `.venv`, use them from the project root. Adapt commands to the actual tools and paths available. See the project README for setup and supported formats.

## Author

- Identify the target game, play space, spawn count, important views and circulation before detailing. Use the user's named source if provided. For a new map, create a separate `maps/gm_name.py` with a `create()` function returning an srctools VMF. See maps/gm_tideworks.py for an example. Treat build/ as disposable output.
- Use Z up, integer coordinates, convex solids and aligned boundaries. Seal the playable area with structural world brushes. Use func_detail for trim and steps inside that seal. Check both sides of openings, the path from every start, and space above and below stairs and decks. Place info_player_start above walkable floors with clear standing space. Pick materials from the target game's mounted content.
- Prefer a loop or alternate path when the brief calls for exploration. Keep large clear areas when the brief calls for sandbox building. Use landmarks, changes of height and lighting to orient the player.
- Keep the generator deterministic. For hand-authored VMFs edit the original source in maps/ directly. If given only a BSP, inspect it and explain the limits of the compiled data.

## Reference-based expansions

- Inventory the supplied plans, images and videos. Review representative video frames and revisit uncertain landmarks. Record orientation, entrances, road connections, elevations and distinctive materials before placing geometry. Treat missing views and dimensions as uncertain rather than claiming exact accuracy.
- When asked to preserve an existing map, identify its authoritative source and create a separately named expansion. Preserve existing geometry, entities, assets, spawns and gameplay unless the request requires a change. An expanded sealed world may require replacing its outer sky brushes and adjusting viewing distance. State these changes and any lighting rebuild. Compare original brushes, entities and asset bytes against the expansion where feasible.
- Match important landmarks and routes first. Use static models for repeated detailed scenery when brush and vertex limits are tight. Give solid objects suitable collision, keep decorative foliage non-solid where appropriate, and verify openings and vehicle clearance. Do not infer unseen interiors as fact.
- Large open maps can make full VVIS very slow and Source limits may be close. Run an early VBSP build, review vertex, face, physics and other limits, and inspect warnings. Use lightmap scales, func_detail, appropriate visibility boundaries and reusable props thoughtfully. If full visibility is impractical, a `vvis -fast` build can be an explicitly labelled fallback, with full lighting compiled separately. It can draw more scenery and may perform worse. Do not represent it as a fully optimized build.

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

## Verification and packaging

- Exercise existing spawns and representative walking routes, approaches, stairs, bridges and underpasses in the target game or an isolated dedicated server when available. Trace collision for important models and openings. Vehicle-sized hull sweeps check clearance but do not establish vehicle handling. A dedicated server does not verify client visuals or frame rate.
- Inspect custom materials and models in the compiled BSP, including dependencies and collision files. Check the packed files against their source bytes and test the archive. Review compile logs for leaks, invalid geometry, missing assets, compiler limits and degenerate faces, including warnings inherited from the original map.
- Give the new BSP a unique name and package it in a separate addon with a short install guide. Report the compiler used, target runtime tested, approximate areas, outstanding warnings and whether lighting and visibility were fully compiled. Do not claim visual accuracy or performance that has not been verified in the client.

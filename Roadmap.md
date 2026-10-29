# Roadmap

Open Armada rebuilds Star Trek: Armada (2000) as an engine on Godot 4. It ships no game content and reads the files of an install the player owns. Each milestone ends in a tagged, archivable state with a check that shows it works.

| Milestone | Delivers |
|---|---|
| v0.1 | Model viewer: ships and stations load from the original model files with their textures. |
| v0.2 | Asset layer: every runtime data file the later milestones need loads from the install and previews in the asset browser. |
| v0.3 | Map sandbox: maps load, ships can be selected and moved. |
| v0.4 | Combat: weapons, special weapons, shields, crew, and damage; warp travel; and the forces that move ships, such as black holes, tractor beams, and collisions. |
| v0.5 | Economy and building: mining, crew, construction, the tech tree, fog of war. |
| v0.6 | Skirmish AI: the first playable game. |
| v0.7 | Interface and front end: menus, the in-game interface, saving and loading. |
| v0.8–v0.9 | Campaign by race. |
| v1.0 | The finale and builds for macOS, Windows, and Linux. |

## v0.2: asset layer

The engine reads the original files at runtime through its own readers. One game file system covers loose folders, the two archives, and the override layer, and finds files regardless of case. The asset check loads every in-scope file headlessly and reports each failure with its name and reason; the asset browser previews each kind of asset to show its meaning was understood.

In scope: models, textures, bitmaps, the palette, sounds, maps with their start positions, camera paths, and overview images, object definitions and tech trees, sprite tables, interface configurations, settings files, text tables, key and label maps, fonts, cursors, and mission objective texts.

Not in v0.2: video, the help system, AI plans, and the compiled mission and AI scripts.

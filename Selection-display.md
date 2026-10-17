# Selection display

Star Trek: Armada shows the status of units in the world, around each unit on screen. Open Armada rebuilds this display from rules recovered from the game's own program. The full rules, with the address of each one, are in `docs/selection-display.md` in the repository.

## What the game shows

- **Shield bar.** A bar 4 pixels high above the unit, as wide as the unit appears on screen. Its fill shows the shields left. The fill color fades from red at no shields to green at full shields. The unit under the cursor shows it, and so, most likely, do the player's own units.
- **Energy bar.** A yellow bar at the bottom edge of a selected ship. It shows special-weapon energy.
- **Crew dot.** A square of 7 by 7 pixels at the bottom-right corner of a selected unit. It is green, and turns yellow and then red as the crew falls to the race's yellow and red crew levels.
- **System icons.** A row of icons below a selected unit, one for each ship system it has.

## Open questions

- Where the game uses its shield-bar and crew-dot sprites. Its in-world display draws plain colored rectangles.
- How a system icon shows the state of its system.

## In Open Armada

The map sandbox draws the shield bar and the crew dot of each selected unit, and the shield bar of the unit under the cursor. This lets you compare a fight in the sandbox with the same fight in the original game. The energy bar and the system icons are not drawn yet, because the engine does not model special-weapon energy and does not show system state in the world.

Where the game's rule is unknown, the engine uses a stand-in. The screen box comes from the box around the unit's model in world axes, a unit shows the shield bar when it has a shield maximum, a game pixel is as large as the display scale of your screen, and every part draws in full-intensity colors because the game's display brightness is unknown. The unit under the cursor shows its bar only while the cursor is inside the window.

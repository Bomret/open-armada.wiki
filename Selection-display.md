# Selection display

Star Trek: Armada shows the status of units in the world, around each unit on screen. Open Armada rebuilds this display from rules recovered from the 1.2 `Armada.exe`. The full rules, with the address of each one, are in `docs/rules/selection-display.md` in the repository.

## When a unit shows it

The display follows the unit under the cursor, the hovered unit. It does not follow the selection.

- With no unit under the cursor, no unit shows a bar or a dot, selected or not.
- The hovered unit shows its shield bar at once.
- Every other unit of the hovered unit's team shows its shield bar too. These bars fade in: they appear after half a second of hovering and reach full strength after one second. Moving the cursor to a unit of another team starts the fade over.
- A selected unit among those also shows its crew dot, its energy bar, and its system icons, fading in the same way. A selected unit outside that group shows nothing.
- A hovered unit of team 0 shows only its own bar. If it is selected, its crew dot shows the fade that grew while nothing was hovered, so the dot can appear at once on the first hover.
- The hovered unit stays hovered for 0.4 seconds after the cursor last found it.

## What the game shows

- **Shield bar.** A bar 4 pixels high above the unit, as wide as the unit appears on screen. Its fill shows the shields left. The fill color fades from red at no shields to green at full shields.
- **Energy bar.** A yellow bar at the bottom edge of a ship. It shows special-weapon energy.
- **Crew dot.** A square of 7 by 7 pixels at the bottom-right corner of the unit. It is green, and turns yellow and then red as the crew falls to the race's yellow and red crew levels. It shows only for a unit whose maximum crew is not 0: its `maximumCrew`, or its `crewCost` where `maximumCrew` is missing.
- **System icons.** A row of icons below the unit, one for each ship system it has.

## Open questions

- Where the game uses its shield-bar and crew-dot sprites. Its in-world display draws plain colored rectangles.
- How a system icon shows the state of its system.

## In Open Armada

The map sandbox draws the shield bar and the crew dot by the rules above, with the hold and the fade. This lets you compare a fight in the sandbox with the same fight in the original game. The energy bar and the system icons are not drawn, because the engine does not model special-weapon energy and does not show system state in the world.

Where the game's rule is unknown, the engine uses a stand-in. The screen box comes from the box around the unit's model in world axes. The hover uses the same pick as a click. A unit shows the shield bar when it has a shield maximum. The crew dot follows the game's own rule above, whatever the unit's shield maximum. A game pixel is as large as the display scale of your screen. The fade is drawn as transparency in full-intensity colors, because the game's display brightness is unknown. No unit is hovered while the cursor is outside the window. A play run hovers the unit under its play pointer, never under the real mouse; the page Play runs describes it.

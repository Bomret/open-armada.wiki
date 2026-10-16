
# Map sandbox

The map sandbox opens one map of your Armada install as a live 3D scene. You can look around the map,
select units, and order ships to move. A map object that cannot be read is reported and skipped, and the map still opens. There is no combat,
building, AI, or sound yet.

## Start it

```sh
godot-mono --path . -- --game "<your Armada install>" --map <map name>
```

The map name is the name of a map in the install's `bzn` folder, such as `2duel`. The `ARMADA_DIR`
environment variable can replace `--game`.

## What you see

- Every object of the map, with its model, team color, and orientation, at the position the map stores.
- The map's background.
- Asteroid fields, whose rocks the engine generates.

## Controls

- Camera: scroll at the window edges or with the arrow keys, change the height with the mouse wheel, and
  rotate by dragging with the middle mouse button. On a trackpad, a two-finger pan changes the height and
  rotates, and a pinch changes the height.
- The sandbox confines the cursor to its window while the window has focus, so the edge scroll works at
  every edge. Press Esc to release the cursor until the window gains focus again.
- Select a unit with a left click, or several with a box drag. A selected unit shows a highlight and its
  name.
- Right-click a point to send the selected ships there. A point outside the map sends them to the nearest
  point of the map's edge. Stations do not move.

## Values read from the install

The camera reads its heights, limits, and rates from the install's `RTS_CFG.h`. Ships move with the speed,
turn rate, and bank angle of their physics definitions.

## Approximations

These parts are stand-ins until the game's own behavior is known:

- The camera's field of view and the control mapping.
- The default team color of a team whose map record sets none.
- The rock motion in asteroid fields: each rock spins and circles the field's center. The game simulates
  gravity between the rocks.
- Ships move by a simple model. They pass through planets and each other.
- A move order aimed outside the map goes to the nearest point of the map's edge.

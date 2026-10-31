# Map sandbox

The map sandbox opens one map of your Armada install as a live 3D scene. You can look around the map,
select units, and order ships to move. A map object that cannot be read is reported and skipped, and the map still opens. The sandbox can
also open a layout instead of a map. There is no building or AI yet.

## Start it

```sh
godot-mono --path . -- --game "<your Armada install>" --map <map name>
```

The map name is the name of a map in the install's `bzn` folder, such as `2duel`. The `ARMADA_DIR`
environment variable can replace `--game`.

## Open a layout

A layout is a JSONC file that you write yourself. It places objects the way a map does, so you can set up
an exact situation, such as two ships at a set range, and keep it in the repository. The game cannot load
a layout, and a layout has no start positions or overview image.

```sh
godot-mono --path . -- --game "<your Armada install>" --layout layouts/two-ships.jsonc
```

A relative path resolves against the directory your shell is in when you start the command, not the
project folder that `--path` names. `--layout` and `--map` cannot be given together. The sandbox behaves on a layout exactly as it does on a map.

A layout gives the playable area (`bounds`) and a list of `objects`, each with a `class`, a `team` from 0
to 8, and a `position`. It can also give each object a `label` and its facing (`right`, `up`, `front`), and
the layout a `background` model, `teamColors` per team, and an `ambient` light color. Comments and trailing
commas are allowed. A key that the layout does not list, or that an object gives twice, is a problem. An object outside
the bounds opens as it does on a map. The README section "Open a layout" lists every key and its default.

A layout object can also give a starting state, so a unit starts damaged: `crew` and `shields` as fractions from 0 to 1 of its class's maximum, and `destroyedSystems`, a list of ship systems (`Engines`, `LifeSupport`, `Weapons`, `ShieldGenerator`, `Sensors`) that start destroyed. A unit with less than one crew member starts derelict, with crew 0 and its shields down. From there the fight follows the combat rules: destroyed systems repair themselves, and shields regain while the shield generator works. Units of a shipped map always start at full strength.

A layout that cannot be read gives one problem that names the full path of the file and the line or the
faulty value, such as `objects[2].team`, and no scene opens.

## What you see

- Every object of the map, with its model, team color, and orientation, at the position the map stores.
- The map's background.
- Asteroid fields, whose rocks the engine generates.
- The effects of a fight. A hit on a unit with its shields up flashes a shield effect around the unit, colored from red to green by the shields left. A beam on a unit without shields shows a hull hit sprite. A unit whose shield generator is destroyed shows a shield-down overlay until the generator works again.
- A unit that a critical hit dooms stays on the map for 3 seconds (5 for a fast unit or a hero class), shows small explosions on itself, and then shows its fireball and leaves the map.
- The wear of a ship. A crew that falls shows crew damage nodes on the ship model, and a destroyed ship system shows the damage nodes of that system. A damage node can spray venting plasma or steam from the ship.
- The sounds of a fight. A weapon's fire sound and a fireball's sound fade with their distance from the camera, as the game fades them, and come from their direction. A fire sound follows its ship. A sound beyond 2000 units from the camera in the stock install is silent, and one that starts that far away is never heard.

## Controls

- Camera: scroll at the window edges or with the arrow keys, change the height with the mouse wheel, and
  rotate by dragging with the middle mouse button. On a trackpad, a two-finger pan changes the height and
  rotates, and a pinch changes the height.
- The sandbox confines the cursor to its window while the window has focus, so the edge scroll works at
  every edge. Press Esc to release the cursor until the window gains focus again.
- Select a unit with a left click, or several with a box drag. A selected unit shows a highlight and its
  name.
- Right-click a point to send the selected ships there. A point outside the map sends them to the nearest
  point of the map's edge. Stations do not move. Right-click a hostile unit to order the selected units that have
  weapons to attack it.

## How ships move

Ships fly by the game's flight model, so they accelerate, bank into a turn, and have a turning circle. A ship
turns only by banking, and it climbs or sinks toward the middle of the combat band, the height the click lands on.
A move order follows a path that the game's planner finds around asteroid fields, nebulae, black holes, and
starbases. A ship in a nebula flies slower, by the nebula's kind. With `OBSTACLE_AVOIDANCE` on, a ship steers
around ships, stations, and planets in its way. An attacking ship flies toward its target by path and then drives
at it until it is within weapon range, where it stops and faces it. A ship that has no thrust coasts: its speed
slows at a fixed rate while its rotation continues. A ship of the Borg flies by its own rules and never banks.

## Values read from the install

The camera reads its heights, limits, and rates from the install's `RTS_CFG.h`, and the path planner and the
obstacle avoidance read their keys from it too. Ships move with the coefficients of their physics definitions and
of `fastphys.odf`.
Combat sounds fade by the rolloff and the minimum and maximum distance of the install's `audio.odf`. A missing
file or value takes the game's default and is reported.

## Approximations

These parts are stand-ins until the game's own behavior is known:

- The camera's field of view and the control mapping.
- The default team color of a team whose map record sets none.
- The rock motion in asteroid fields: each rock spins and circles the field's center. The game simulates
  gravity between the rocks.
- Ship flight follows the game's flight model, with stand-ins where the game's value is not known. Warp is not modelled. The stock install turns obstacle avoidance off, so the stock sandbox has none. Ships separate where they overlap, as the game does, and a ship that overlaps a planet or an asteroid field is moved out of it.
- Parts of the shield effect and the dying phase: the shape of the shield around a unit, the point where a shield effect sits, the point and size of a small explosion, and the rate of a damage spray. The page Combat rules marks each as a stand-in.
- The shield-down overlay draws the overlay model's own texture under a white color. Whether the game draws it plain white is not known.
- A move order aimed outside the map goes to the nearest point of the map's edge.
- The curve of a combat sound's fade between its minimum and maximum distance. The game leaves that curve to
  DirectSound, which documents none, so the sandbox uses its own. A sound straight ahead is lifted by 3 dB to
  play as loud in each ear as the game plays it, so a sound off to one side is up to 3 dB louder in the near ear.



## ADR 0001: Read original files at runtime

The engine loads every asset straight from the player's install through its own readers, each time it needs it, instead of converting the install into Godot resources first. One code path means the asset check tests exactly what the game runs, and nothing derived from the game's data is written to disk. A cache can be added later if load times demand it.

## ADR 0002: Asset check runs inside Godot

The asset check is the engine itself, started headless with a check flag. Images and sounds then load through Godot's own runtime loaders, the same ones the game uses, instead of a separate tool's decoders. The check therefore needs Godot installed; format logic that does not need Godot is covered by unit tests that run anywhere.

## ADR 0003: Ships move by a kinematic model fed by the physics definition

In the map sandbox, a ship turns toward its target at its physics definition's `yawRotationRate`, banks up
to its `maxRoll`, travels at its `impulseSpeed`, and stops at the target. The engine does not reproduce
the game's flight controller (inertia and the `shp_`/`sy_`/`sp_` coefficients). The simple model lets ships
move in the first milestone with a live world. It can be replaced later without changing the scene.
Rejected: reverse-engineering the flight controller first, and pathfinding first.

## ADR 0004: Combat follows the rules recovered from the game

Combat applies the game's own rules for hits, shields, crew loss, system damage, repair, and destruction. The rules were recovered from `Armada.exe` and are written down in our own words before they are built. The object definitions give the numbers but not the rules that combine them, and combat outcomes are what players compare, so the reverse-engineering cost is paid first. A simple model with stand-ins, as ADR 0003 chose for motion, was rejected.

## ADR 0005: Runs log into Godot's own log

Every line the engine writes about a run goes through one `Log` with no Godot dependency. Each entry
carries its local time, a level (`INFO`, `WARN`, or `ERROR`), and the area of the engine that wrote it.
The engine's Godot side writes every entry through `GD.Print`, so the entries land in Godot's own rotated
`godot.log` beside the engine's own errors and crash backtraces. An own log file, a logging library, and a
custom Godot logger were rejected: each one adds a second place to look or code to maintain for a handful
of call sites.

## ADR 0006: Play runs drive the sandbox through its own input under Movie Maker

Play runs replay a play script on fixed simulated time under Godot's Movie Maker, which records frames and audio. Selection, orders, keys, and camera moves enter as input events at the unit's screen position, so a play run uses the same input path as a player. An own command bridge, desktop computer use, and a runtime MCP server alone were rejected: they cost more code, cannot hear audio, or do not repeat.

## ADR 0007: Layouts are read into the map model, not written as maps

The map sandbox can open a layout: a JSONC file, written outside the install, that places objects the way
a map does. The engine reads a layout into the same parsed map that the `.bzn` reader returns, and the
sandbox plans it unchanged, so maps and layouts share one plan path. A layout can also give an object a
starting state that a map does not carry: its crew and shields as fractions of its class's maximum, and its
destroyed ship systems. A map's units start at full strength. The engine writes no `.bzn` file, and a
layout in the repository holds no byte of an install. Rejected: a `.bzn` writer (binary files do not
diff, and the game would likely not load the output), an overlay on a shipped map (not reproducible from
the repository alone), a placement editor (a large interface that still needs a file format), a line
format of its own (it needs its own parser), starting state as play-script steps (play runs change state
only through player input), and starting state as a side table beside the map (the plan would branch on
the objects' source).

## ADR 0008: Ships without thrust coast inside the kinematic model

A ship that has no thrust coasts instead of stopping. This covers a dying unit, a derelict, and a ship whose
engines are destroyed. The game sends all three through one no-thrust branch of its physics step. That branch
keeps the ship's velocity and turn rate and slows the ship at 2.0 units per second squared until its speed
falls below 0.1. The sandbox keeps the kinematic model of ADR 0003 and starts the coast from the ship's
current speed and turn rate. The model reproduces only this branch of the game's flight controller. ADR 0008
amends ADR 0003.

The decision rejects two options. The game's whole flight controller brings the inertia that coasting
needs, but ADR 0003 already rejected it as reverse-engineering work of unknown size. A dead stop for every
ship without thrust is not the game's behavior, and a dying ship could not drift along its heading before it explodes.

## ADR 0009: Forced motion runs on the kinematic model until the flight model replaces it

Black holes, push-outs, and collision separation move ships by the game's rules inside the kinematic model of ADR 0003. A pushed ship keeps its new height, as in the game, which holds no flying height. The collision turn applies only its heading part, and a coasting ship keeps its bank, until the game's flight model replaces the kinematic model in a later feature.

## ADR 0010: Debris draws from the combat world's random source

When a unit ends, the combat world makes the random draws of its debris pieces from its own seeded random source, in the game's order, as the game draws them from its one shared random state. A unit's model therefore changes the draws later combat rolls see, as in the game.

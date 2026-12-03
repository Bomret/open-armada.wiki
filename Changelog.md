## CSharpier code formatter

The C# code is formatted with CSharpier 1.3.0, installed as a local dotnet tool, at a line width of 120. Run `dotnet tool restore` once, then `dotnet csharpier format .` to format and `dotnet csharpier check .` to check. The full verification command fails on unformatted code.

## Team-color lookup

Team colors use the lookup rule of the game. Each of the 27 team-color slots takes its color from the first key in `teamcolor.odf` that starts with the slot name, regardless of case. A slot that no key matches is black, as in the game, and the engine does not report it. On the stock install, the slots `alien`, `burntsienna`, and `cerulean` are black. The asset check, the model preview, and the map sandbox no longer list them as notes. A first match whose value is not three numbers is black, and its note names the slot and the key.

## Move-order target clamped to the map

In the map sandbox, a right-click outside the map no longer sends ships off the map. The order goes to the nearest point of the map's edge, the same limit the camera uses for its look-at point. A click inside the map is unchanged.

## GOG install support

The asset check accepts a GOG install that `innoextract -m` unpacked. The game files are byte-identical to the retail install, and the check exits 0 on the unpacked tree with no unclassified file. The files GOG adds (metadata, the IPX and DirectDraw wrappers, their setup scripts, and wrapper folders) are out of scope. `ScrnThms` and `Dcphr` are launcher marker files and are known but not loaded. A GOG install has no `splash.exe`, so its six `.ldl` text tables are reported as unsupported. The check does not fail on them. The retail counts do not change.

## Combat in the map sandbox

Units in the map sandbox fight. A right-click on a hostile unit orders the selected units to attack it. Units on red or yellow alert pick targets on their own, and units on green alert fire only at the target of an attack order. The alert keys come from the install's `Input.map`.

The fight follows the rules in `docs/combat-rules.md` (ADR 0004): hits, shield loss, crew loss, ship system damage, repair, derelict units, and destruction. Combat values come from the install's object definitions. The sandbox draws each shot with the sprite its ordnance names and plays the weapon and explosion sounds. A readout of the selected units shows shields, crew, alert stance, and the hit points of the five ship systems.

The sandbox covers beam weapons and torpedo launchers. Special weapons and boarding are not covered.

## Combat repair: explosions, sprite nodes, and combat sound

A destroyed unit in the map sandbox shows its explosion. The explosion model holds no meshes. Its look comes from sprite nodes: sprites that the install's sprite tables attach to model nodes by name, through `@sprite_node` lines. The engine draws sprite nodes on every model it builds, so ship lights and the explosion's fireball appear in the sandbox and in the asset browser's model preview. The rocks of asteroid fields draw their sprite nodes too, and the field's draw box grows to hold them.
A sprite node has a size, a colour, and a sprite with its own flipbook and blend. Its node animation switches it on and off or changes its colour. On a model the node animations loop, and an explosion plays them once from the moment of destruction.

Fire and explosion sounds share one falloff, and from the camera's opening distance a combat sound stays audible. The install holds neither the game's explosion timing nor its sound falloff, so both are stand-ins.

## Run log

Every run of the engine writes timestamped, level-tagged entries to Godot's own log, `godot.log`, and to
standard output. An entry is one line: the local time, the level (`INFO`, `WARN`, or `ERROR`), the area
of the engine that wrote it, and the text. The log of the latest run sits in Godot's user-data folder
under `app_userdata/Open Armada/logs/`; Godot keeps the logs of earlier runs as dated copies.

Each run starts with an entry naming the mode, the install, and the arguments, and a run that quits
normally ends with the counts of its `WARN` and `ERROR` entries. A crash writes no run end, and Godot's
backtrace stays in the log. After a run, its `WARN` and `ERROR` entries list every problem the run
reported. A repeated fault is logged at its first occurrence and counted once before the run ends, and a
failed texture is logged once per run.

The asset check writes its whole report as log entries. Each line keeps its marker word at the start of
its text, and the exit codes keep their rules, so a script that searches for a marker or reads the exit
code keeps working.

## Selection display

The map sandbox shows the game's own shield bar above each selected unit and a crew dot at its lower right corner. The unit under the cursor shows its shield bar too. The bar shades from green to red as the shields fall, and the dot turns yellow and then red as the crew falls. The rules come from the game's program and are described in `docs/selection-display.md`.

## Built-in map reference

A new page, [Built-in maps](Built-in+maps.-), describes all 49 maps in the `bzn` folder of a Star Trek: Armada 1.2 install: their group, teams, and starting units. It names the maps where two teams start with warships, which suit a combat test in the sandbox. The glossary also defines the term warship.

## Combat targeting

Weapons now fire by hardpoint range. A weapon fires one shot per reload, from the nearest hardpoint that is within the weapon's own range of the target's center. A weapon with no hardpoint in range stays silent and ready. A shot starts its flight at that hardpoint.

A unit with an attack order keeps moving toward its target until a weapon hardpoint is in range, so a target with a large radius is no longer out of reach. A unit on red alert picks its target again every tick and no longer receives an automatic attack order. Ship systems hold a live hit percent, and a system destroyed on a derelict unit adds its percent to the critical share. The rules are in `docs/combat-rules.md`.

Known gap: a unit that is not closing can keep a target that no hardpoint can reach. It is tracked in issue 101.

## Play runs

The map sandbox runs a play script under Godot's Movie Maker with `--play`. The script selects, orders, presses keys, moves the camera, takes named screenshots, writes state dumps, and checks unit state. A WAV level tool reports the peak and RMS level of the recorded audio. `play/destroy.play` is a checked-in example.

## Sandbox layouts

The map sandbox opens a layout with `--layout <file>`: a JSONC file that places objects with their class, team, position, and optional facing and label, plus an optional background, team colors, and ambient light. A relative layout path resolves against the directory the command is started in. A layout that cannot be read, or that gives a key twice in one object, is one problem naming the full path of the file and the line or JSON path. `layouts/two-ships.jsonc` is a checked-in example of two hostile destroyers.

## fix/red-alert-idle

An idle unit at red alert follows the game's idle path. It closes on its pick only while it is within 300
units of its tether point, and otherwise returns to that point. A move order, a stop, the end of an attack
order, and a hit in the last second on the unit or a teammate nearby set the tether point. No team in the
map sandbox is an AI team, so no unit walks toward a unit that hit it. The combat rules state that a unit
which does not close on its pick can hold a large target that none of its weapons reach, as the game does.
The tether edge has no margin. A hit that destroys a teammate counts for no one. The rules mark both as
stand-ins.

## Map summary

The engine summarizes what a map holds. The summary gives the map's group, its start positions, the teams that hold a warship, and whether combat is possible at start. It also lists the neutral and monster units and the objects of each team with their classes. A class whose definition cannot be read is listed as unresolved and is never counted as a non-warship.

The asset browser's map preview shows the summary in its legend. The headless run `godot-mono --headless --path . -- --maps --game <install>` writes the summary of every map of an install to the log, one entry per map. A map in a format the reader does not read gives a warning, and a map that fails to load gives an error; the run goes on. Use it to pick a map for a sandbox test on any install. On the stock 1.2 install, its output agrees with the "Built-in maps" page.

## Asset browser log wiring

Unit tests cover every log entry of the asset browser, and each entry keeps its text, level, and area. Each
category and each asset shown is one `INFO` entry, and the asset's entry comes before any entry its
preview causes. At start, with or without `--model`, only the category and the asset actually shown are
logged, and the category shown is listed once. A preview that fails is one `ERROR` entry with the asset and the reason, and the pane says why; the next
selection previews normally. A preview whose view the browser cannot show counts as a failed preview. A category with no preview is one `WARN` entry each time it is shown.

Each note of a shown asset is one `WARN` entry `<asset>: <note>`, written each time the asset is shown.
The notes in the log and the notes on screen are the same list for every preview. A texture failure that
the model preview shows is logged once per run by the texture log, and not again as a note.

An interface configuration reports a sprite table that fails to load. The table is one `ERROR` entry per
run that names the table and the reason. A later, different configuration that needs the same table adds
an `INFO` entry that points back to the first one. The preview lists the failed tables on screen and still
lays out every element.

## Play runs on small, focused layouts

- A play run opens a layout with `--layout <file>` in place of `--map <map>`.
- A layout object can start damaged: `crew` and `shields` as fractions of its class's maximum, and `destroyedSystems`.
- The checked-in destroy play script runs on its own layout, `layouts/destroy.jsonc`, with no camera steps.
- The verification guidance tells agents to verify sandbox lines on the smallest layout that shows them.

## Combat damage fidelity

In the map sandbox, a fight shows the damage it does. A hit on a unit with its shields up flashes a shield
effect around the unit, and a unit with a destroyed shield generator shows a shield-down overlay. A critical hit
makes a unit a dying unit: it coasts, shows small explosions on itself for a few seconds, and then explodes
and leaves the map. A ship without thrust coasts on its last velocity and turn rate. A ship model shows
damage nodes as the crew falls and as ship systems are destroyed, and a damage node can spray venting plasma
or steam. A play script checks `dying`, and the state dump has the fields `coasting`, `dying`, `shieldDown`,
and `damage`. A layout can start a unit damaged, and new layouts and play scripts show each effect. The
rules are in [Combat rules](Combat-rules), and the play run steps are in [Play runs](Play-runs).

## Ships fly by the game's flight model

Ships in the map sandbox fly by the physics recovered from `Armada.exe` instead of a simple kinematic model. They accelerate against drag, bank into turns, and show pitch, yaw, and roll. Move orders follow the game's path planner around asteroid fields, belts, nebulae, black holes, and starbases. Nebulae slow a ship by their kind. Obstacle avoidance steers around ships, stations, and planets when the install turns it on. Attacking ships fly the game's attack state and dogfight. Ships of the Borg fly by their own branch. The play state dump gains `pitch=`, `yaw=`, and `roll=`. ADR 0011 supersedes ADR 0003, ADR 0008, and ADR 0009.

## fix/sound-falloff

Combat sounds in the map sandbox and in play runs play at the game's fade. The fade comes from the
install's `audio.odf`: full level within the minimum distance, quieter beyond it, and silent beyond the
maximum distance. A playing sound follows the camera and its ship. A sound that starts beyond its maximum
distance is never heard. In the stock install, a station's fireball at the camera's opening distance
plays about 13 dB louder than before.

## Ship and station capture

In the map sandbox, selected units can beam crew onto another ship or station. Press the transport key
(T) and click the target. A boarding party fights the target's crew by the rule recovered from
`Armada.exe`. A hostile ship or station whose crew is overwhelmed joins the boarding team, takes its race
and team color, and is attacked by its former teammates. A transport onto an own or allied unit moves crew
to it. The sandbox shows the transport effect and plays its sounds. Play scripts order a transport with the
`transport` step and check a unit's team with `expect`. The rules are in [Combat rules](Combat-rules).

## Borg assimilation

In the map sandbox, a Borg unit can run its special weapons. A selected Borg cube turns on its Holding Beam
(F4, then a click on an enemy ship in range): the beam freezes the target in place and sends boarding parties
through its shields. When the parties outnumber the crew, the ship joins the cube's team and becomes Borg, with
the `borg` overlay. A Borg Assimilator's Auto-Assimilator (F3) drains an enemy ship's crew into its own instead,
without capturing it, and the crew it cannot hold goes into the team's crew pool. Starbases fill that pool over
time. Each unit has special energy that the weapons spend. Each running weapon shows its beam model and plays its
fire sound. Play scripts order a weapon with the `special` step and read the energy, the pool, and the race with
`expect`. The rules are in [Combat rules](Combat-rules).

## Special weapons left out and reported

The map sandbox reads a weapon with `special = 1` as a special weapon whatever its class label. It runs two, the Borg
Holding Beam and Auto-Assimilator. Every other special weapon, such as the Vor'cha's poleron, is left out of its unit's
weapons and reported once in the run log, naming the weapon and the units that carry it. The unit fights with its other
weapons. The roadmap adds the parallel track M3b, which builds the other special weapons one family at a time from the
[M3b scope](https://github.com/Bomret/open-armada/blob/main/docs/milestones/m3b-special-weapons.md). The rules are in
[Combat rules](Combat-rules).

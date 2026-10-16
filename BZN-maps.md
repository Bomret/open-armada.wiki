# BZN maps

A map of Star Trek: Armada is three to four files in the `bzn` folder, all with the same base name:

| File | Holds |
|---|---|
| `name.bzn` | The map itself: bounds, every object, the teams, the mission, and named paths. Present for all 49 maps of the v1.2 install. |
| `name.mdf` | The start positions of the players. Present for the 28 multiplayer maps only. |
| `name.bmp` | The overview picture shown in the game's menus. Present for the same 28 maps. |

In addition, the six files of the `3D_Paths` folder hold scripted camera paths. They belong to no single map.

Everything here was read from the game's program and checked against all 49 maps of the v1.2 install. A field marked **unknown** is read and kept by the engine, but its meaning has not been proven. A field marked **derived** is inferred from the data and fits all of it.

## Coordinates

- The ground is the X/Z plane. Y is up.
- X and Z start at 0 and run to the map's maximum. Y runs from -28.5 to 105.5 in every map. Most objects sit at Y = 38.5.
- Seen from above with +Y toward the viewer, +X points right and +Z points up the page. This is a left-handed system. Godot is right-handed, so a 3D consumer negates Z when it places a map position, exactly as `SodBuilder.ToGodot` does for models; north is then -Z in Godot. No map code builds 3D positions yet. The map preview draws from above with `MapBounds.ToImage`, which keeps +X right and maximum Z at the top.
- Units are game world units. Their relation to the units inside SOD models is unknown.

## The `.bzn` file

A `.bzn` file has a short text preamble followed by binary values.

### Text preamble

The text has CRLF line endings.

| Line | Meaning |
|---|---|
| `version [1] =` then a number | The file version. The shipped maps use 2051 (47 maps), 2050 (`fulltech`) and 2052 (`2deadzone`). The engine reads these three. |
| `saveGameDesc = ` then 256 hex digits | 128 bytes holding the map's display name ("Blue Passages") as text ending in a zero byte, then zero bytes. |
| `binarySave [1] =` then `true` | From the next byte on, everything is binary. A text-only map (`false`) is not read by the engine. |

### Binary values

Every value after the preamble is one token:

| Offset | Size | Field |
|---|---|---|
| 0 | 1 | Type code (table below). |
| 1 | 3 | Not read by the game. These bytes are leftover memory from the writer and differ between files. |
| 4 | 4 | Payload size in bytes, little-endian. |
| 8 | size | The payload. |

| Type | Content |
|---|---|
| 0 | Raw bytes |
| 1 | Boolean, one byte |
| 2 | Text of a fixed size, ended by a zero byte. The bytes after the zero are leftover memory. Western European (Windows-1252) text. |
| 3 | 16-bit integer |
| 4 | 32-bit integer |
| 5 | 32-bit float |
| 6 | 64-bit float |
| 7 | An 8-character definition name, zero-padded, without the `.odf` extension |
| 8 | An object address, used as an identifier when one record points at another |
| 9 | One or more 3D vectors (3 floats each) |
| 10 | One or more 2D vectors |
| 11 | A transform (12 floats, below) |

A parser can walk the whole file by these headers without knowing what the values mean. In all 49 maps the walk ends exactly at the end of the file. The engine reports a type code above 11 together with its file offset, and reports a file that stops inside a token.

### Sections in file order

**1. Mission header.**

| Token | Field |
|---|---|
| text, 16 | `msn_filename`, e.g. `jmult1.bzn`. Not always the file's own name. |
| boolean | `missionSave`. True in all 49 maps. A false value marks a save game; the engine does not read those. |
| text, 100 | `TerrainName`. It equals the map's own `.bzn` name in the maps examined. Its use is **unknown**. |

**2. Map bounds.** Six floats in this order: `minX, maxX, minY, maxY, minZ, maxZ`. Then a boolean, "rescale". In all 49 maps it is false. If it were true, six more floats would follow and the game would remap every X and Z position onto the new bounds; the engine does not read such a map. `minX`, `minZ` are 0 and `minY` is -28.5 and `maxY` is 105.5 in every shipped map. `maxX` by `maxZ` is 6400 by 6400 in 42 maps. The others are 8400 by 2400, 12800 by 3200, 7400 square, 8000 square, 10000 square, 7200 by 9600 and 4400 square.

**3. Environment.** Three floats: ambient light red, green, blue (0 to 0.49 in the shipped maps; 37 maps have all three 0). Then a text of 100: the background model (`BackgroundArt`, a `.sod` name such as `mbgstars.sod`, letter case varies).

**4. Tech tree and race.** Two texts of 128: `techTreeFilename` (e.g. `tech1.tt`) and `raceName` (`federation`, `klingon`, `romulan` or `borg`).

**5. Objects.** A 32-bit integer with the object count, then that many records. Each record is a 7-value header, a class-specific prefix, and a 20-value tail.

*Header* (always these seven tokens, in this order):

| Token | Field |
|---|---|
| type 7 | Class: the name of the object's definition (`.odf`), e.g. `fbattle`, `mwrmhole`. The definition selects what kind of object this is. |
| 32-bit integer | Entity handle, e.g. `0x800080EA`. Bit 31 is "in use", bits 0 to 14 are a slot number, bits 15 to 30 a generation count (derived). |
| vector | Position. Always equal to the translation in the transform. |
| 32-bit integer | Team, 0 to 8. Team 0 holds neutral and terrain objects. |
| text, 40 | Label, e.g. `mwrmhole238`. |
| type 8 | The object's own address, the identifier other records refer to. |
| transform | Position and orientation: 12 floats. Floats 0 to 2 are the object's right axis, 3 to 5 its up axis, 6 to 8 its front axis, all in world coordinates. Floats 9 to 11 are the position. Row-vector convention (`world = local * rotation + position`). All 9,666 rotated objects have a proper rotation. Which axis is the nose of the SOD model is **unknown**. |

*Class prefix.* Between the header and the tail, some classes store their own values. The length depends on the class and, for two classes, on data in the definition, so the file alone does not say how long the prefix is. The engine finds the tail by its fixed shape (below) and keeps the prefix tokens unread. The search covers at most 64 tokens and stops at a token run shaped like the next object's header. A record with no tail within that range is reported as an unrecognized class record, with the record's file offset.

| Class kind (examples) | Prefix |
|---|---|
| Terrain, nebulae, black holes, area effects (`mnebula*`, `mblkhole`, `mdmoon*`, `mwreck`) | none |
| Planets and background objects (`dlight`, `Momega`, most `M*` planets) | none, or 3 floats (1, 1, 1 for `dlight`). Whether they are present depends on a flag in the definition. Meaning **unknown**. |
| Wormholes (`mwrmhole`) | One object address: the other wormhole of the pair. It equals that wormhole's own address. |
| Asteroid fields (`mafield`) | A boolean "has path". If true: a vector, three floats (**unknown**), an integer length, and a text of that length naming a path in section 8 of the same file (`path_3`, `RotatingBelt`, ...). |
| Construction objects (`mconstph`) | An 8-character definition name: the unit under construction. |
| Ships and turrets | Two floats (**unknown**; the second is clamped to at most the first, so "current out of maximum"; hull is plausible but unproven) and an integer index into the definition's list of ship names. |
| Shipyards, starbases (`*base`, `*yard*`) | An 8-character definition name (type 7; empty in maps), a float (**unknown**), a boolean (**unknown**), then the ship prefix. |
| Mining stations | An integer (**unknown**), then the shipyard prefix. |
| Construction ships | A transform, a discarded 8-character name, then the shipyard prefix. |
| Research stations | 4 or 5 object addresses (the research pods, number from the definition), then the shipyard prefix. |

*Tail.* The last 20 tokens of every record are the same for all classes. They are found by this exact shape: vector, float, float, vector, vector, vector, text 32, boolean, integer, integer, boolean, six floats, boolean, integer, text 64.

| # | Token | Field |
|---|---|---|
| 0 | vector | World-space centre. Equals the position plus a small offset that depends on the model (derived). |
| 1 to 5 | float, float, vector, vector, vector | A physics block. Values seen: 0, 1e30 and zero vectors. It resembles mass, inverse mass, velocity, angular velocity and acceleration. Names **unknown**. |
| 6 | text 32 | Display name, e.g. "Wormhole", "Bird of Prey". The game reads and discards it. |
| 7 | boolean | **Unknown**. |
| 8, 9 | integer, integer | **Unknown**. The game sets both to 0 after reading them. |
| 10 | boolean | **Unknown**. |
| 11 | float | Shield ratio. Values above 1 are clamped by the game. |
| 12 | float | **Unknown**. |
| 13 | float | Shield maximum (derived). The game sets current shield = this value times the ratio. |
| 14 to 16 | float x3 | **Unknown**. |
| 17 | boolean | **Unknown**. |
| 18 | integer | A second team value. Equals the header team in 17,578 of 17,595 objects. The 17 exceptions are team-0 suns and background objects with a value of 1 or 7. **Unknown**. |
| 19 | text 64 | Race name. Empty for neutral objects. |

Over all 17,595 objects of the 49 maps: every position and orientation is a finite number and every team is 0 to 8. 277 objects (1.6 percent) lie outside the map's X/Z bounds. Of these, 262 are within 500 units of the edge (ships staged at the border, nebula and asteroid edges). 15 are background bodies up to about 16,000 units away (`Bcolect*`, `Mearth`, `MRomulus`, `MRemus`, `Msun1`). The engine reports each as a note.

**6. Teams.** Always 9 records (teams 0 to 8), 7 values each:

| Token | Field |
|---|---|
| float, float | **Unknown** (values 0 or 3500). |
| integer | **Unknown** (999999 or 1000000). |
| float, float | **Unknown** (0 to 400, and 0 or 4000). |
| integer, integer | Primary and secondary team color: indices into the game's 16-entry color table. |

**7. Mission.**

| Token | Field |
|---|---|
| text, 40 | Mission class, `EmptyMission` or `Inst4XMission`. |
| type 8 | The mission's address. |
| text, 64 | Action script file (`Borg1S.dsl`). Empty in multiplayer maps. |
| text, 64 | Rules file (`Borg1R.drl`). |
| bytes, 64 | Display name ("Hostile Borders") ended by a zero byte. |

**8. Areas of interest.** An integer count, 0 in every shipped map. Each record would be an address, an integer, two booleans and two integers. Their meaning is **unknown**; the engine keeps them raw.

**9. Paths.** An integer count, then per path:

| Token | Field |
|---|---|
| bytes, 4 | The path's address. |
| integer | Name length. |
| text of that length | Name, without a zero byte. Present only when the length is above 0. |
| integer | Point count n. |
| n vectors | The points (one token of 12 times n bytes). |
| bytes, 4 | **Unknown**. |
| float | **Unknown**. 0.01 in every shipped map. |

Multiplayer maps have one `Camera_N` path per start location (one or two points, Y = 38.5). Campaign maps have scripted paths (`ENDER`, `CAMERA1`, `FLYBY`, ...). Asteroid fields name paths of this section. The file ends after the last path.

## The `.mdf` file

Text with CRLF line endings:

```
StartLocations = 4
Start1 = 53 61
Start2 = 63 61
```

`StartLocations` is the number of players. The game accepts 2 to 8 and replaces any other value with 8. Each `StartK` holds two whole numbers from 0 to 117. The game replaces a start outside that range with a built-in default. The engine treats a missing start, an out-of-range number, a line given twice or an unknown line as an error in the map.

The numbers are cells of a 118 by 118 grid stretched over the whole map on both axes (derived; it fits all 99 start locations of the 28 multiplayer maps with an error under one cell, and the grid of 128 does not):

```
x = minX + cellX / 117 * (maxX - minX)
z = minZ + (1 - cellY / 117) * (maxZ - minZ)
```

Cell row 0 is the top (maximum Z). The code that turns a start into a world position was not found in the game program. That start K belongs to team K is derived, not proven.

## The overview `.bmp`

An uncompressed 24-bit bitmap of 128 by 128 pixels, stored bottom-up like any BMP. The map is drawn uniformly scaled so its longer side fills the picture and the shorter side is centered, with black bars (derived, tested on 3,881 asteroid fields at a 97 percent match):

```
column   = (x - minX + (longest - width)  / 2) / longest * 128
row      = 128 - (z - minZ + (longest - depth) / 2) / longest * 128
```

where `width = maxX - minX`, `depth = maxZ - minZ`, `longest = max(width, depth)`. Image right is +X and the top of the image is maximum Z.

## The `3D_Paths` files

Text: a point count, then one `x y z` line per point. The six shipped files (`Defpath1`, `f5ap1`, `f5ap2`, `f5ap3`, `p2`, `p3`) match this. The game's editor writes the points relative to the first point. Which code uses these paths, and where in the world they are anchored, is **unknown**. The asteroid-field paths of a map come from its `.bzn`, not from these files. The engine reports a file whose count does not match its points or whose value is not a finite number, and the error names the file.

## Still unknown

`TerrainName`; the unknown floats and booleans of ship, shipyard and mining station prefixes; the object tail fields marked unknown; the first six values of a team record; the areas of interest; the last two path values; how the game turns a start cell into a position; what uses the `3D_Paths` files; the definition flag that decides whether a planet has 3 extra floats; the source of the research station pod count. Text-only maps and save games (`missionSave` false) carry more fields that were read only far enough to confirm they do not occur in the shipped maps.

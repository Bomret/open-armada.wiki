The rules by which the game turns weapon fire into hits, shield loss, crew loss, system damage, and
destruction (ADR 0004). They cover beam weapons (`classLabel` `cannon`), torpedo launchers (`launcher`),
shields, ship systems, crew, derelicts, and repair. Special weapons and the crew pool are covered below. Transport and boarding are not covered.

The rules were recovered from `Armada.exe` of the 1.2 install (SHA-256
`c5f32464c6b4322469d79ba19d33f26fde67b5c06ca2ee24a071cd67a52a88b5`) and are restated here in our own
words (INV-0001). Each rule gives the address it was read at as evidence. A rule marked **inferred** is an
interpretation that the program does not label itself. A rule marked **stand-in** is the engine's own,
used where the game's rule is not known (INV-0003).

Key names are object definition keys unless they are in capitals, which are game constants from
`RTS_CFG.h`.

## Values that depend on the target

`hitChance`, `damageBase`, `damageVariance`, `damageThreshold`, `shieldCrewModifier`, and
`hullCrewModifier` each hold a default value and an optional list of overrides, one per target class:

```
damageBase = 30
	"zmama.odf" 2
```

The value for a shot is the override named by the target's definition name, else the default. The
match is case-sensitive (0x4ffd70). That the name includes the `.odf` suffix is **inferred**.

## Alert stance

Every unit has one of three alert stances: red, yellow, or green (0x426e0b). A unit starts at red; a
definition that sets `defaultGreenAlert = 1` starts at green (0x425bcf, 0x4266bd).

- **Red:** the unit picks targets by itself. An idle unit (one without an order from the player; the engine
  counts a unit with a move order as not idle until it arrives, **stand-in**) runs target selection again
  every tick and hands the pick to its weapons (0x42a170 calls 0x42ff80). The pick is no order: the unit keeps
  it while it stays valid and within the search radius, and takes the nearest valid hostile otherwise. A
  derelict is no valid target (0x42faa0), so a pick that turns derelict is dropped on the next tick. A unit
  that can attack (`canAttack`) stays near its **tether point**. While its center is within 300 units of that
  point (in 3D, the square of the distance at most 90000, 0x42a3a9, the constant at 0x5ca7ac), it fights the
  dogfight at its pick (0x42a170 calls the attack maneuver 0x42c400, see Attack order): it drives straight at the
  pick until the pick lies within the range, then stops and faces it. The game tests no stance on this path, so
  that red alone closes is a **stand-in**. Farther away,
  or with no pick, it moves back to the point and stops there (0x42a3e4, 0x42a3f4), keeping its pick, so its
  weapons fire at it whenever one reaches. The edge has no margin: a unit closing on a pick near 300 units turns
  back to the point as soon as it crosses the edge and closes again once back inside (**stand-in**). A move order sets the tether point to the destination (0x42704e), so
  a ship stays where it was sent; an order without a position, such as a stop, sets it to where the unit stands
  (0x46eac0). The point starts at the unit's placed position (**stand-in**; the game's point at creation was
  not found). When a player's attack order ends with its target destroyed, the point becomes where the unit
  stands then (**stand-in**). A move gives no height: the order's goal lies at the middle of the combat band, and the
  point takes that height (**stand-in**), so a move that ends short of its goal returns the ship to the band's middle. The
  engine stops the closing and the return when the stance leaves red (**stand-in**). A player's attack order
  keeps a derelict target.

  A recent hit moves the tether point. When a shot landed less than one second ago (0x46e640 compares the
  time since the hit, recorded by 0x46e340, against 1.0; strictly less) on the idle unit itself or on a unit
  of its own team within 400 units of it on X and on Z (0x42a000; whether the edge counts is a **stand-in**),
  the idle path posts an order without a position (0x42a370), which sets the tether point to where the unit
  stands (0x46eac0; that this order takes that path is **inferred**). So a ship under fire beyond its tether
  keeps closing. Only a landed shot counts as a hit (**stand-in**). A hit that dooms the teammate it lands
  on counts like any other while that dying unit is still in the world (**stand-in**; whether the game
  counts it is not known). What else this order (command type 5)
  does, and the check at 0x42a370 that can skip it, are not traced.

  The game's idle path branches on whether the unit's team is an **AI team**: a per-team flag (`FUN_00472100`
  reads it from the team's record; the getter is `IsAITeam`, 0x436840) that something outside the program
  sets. Only an AI team's idle unit walks toward the position of a unit that hit it less than a second ago
  (0x42a298) or takes the attack path behind the unit definition's flag at +0x237 (0x42a24c). No team in the
  map sandbox is an AI team, because the player orders the units of every team, so neither is built.
- **Yellow:** the unit picks targets by itself and fires at them, and never moves on its own. The game
  makes one more validity check on yellow candidates whose meaning is unknown; the engine skips it
  (**stand-in**).
- **Green:** the unit picks no target by itself. It fires only at a target an attack order gives it
  (0x42ffac).

The install binds the stances to keys in `Input.map` (`green`, `yellow`, `red`).

## Target selection

A unit with no weapons picks no target. Otherwise, at red or yellow (0x42ff80):

1. The search radius is the longest range of the unit's non-special weapons, less 25. A special weapon that reaches
   farther does not widen it.
2. Distances are measured surface to surface: the distance between the centers less the radii of both
   units.
3. The current target is kept while it stays valid and within the radius.
4. Otherwise the nearest valid target within the radius is taken.

A target is valid when it is a hostile unit, not being destroyed (a dying unit is being destroyed), and not
derelict (0x42faa0). The game
also requires that the target is visible to the unit's team; every unit is visible until fog of war
exists (**stand-in**).

Selection makes no test of whether any weapon can reach the target: the validity check and the search
(0x42faa0, 0x4300a0) test no hardpoint, arc, or line of fire, and the distances are surface to surface
(0x430017, 0x4301d4; the 25 at 0x42ffd1). A weapon, however, fires only from a hardpoint within its range of
the target's center (see Firing), and nothing drops a pick the unit cannot hit (searched, not found). So a
unit that does not close on its pick, such as a yellow ship or a station, can hold a target with a large
radius whose center no hardpoint reaches, and fire nothing at it for as long as the target stays within the
radius. The game behaves the same way (**inferred** from the program's code; not observed in a running game).

## Attack order

An attack order names one target unit. The player's attack is the game's state 5 (0x428e90). The AI's attack is
state 7 (0x4294e0), which adds a retreat check and is not built, because no team of the sandbox is an AI team.

Each tick of state 5:

1. The weapons' target is the ordered unit when it is hostile and its surface distance is under the unit's range,
   the longest `range` of its non-special weapons. Otherwise it is the nearest valid pick (target selection above).
2. The gap is the distance between the ship's center and the target's center, less the ship's radius and half the
   target's radius, or less none of the target's radius when a non-special weapon has `targetLocation = 1`.
3. While the gap exceeds the range less 50, the ship moves by path toward the target (the planner a move order uses). The game replans for a target farther than 400 and builds the path again once the target has moved
   more than 300 from the path's goal; nearer, the move runs straight at the target. A target that no path leads to
   gives the ship the stop order, so the attack ends and the ship holds with no order. The engine models no warp
   (**stand-in**).
4. Within that gap a ship without a target-location weapon fights the dogfight at the weapons' target. A ship with a
   target-location weapon turns in place toward the ordered unit.

**The dogfight** (the attack maneuver 0x42c400, which calls 0x42c9d0). In stock play every attack maneuver takes it.
With `d` the vector from the ship's origin to the target's origin and R the range:

- The aim is `d` times (|d| minus R) while |d| exceeds R, and 0 within. Its vertical part is zeroed while the ship
  is above `SHIP_COMBAT_CEILING` and the aim rises, or below `SHIP_COMBAT_FLOOR` and the aim sinks.
- Beyond R the ship flies at full impulse toward the target and pitches to its elevation. Within R the throttle is
  0.001 and the pitch target is level.
- A yaw servo toward the target's bearing follows the steering and wins, so within R the ship stops and faces the
  target. No lead point, circling, break-off, or pass exists.
- A Borg ship has a velocity command only and does not turn to face the target (**inferred**).

- The weapons fire at the ordered target only while it is within the longest weapon range. Until then
  they fire at the nearest valid target in range, as target selection picks it (0x42fd6f).
- The game ends the order when the ordered unit is lost only for a ship with a target-location weapon. A ship without
  one continues the fight at its own pick and ends the order when none is left. **Stand-in**: the engine ends the
  order at once, and the unit becomes idle, when the target is destroyed or dying, for every ship. A derelict target
  keeps the order, so an attack order can finish off a derelict. A player's attack order on a dying unit is refused.
- A unit without weapons does not accept the order.

## Firing

A weapon fires when its reload delay has passed and its unit holds a target (0x509bd0). No order is needed
beyond the target the unit holds. Each reload gives one shot, from one hardpoint of the weapon's
`weaponHardpointsN` key, never one shot from each.

The same routine fires a special weapon (see Special weapons) only while the weapon's switch is on and its unit's
special energy is at least the shot's cost, the ordnance's `specialEnergyCost`. Each shot spends that cost from the
unit's special energy (0x509bd0).

The weapon fires only when one of its hardpoints is within the weapon's own `range` of the target's center
(0x50a520, 0x50a290). The distance runs from the hardpoint to the target's center, not surface to surface,
so a target that unit selection picked can still be out of every weapon's reach. The shot leaves from the
nearest hardpoint in range, and a torpedo or pulse starts its flight at that hardpoint's world position. The
first listed hardpoint wins a tie (**inferred**: the tie order follows the
key's list order). Each weapon of a unit is judged by its own `range`, so a short-range weapon stays silent
while a longer one fires. A weapon with no hardpoint in range fires nothing, makes no sound, and stays ready,
so it fires on the first tick a hardpoint comes in range. A weapon whose `weaponHardpointsN` key names no
hardpoint is reported and left out, so it does not count as a weapon of its unit.

The game can also restrict a weapon's fire to an arc (`restrictFireArc`, 0x50a170). The arc is not built:
every weapon fires in any direction (**stand-in**).

After each shot the reload delay is `shotDelay`, multiplied by a crew factor when the weapon sets
`crewAffectsWeaponDelay` (0x506452, 0x50b690). With the crew ratio as current crew over `maximumCrew`,
the factor is the race's `weaponRed` at or below its `crewRedStatus`, the race's `weaponYellow` at or
below its `crewYellowStatus`, and 1 otherwise.

A positive reload delay is at least 1 ms. This bound is a **stand-in**: the game's own lower bound is not known.

The sandbox raises a `shotDelay` below 1 ms to 1 ms. It reports a gap naming the weapon and its unit. The reload delay after the crew factor is floored the same way. A weapon therefore fires at a steady rate of at most 20 rounds per 0.02 s tick.

The sandbox also caps a weapon at 20 rounds per tick. This cap is a **stand-in** for the same reason. A ready weapon with a delay below a tick fires at most 20 rounds on its first tick. A delay of 0 or below fires one round per tick.

## To-hit

The to-hit roll happens when the weapon fires (0x50a3b0):

- The shot always hits a target whose engines are destroyed or that is derelict.
- Otherwise the chance is `hitChance`, plus `warpToHitModifier` when the firing unit is at warp, plus
  `toHitWarpModifier` when the target is at warp, plus `stopToHitModifier` when the firing unit is
  stopped, plus `toHitStopModifier` when the target is stopped. The slow modifiers are not used.
- The shot hits when a uniform random number from 0 to 1 is at most the chance.

A missed shot is aimed by the miss path (0x50aab0), which leads the target and offsets the aim by the target's
radius; 0x50a7c0 is the aim of a shot that hits. The missed shot hits nothing. The sandbox aims a miss beside
the target without the lead (**stand-in**).

## Shots

The ordnance definition's `classLabel` decides how a shot travels.

- **Beam** (`phaser`): the beam runs from the hardpoint to the target for `lifeSpan` seconds and deals its
  damage once, when that time ends (0x4eb47e). It deals no damage when the firing unit is gone or dying
  (0x4ee5f0, 0x4eb170; see Dying units) or the
  target is more than twice the weapon's `range` away before then (0x4eb2e5). `shotSpeed` plays no part.
- **Torpedo** (`photontorpedo`, `plasmacannon`): the torpedo flies at `shotSpeed`, turning toward its
  target by `omegaTurn` and `seekTime`, and hits on contact with its target, or with the target's shield
  bubble while the shields are up (0x4ed46b). It deals no damage when `lifeSpan` ends first (0x4ed174),
  so a fast target can outrun it.
- **Poleron torpedo** (`polerontorpedo`) is the ordnance of a special weapon, which the sandbox does not fire until
  its family is built (see Special weapons). A shot of that class flies as a torpedo (**stand-in**).
- **Pulse phaser** (`pphaser`) flies straight at `shotSpeed` and hits on contact (**stand-in**).

A flying shot touches a unit whose model has no meshes (radius 0) within 5 world units of its center, so
such a unit can be hit (**stand-in**; the game's collision radius is not known).

## Damage

A shot that lands deals `damageBase` plus a random part of up to `damageVariance` either way (0x4e7158).
A roll below zero deals no damage (**stand-in**; the game's handling is not known).

### Hit location

The hit location is rolled first (0x464dd0). A random whole number from 0 to 99 is reduced by the current
hit percent of engines, life support, weapons, shield generator, sensors, and hull, in that order. The
location whose percent takes the number below zero is hit. When none does, the hit is a critical hit.
The percents are the definition's `enginesHitPercent` and its siblings and `hullHitPercent`;
`criticalHitPercent` is not used.

The roll reads a live percent per system and never a working flag. When a system is destroyed, its whole
live percent, its own and the shares it took before, is shared evenly among the systems still working
(0x467620), or goes to the critical share when none works (0x467b70). On a derelict unit no system counts
as working (0x466ca0), so a system destroyed there sends its live percent to the critical share, and the
systems that are still intact keep theirs. A system destroyed before the unit went derelict keeps its
shares with the systems that took them until those are destroyed. A repaired system takes its own percent
back (0x467600). The other working systems give it up in proportion to their excess over their own
percents, and what their excess does not cover comes out of the critical share, so repairing every
destroyed system of a unit that is not derelict returns every system to its own percent (**stand-in**:
the addresses do not show which systems give it up).

### Applying a hit

For a hit on a unit (0x465100):

1. The shield part is the damage times `SHIELD_DAMAGE_PROTECTION`; the rest is the systems part.
2. While the shields are above zero:
   - When the shield part exceeds `damageThreshold`, the crew loses the smaller of the excess and 1,
     plus the crew times `shieldCrewModifier` times the excess, in percent.
   - The shields lose the shield part. Damage that takes the shields below zero is added to the systems
     part.
3. When the shields are at zero, the whole damage is the systems part.
4. The systems part collects in a running total, and only whole points pass on.
5. By location:
   - A **system** loses one hit point per whole point.
   - The **hull** costs crew: the smaller of the systems part and 1, plus the crew times
     `hullCrewModifier` times the systems part, in percent.
   - A **critical hit** of at least one whole point makes the unit a dying unit (see Dying units).
6. When the shields reach zero, they go down for `shieldDelay` seconds (0x465719).

## Shields

The shield maximum is the definition's `maxHealth`; a unit has no hull hit points (0x46d9ef). A unit
starts with full shields.

While the shield generator works and the unit is not derelict, the shields regain `shieldRate` per second
up to the maximum (0x466b00). After the shields went down, they regain nothing until `shieldDelay` has
passed. A hit that leaves the shields above zero does not restart that delay. A destroyed shield
generator stops the regain and leaves the current shields as they are.

### Shield hit effect

A landed hit of a torpedo or pulse spawns a shield hit effect when the target's shield fraction before the
hit is above 0 and the ordnance does not set `ignoreShield`. The game reads the gate before it applies the
damage (0x4ec22a/0x4ec288, 0x4ec9f0/0x4eca4b, 0x4ed3da/0x4ed440). A hit on a unit with its shields at 0
raises none, and one hit raises one effect.

- **Geometry and duration.** The geometry is the ordnance's `shieldGeometryName`, `xshldx01` when the key is
  missing (0x4ea4e4, 0x516b80). It lasts the ordnance's `shieldDuration` seconds, 0.8 when the key is
  missing (0x4ea521, 0x4ea15a).
- **Placement.** The effect sits at the ship's center, scaled to the shield ellipsoid and turned so one axis
  points at the contact point on the ellipsoid (0x4ee860, 0x55d840, 0x516540). **Stand-in**: the ellipsoid is
  a sphere of 1.25 times the unit's radius, the contact point is where that sphere meets the line from the
  shot to the unit's center, and the effect's +Z axis points at it; the ellipsoid's source and the game's
  axis are not recovered.
- **Color.** The color is (1 - s, s, 0), with s the shield fraction (shields over `maxHealth`) read when the
  effect spawns (0x5170e0). A projectile's effect spawns after its damage, so a hit that empties the shields
  shows red. A beam's effect spawns a tenth of the way through its lifetime, before the beam's own damage
  lands at its end, so a beam reads the shields as they stand then. **Stand-in**: the view sets the ambient and
  the diffuse color of every surface of the geometry to this color, and the geometry's texture still
  modulates it.
- **Timing.** A projectile's effect ends `shieldDuration` seconds after the world tick that raised it; the
  world's clock times it, so the duration holds at any frame rate and step size.

A **beam** spawns one effect once a tenth of its lifetime has passed and its head is in reach of the target
(0x4eb170; the constant 0.9 at 0x6173e8 is read as the share of the lifetime still to go). The effect then
follows the beam's current contact point (0x516c40) until the beam ends; the contact point faces the hardpoint
the beam is drawn from at that moment, not the one it fired from. The beam's timing runs on the
world's fixed tick. A beam cut off before that point (its firing unit gone, or its target beyond twice the
range) shows nothing. **Stand-in**: the head is in reach once the surfaces of shooter and target are within
the weapon's `range`; the radius the game tests is not recovered.

A beam on a target whose shields are at 0, or whose ordnance sets `ignoreShield`, shows an `explosion1`
sprite at the hull instead, scaled 2.0 times the weapon's size field (0x6173dc, 0x6173e0). **Stand-in**: the
size field is read as the ordnance definition's `size` key (1 when missing), the sprite is `explosion1` of the
`explosion1` family, and a size of 1 draws 8 world units wide.

A geometry or sprite the install lacks is reported once with its name and skipped; the fight goes on. The
shield geometry of ordnance that sets `ignoreShield` is neither loaded nor reported, because that ordnance
never shows one.

### Shield-down overlay

A unit shows the `xshlddie` geometry, centered and white (the view sets the ambient and diffuse color of
every surface to white, so the geometry's own texture colors it), while its shield generator is destroyed and the unit
is not derelict. It is created when the generator goes offline and the unit is not derelict and has none
(0x467b70, 0x4679b0), removed when the generator is back online (0x467e06) or the unit turns derelict
(0x466e7e), and created again when the crew recovers while the generator is still offline (0x466f07). A
unit never has more than one. The state dump's `shieldDown` field is the unit state's overlay flag;
a unit that has left the map keeps its last value.
**Stand-in**: nothing in the engine raises a derelict unit's crew again, so the last rule applies only to a
state set from outside.

## Ship systems

Each of the five ship systems has the definition's `enginesHitPoints`, `lifeSupportHitPoints`,
`weaponsHitPoints`, `shieldGeneratorHitPoints`, and `sensorsHitPoints`, plus `SYSTEM_HITPOINTS_BONUS`
for a system that has any (0x460f8c). A system with zero hit points does not exist on that unit.

A system at zero hit points is destroyed (0x467b70). The crew loses 1 plus the system's `<system>CrewLoss`
percent of the crew, unless the unit is derelict. A destroyed system means:

- **Engines:** the unit has no thrust and coasts (see Coasting), and every shot at it hits.
- **Life support:** each second the crew loses 1 plus `lifeSupportLoss` percent of the crew, until the
  unit is derelict (0x465f6f).
- **Weapons:** no weapon fires.
- **Shield generator:** the shields stop regaining.
- **Sensors:** sensor range falls to `damagedScan` (**inferred**). Nothing reads sensor range until fog
  of war exists.

### Repair

A damaged system regains hit points all the time, in and out of combat (0x4683d0). One hit point takes
`<system>RepairTime` divided by the system's maximum hit points, times the race's `repairStrength`, times
the race's `repairRed` or `repairYellow` when the crew ratio is at or below `crewRedStatus` or
`crewYellowStatus` (0x468060). The game also divides by an officer factor; the engine uses 1
(**stand-in**). A system whose repair time works out to zero does not repair (**stand-in**; the game's
reading is not known). A destroyed system works again only once it is back at full hit points (0x467d40).

## Crew, derelicts, and destruction

A unit starts with `crewCost` crew; a unit that starts below one is derelict from the start. A layout
object's starting state can lower the crew to a fraction of `crewCost`, lower the shields, and start ship
systems destroyed (`README.md`, "Open a layout"). A starting crew below one makes the unit derelict the
same way, with crew 0 and shields 0. The game starts every unit at full strength, so the starting state is
the engine's own (**stand-in**). When the
crew falls below one (0x466ca0), the crew is set to zero
and the unit becomes **derelict**: all its systems go offline and its shields go down. A derelict
unit regains no shields, loses no crew to life support, fires no weapon, and is no valid target for
target selection. It stays on the map.

The game can instead destroy a unit whose crew falls below one, by a flag whose source is unknown; the
engine always makes it derelict (**stand-in**).

A unit is destroyed only by a critical hit, which makes it a dying unit first. Losing every system or the
shields does not destroy it.

## Dying units

A critical hit makes the unit a **dying unit** instead of removing it (0x468990 sets the being-destroyed
state). The unit stays in the world until its timer runs out.

- **Timer** (0x466090): 3.0 s when the unit's speed is at most 1.0, 5.0 s when its speed is above 1.0 or its
  class sets `isHero`. The speed is the length of the unit's velocity: the speed of a ship under
  thrust, the coast velocity of a coasting ship, 0 for a unit that cannot move. The timer counts from the tick after the critical hit.
- **Further hits:** a hit with damage above 0 that lands on a dying unit deals no damage and cuts 0.5 s from
  the timer (check at 0x4651f3, 0x468990; damage gate 0x465132-0x465147). A hit with no damage does nothing.
  A timer cut below 0 ends the phase on the next tick. Shots in flight at the unit still land (0x4ee620).
- **Coasting:** a dying ship coasts (see Coasting). A dying station stays where it is.
- **No targets:** no auto, red-alert, or player attack pick takes the unit (0x42faa0). A unit attacking it
  goes idle, as for a destroyed target.
- **No fire:** the unit fires nothing and its weapons stop (0x506d70). Its beams in flight end without damage
  (0x4ee5f0, 0x4eb170). Its torpedoes in flight fly on, without its shooter damage bonus (0x4ee7f0); the
  engine has no shooter damage bonus, so they land with their base damage.
- **No upkeep:** it repairs nothing, regains no shields, and loses no crew to life support (0x465e80 returns
  at 0x465e87).
- **No selection:** it is deselected and cannot be selected (0x4ab5d0, 0x4ab91e and siblings), so it takes no
  orders. The game's own check on a dying unit in the order code is not recovered; the rule rests on the
  deselection. **Stand-in**: a right-click on a dying unit picks no unit, so the selected ships get a move
  order to the point of the plane under it; the game's order code on a dying unit is not recovered.
- **Small explosions:** every 0.05 s (0x600784) one of `systemexpl1` to `systemexpl7`, picked at random,
  plays at a random point on the unit (0x466320, 0x466180, table 0x600750). The sprites are rows of the
  install's sprite tables. The cadence keeps its own accumulator on the world's fixed tick, so it holds at
  any frame rate. **Stand-in**: the point is uniform in the box of the unit's radius around its center, and
  the explosion's size is fixed; 0x466180 is not recovered.
- **End** (0x4663d0): the unit's `fireball` explosion plays at its transform, the unit leaves the world, and
  `UnitDestroyed` is raised once. The `selfDestruct` variant of the explosion is not implemented.

Every random draw goes through the combat world's seeded random source. A missing `systemexpl` sprite or
`fireball` is reported once and skipped; the unit still leaves on time.

## Coasting

A ship with no thrust, a derelict, a dying unit, or one whose engines are destroyed, takes the no-thrust branch of the game's
physics step (0x459440, checks 0x45969b-0x4596bf; ADR 0011). The branch tests the squared length of the
velocity vector (offset 0x140 of the physics object) against 0.01 (0x459c46). Below it the linear acceleration
(0x158) is zeroed (0x459c59), so the ship keeps that residual speed. Otherwise the linear acceleration is the
velocity normalized times the constant −2.0 at 0x5cc140 (0x459ca6-0x459cfe), with no heading term: the
velocity slows against its own direction. The angular acceleration (0x164) is zeroed at 0x459c0a, so the
three rotation rates continue undamped, so a rolling ship keeps rolling. A coasting ship therefore travels a
straight line while it turns. A turning derelict writes no velocity (0x466ca0), so the ship keeps
what it had. A ship that stands still when it loses thrust stays still.

No order, stop, face, or player move gives a coasting ship thrust. A ship whose engines are repaired and that
is not derelict takes orders again. The coast starts at the combat world's tick that finds the unit without
thrust and runs on the world's fixed tick, so positions do not depend on frame rate. A ship that regains thrust
keeps the velocity and the rates the coast left it. The view draws a ship between its tick poses; the simulated
pose stays on the tick. A dying ship with working engines still turns from its bank.

## Damage nodes

A ship model's `damage` group holds the nodes that show wear. The combat state decides each frame which show
(0x472120 calls 0x4677b0 for each ship; no randomness), so a node turns off again on repair or recrew. The
sandbox decides and the view only toggles nodes; the sprite nodes under a showing node play, and a node that
does not show hides its subtree.

The class init (0x45fea0) finds seven nodes by whole name, ignoring case, with no prefix match (names at
0x600518..0x600548): `crew`, `engines`, `life`, `sensors`, `shields`, `target`, and `borg`. The stock models
name the shield-generator node `shield`, so that node never binds, as in the game. `borg` stays hidden;
assimilation is not built.

- **Crew chain:** the ratio r is crew over `maximumCrew` over the race's `crewYellowStatus` (0x444437,
  0x4677b0). From the `crew` node the walk follows each node's first child. The node at depth k (the `crew`
  node is depth 0) shows while r + 0.2k is below 1 (constants 0x5ca758 and 0x5ccf30). There is no depth limit
  in the code; r above 0 shows at most five nodes, and a ratio of 0 shows five. The game compares the
  ship's `maximumCrew` (ship +0x4c8) with 0 (constant 0x5ca16c) at 0x467803..0x46782a; when it is 0 the
  numerator is 1 (constant 0x5ca238) instead of crew over `maximumCrew`, and 0x467836 divides the result by
  the race's `crewYellowStatus` (race +0x204). The class load reads `maximumCrew` into the class
  (0x4601d7, class +0x228; ship init copies it at 0x4618eb) and defaults it to the class's `crewCost`
  (class +0x70). A unit whose maximum crew is 0, by an explicit `maximumCrew 0` or by no `maximumCrew` and a
  `crewCost` of 0, has r = 1 / `crewYellowStatus`, so it shows no crew node for any `crewYellowStatus` of 1
  or less. The sandbox's crew pool and crew-status ratio use a stand-in of the `crewCost`, at least 1, for a
  maximum of 0; the damage nodes read the game's own maximum.
- **System nodes:** the subtree of `engines`, `life`, `sensors`, `target`, or `shields` shows while the ship
  system is destroyed (0x4679b0): engines, life support, sensors, weapons, and shield generator in turn (the
  system structures at 0x518, 0x588, 0x5c0, 0x550, and 0x4e0 of the ship).
- A model without a `damage` group, without a `crew` node, or with a differently named system node shows
  nothing for it. A race whose `crewYellowStatus` is 0 or less shows no crew node. A chain that loops stops at
  the first repeat.

**Stand-in**: the nodes are looked up among the direct children of the `damage` group, which holds for the stock
models; the game's search is not known beyond them. The game also compares the ship's model with its normal
one before it shows anything (0x4677b0, first branch); the sandbox has only the normal model. A derelict has no
crew, so its crew chain shows.

## Damage emitters

An emitter node (SOD node type 12) under a damage node names an `@emitter` block of a sprite table (0x59b650,
0x58a960). The sprite table parser reads the block (0x599ab0) with these keys:

- `type`: `spray` (1), `cloud` (2), or `beam` (3). Only spray plays; the others are read and reported as not
  played (**stand-in**).
- `sprite`: the name of a `@sprite_node` line, which gives the particle's sprite, size, colour, and node
  animation. A spray block with no `sprite` key is reported by the parser, and a name no table defines is reported; the
  emitter sprays nothing in either case.
- `spread_angle`: degrees. `expansion_rate`: world units per second, added to the sprite node's size. `velocity`:
  world units per second (0x5757b0). `lifespan`: seconds. `firing_period`: seconds between spawns.
- `pixel`, `particle_count`, and `cloud_radius` are read and unused (the use of `pixel` is not recovered).
  Any other key is reported, and the rest of the block still parses.

**Spray** (0x575400): each step the timer (a 32-bit float) counts down by the step's seconds (0x575425). While the
emitter is active and the timer is below 0, one particle spawns and the timer is set to the period (0x57549f). The
overshoot is not carried, so a step spawns at most one particle, a period of 0 means one per step, and a period of
0.1 s gives one particle every 0.12 s (about 8.3 per second) when float arithmetic leaves the timer a hair above 0
after 5 steps of 0.02 s. The game steps the timer by the frame's seconds. **Stand-in**: the sandbox steps it on the
fixed 0.02 s tick of simulated time (`CombatWorld.Tick`), so the rate is the same at any frame rate and step size.

**Particle** (0x5746d0): it starts at the emitter node's world transform, rotated by three angles, each uniform in
plus or minus `spread_angle` (so the tilt from +Z reaches at most acos(cos² `spread_angle`), about `spread_angle`
times the square root of two for small angles). It moves along the node's local +Z at `velocity`. It draws as a
billboard of its sprite node at the sprite node's size plus `expansion_rate` times its age. **Stand-in**: the sprite
node's animation plays once from the particle's birth and holds its last keyframe. A size at or below 0 is not drawn
(0x584040). It dies at `lifespan`.

An emitter under a hidden damage node neither sprays nor draws (scene traversal skips it, 0x57cee0). An emitter
whose definition or sprite node is missing is reported once and skipped; the model still loads.

**Stand-in**: the live particles of an emitter whose node turns hidden freeze (age and position) and are not drawn
until the node shows again, since what the game does to them is not recovered. The timer starts at 0, so the first
tick after the node shows spawns a particle (the start value is set outside 0x575400, not recovered). The three
angles turn the direction as roll about Z, then pitch about X, then yaw about Y (the order is not recovered). The
particles' random source is the play run's seed (INV-0008).

## Special energy

Every unit carries special energy, a reserve that special weapons spend. The unit's definition sets the
maximum (`maxSpecialEnergy`) and the points regained per second (`specialEnergyRate`). A definition with
neither has 0 and 0 and no special energy. Each tick adds the rate times the tick's seconds, never above the
maximum, so the value after a span does not depend on the frame rate. **Stand-in**: a unit starts at its
maximum, and the regain runs for every unit still on the map; the game's start value and its conditions for
the regain are not recovered.

## Special weapons

A special weapon is a weapon definition with `special = 1`, whatever its `classLabel` (`cannon`, `launcher`,
`toggleweapon`, or another). The game fires one only while its switch is on and the unit's special energy covers each
shot (see Firing). Its ordnance decides what the sandbox runs it as. The sandbox runs two: the Borg cube's Holding
Beam and the Borg Assimilator's Auto-Assimilator. Each gives a unit an effect that runs on a chosen target until it
ends, at a cost in special energy.

Every other special weapon, such as the Vor'cha's poleron, is left out of its unit's weapons and reported as one
warning in the run log that names the weapon and lists the units that carry it. Such a weapon never fires and spends
no special energy, and the unit fights with its other weapons. A unit whose only weapons are such special weapons
takes no attack order. A `special` value that is no whole number is reported and read as 0.

**Use.** The player presses the weapon's key (`fire_special_1` to `fire_special_6` in `Input.map`, F4 for the
Holding Beam and F3 for the Auto-Assimilator) and left-clicks a target. A running weapon is turned off by its
key, with no refund. The weapon starts only on an enemy ship within its range, while the unit holds the
weapon's cost, and it spends the cost once. A friendly, neutral, or station target, a target out of range, and
the unit itself start nothing and spend nothing. **Inferred**: the per-unit handling of a selection and the end
of the wait on a right-click copy the transport order's.

**Drain and end.** While a weapon runs it takes its cost times the tick's seconds from the special energy. It
ends when the energy cannot cover a tick, when its target is destroyed or joins the unit's team, when the target
is out of range (the Holding Beam's range times 1.33), and when its unit is destroyed or captured. A unit runs
one special weapon at a time.

**Holding Beam.** The beam records the target's position and heading on its first tick and resets them every
tick, so the target stays in place. Its speed and orders stay, so the ship moves on from where it was held when
the beam ends. After a delay of 1 s the beam sends a boarding party of 20 crew from the unit every second, as
long as the unit keeps at least 25 crew. The party lands at once, ignores the target's shields, and fights by
the boarding rule. A party that outnumbers the target's crew gives the ship the unit's team and race. A Borg
unit therefore assimilates the ship: its race becomes `borg` and it shows its `borg` overlay. Assimilation is a
capture, not a separate mechanic. The capture ends the beam.

**Auto-Assimilator.** Each tick the weapon moves the tick's seconds times the weapon's rate of crew (5 per
second for the Assimilator) from the target to the unit, never more than the target holds. A target whose
crew falls below one is derelict, and the weapon ends. The unit takes crew up to its maximum crew. The rest
goes into its team's crew pool. The target keeps its team and race: the weapon never captures. It ends when the
target is derelict or has no defined maximum crew, joins the unit's team, or is out of the weapon's reach. It also
ends when the energy is spent. A starbase never starts it.

**Effect.** A running weapon shows its beam model (`wholdbm.sod` and `wborgbor.sod`) between a hardpoint of the
unit and the target's center, stretched to span the distance, and plays its fire sound once at the start. A
model or sound the install lacks is a gap, and the weapon works without it.

## Crew pool

Each team has a crew pool: crew held outside its units, capped by `cfgMaxCrew` of `RTS_CFG.h`. The
Auto-Assimilator adds to it the crew its unit cannot hold, and crew beyond the cap is lost. Each live starbase
adds the tick's seconds times its race's `crewAccumulationRate` and `planetCrewAccumulationModifier` to the pool
of its current team; a Borg Nexus adds 5.25 crew per second. A captured starbase fills its new team's pool.
**Stand-in**: every pool starts at 0, the cap is 99999 where the install sets none, and a starbase is a unit
whose definition sets `is_starbase`.

## Not known

- Yellow alert's extra validity check, and where yellow stance stops a unit moving.
- Whether a player's attack order drops a target that turns derelict. The game's side check (0x42fb90,
  `task+0x110`) suggests it may, but the writer of that field was not found; the rule above stays.
- What the `targetEnemyCraft` and `targetEnemyBuildings` keys do.
- The flight of pulse phaser shots and the class behind poleron torpedoes.
- The officer factor in repair, and the full-repair path at 0x468760.

# Roadmap

Open Armada rebuilds Star Trek: Armada (2000) as an engine on Godot 4. It ships no game content and reads the files of an install the player owns. Each milestone ends in a tagged, archivable state with a check that shows it works.

| Milestone | Delivers |
|---|---|
| v0.1 | Model viewer: ships and stations load from the original model files with their textures. |
| v0.2 | Asset layer: every runtime data file the later milestones need loads from the install and previews in the asset browser. |
| v0.3 | Map sandbox: maps load, ships can be selected and moved. |
| v0.4a | Combat: weapons, shields, crew loss, damage, and explosions. |
| v0.4b | Special weapons and the timed effects behind them. |
| v0.4c | Boarding, map hazards, warp travel, and the forces that move ships, such as black holes, tractor beams, and collisions. |
| v0.5 | Economy and building: mining, crew, construction, the tech tree, fog of war. |
| v0.6 | Skirmish AI: the first playable game. |
| v0.7 | Interface and front end: menus, the in-game interface, saving and loading. |
| v0.8–v0.9 | Campaign by race. |
| v1.0 | The finale and builds for macOS, Windows, and Linux. |
| not planned | Multiplayer and replays. |

## v0.2: asset layer

The engine reads the original files at runtime through its own readers. One game file system covers loose folders, the two archives, and the override layer, and finds files regardless of case. The asset check loads every in-scope file headlessly and reports each failure with its name and reason; the asset browser previews each kind of asset to show its meaning was understood.

In scope: models, textures, bitmaps, the palette, sounds, maps with their start positions, camera paths, and overview images, object definitions and tech trees, sprite tables, interface configurations, settings files, text tables, key and label maps, fonts, cursors, and mission objective texts.

Not in v0.2: video, the help system, AI plans, and the compiled mission and AI scripts.

## Scope per milestone

The sections below list each milestone's topics, the game classes behind them, and the address ranges of `Armada.exe` the program index has not covered yet, with their function count in the dump. The count sizes the reading work.

### v0.4: combat

Topics:
- Weapons: phasers, pulse phasers, cannons, torpedoes (photon, poleron, probe, ion storm), missiles,
  mines, point defense, beam toggles. Missing: pulse phaser shot flight, the poleron class.
- Shields and damage: shield effect, the 5 ship systems, system damage and repair, crew loss.
- Special weapons, one class each: `CloakingDevice`, `PhaseCloakDevice`, `DetectCloak`, `TractorBeam`,
  `HoldingBeam`, `GravityMine`, `AntiMatterMine`, `ShockwaveCannon`, `RepulsionField`, `RepulsionWave`,
  `ChainPulsar`, `PsychonicBlast`, `Myotron`, `Nanites`, `TemporalDisplacement`, `TranswarpDrive`,
  `TranswarpConduit`, `WormholeGenerator`, `BlackHoleCreator`, `ShieldHarmonic`, `ShieldInversion`,
  `ShieldRemodulation`, `ShieldGenDisruptor`, `EnergyShieldConverter`, `PositronicJammer`,
  `ComputerOverride`, `TargetOverride`, `ContainmentBreach`, `WarpCoreOverload`, `SelfDestruct`,
  `PlasmaOverdrive`, `ReflectWeapon`, `RegenerationWeapon`, `UtritiumBall`/`UtritiumBeam`,
  `IonStormTorpedo`, `MicroOrganism`, `DeathChant`, `HoloEmitter`, `AreaEffect*`, `Artillery`.
- Timed effects behind the specials: `TimedDisable`, `TimedDrain`, `TimedChangeTeam`, `TimedHyper`,
  `TimedInvincible`, `TimedPause`, `TimedScrambleInterface`, `TimedGiveVision`, `TimedHoloEffect`,
  `SlowEffect`, `VampireEffect`, `NaniteEffect`, `ConvertEffect`, `HideEffect`.
- Boarding: `BoardingParty`, `KlingonCommandoTeam`, `FedRepairTeam`, `RomulanSpy`.
- Explosions: `FireballExplosion`, `ShockwaveExplosion`, `OmegaExplosion`, scrap.
- Forces and map hazards: black holes, wormholes, ion storms, nebula damage and disables, collisions.
- Warp travel.

Open in the index:
| Range | Contents | Functions |
|---|---|---|
| 0x4d9010–0x4e9350 | Special weapons | 717 |
| 0x55ef00–0x5648b0 | Timed effects, special flags | 245 |
| 0x462d80–0x469a40 | Ship code: cloaking, boarding, officers, other orders | 120 |
| 0x44afc0–0x4548d0 | Map objects: nebulas, ion storms, wormholes, planets, scrap | 324 |
| 0x50c950–0x51e000 | Explosions (shared with v0.5 building effects) | 359 |

v0.4 ships in three steps: v0.4a weapons, shields, crew loss, damage, and explosions; v0.4b special
weapons and timed effects; v0.4c boarding, hazards, and warp.

### v0.5: economy and building

Topics:
- Resources: dilithium mining (`MiningStation`, `MiningBeam`, `MiningQueueManager`), freighters,
  `Scavenger`, `ResearchPod`, crew production at starbases.
- Construction: `ConstructionRig`, `ConstructionObject`, `WorkerBee`, `Ghost` (placement),
  `BuildingEffect`, `Shipyard`, `Starbase`, `Producer`, queue managers.
- Research: `ResearchStation`, `UpgradeClass`, `TechnologyTree` (key `techlvl_odf`).
- Fog of war: `Fog`, `Shroud`, `Cloak_Fog`, `ScanGrid`, `SensorArray`, line of sight.

Open in the index:
| Range | Contents | Functions |
|---|---|---|
| 0x454970–0x45fb80 | Buildings, support ships, mining, research | 330 |
| 0x446d70–0x44a7e0 | Fog, shroud, scan grid, tech tree | 107 |
| 0x5547e0–0x55b830 | Queue managers, parameter database | 128 |
| 0x50c950–0x51e000 | Building effects, ghosts, worker bees | (see v0.4) |

### v0.6: skirmish AI

Topics:
- Strategic AI: `AiMission`, `Inst4XMission`, `Goal` and its kinds (`AttackGoal`, `AttackBaseGoal`,
  `DefendGoal`, `EscortGoal`, `ExploreGoal`, `ResourceGoal`), `STAgent`, `Squad`, `Squad_Strength`,
  `Scheduler`, `CombatSituation`, `AI_Team`, `AI_Base_Building`.
- AI plans (`aip.cpp`, `AIP_Manager.cpp`, `AiTaskAdjItem`, `SimAdjItem`, `TimeAdjItem`) — deferred from
  v0.2; the `.aip` reader belongs here.
- Salvage and starbase AI: `SalvageProcess`, `StarbaseProcess`, `CraftProcess`.
- Wormhole-pair path planning 0x40bd40–0x40c570.
- Win and loss conditions for a skirmish, game events.

Open in the index:
| Range | Contents | Functions |
|---|---|---|
| 0x401570–0x4233b0 | Strategic AI | 808 |
| 0x430710–0x436000 | Salvage and starbase AI | 160 |
| 0x43d160–0x4434d0 | Game events, program loop | 85 |

### v0.7: interface and front end

Topics:
- In-game interface: `ControlPanel`, `MapRadar`, `ShipDisplay`, `CommDisplay`/`CommBar`,
  `OfficerDisplay`, `CrewDisplay`, `DilithiumDisplay`, `ObjectivesDisplay`, `BridgeDisplay`,
  `ConstructionBar`, `OverView`, `CursorInterface`, buttons and text widgets.
- Cameras: `GameCamera`, `Armada_Camera`, `ParabolicCamera`, `CameraTrack`.
- Shell menus: `Shell_Instance`, `ShellButton`, combo boxes, `UserProfile`, settings.
- Save and load: `LoadSaveGame.cpp`.
- Music: `JukeBox`, `AudioMusic2D`, `AudioStream2D`.

Open in the index:
| Range | Contents | Functions |
|---|---|---|
| 0x47ea90–0x4b0280 | In-game interface | 860 |
| 0x51eca0–0x552000 | Shell, multiplayer setup, save and load | 515 |
| 0x477a20–0x47ea10 | Cameras, cinematics, video (shared with v0.8) | 194 |
| 0x5abbc0–0x5b7b10 | Audio rest, jukebox, credits, starfield | 185 |

### v0.8–v0.9: campaign by race

Topics:
- Mission scripts: `Cineractive`, `CinematicCamera`, `CinematicView`, `ShotDirector`, `ScreenFade`,
  compiled mission scripts (deferred from v0.2), objectives, debriefing (`DebriefingData.cpp`).
- Video: `PlayVideo` (deferred from v0.2).
- Per race: the race's missions in order.

Open in the index:
| Range | Contents | Functions |
|---|---|---|
| 0x4f15d0–0x500300 | Utilities incl. cineractive scripts, parser | 349 |
| 0x477a20–0x47ea10 | Cinematics, video | (see v0.7) |

### v1.0: finale and builds

Topics: the final missions, credits (`Credits3D`), builds for macOS, Windows, and Linux.

### Not on the roadmap

- Multiplayer: 0x4bb000–0x4d8fe0, 749 functions (`Transport*`, `NetSocket`, `SyncManager`,
  `NetRoundStore`, `TransportReplay`, `FileTransfer*`, WON lobby). Replays sit on the same transport.
- Storm3D rest: 0x576450–0x5a6200, 1,031 functions (devices, lights, LOD). Mostly replaced by Godot; read
  only where a rule (LOD, lighting) shows on screen.

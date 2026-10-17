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

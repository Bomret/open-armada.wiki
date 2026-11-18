# Asset loading

The asset check (`godot-mono --headless --path . -- --check --game "$ARMADA_DIR"`) loads every asset of an
install and then checks how the assets and files relate. It exits 0 when nothing failed: no asset failed, the archives and the index are sound, the install can be listed and classified, every asset's list of the files it reads can be read, and no file is unclassified. A failed read of one asset fails the check and the rest of the install is still classified. Unresolved references and unsupported assets are listed and do not fail it.

## Classification

Every file of the install, loose files and archive members (`assets.zfs::a.odf`), gets one class:

| Class | Meaning |
|---|---|
| Loaded | An asset kind reads it: models, textures and mip levels, sprite tables, bitmaps, maps and their `.mdf` files, scripted paths, sounds, cursors, interface configurations, key maps, settings, text tables, fonts, palettes, definitions, tech trees, objective texts, archives and the index. |
| Out of scope | Video (`animations`), help, AI plans, compiled mission scripts, compiled code (`.exe`, `.dll`), install and uninstall files, launcher shortcuts, logs, network files and drivers, the copy-protection file `texture.dat`, and the files a GOG install adds (see [GOG install](#gog-install)). |
| Known but not loaded | Recognized, with a known or suspected purpose, and read by no kind. See [Known but not loaded files](Known-but-not-loaded-files). |
| Unclassified | No rule places the file. The check prints `UNCLASSIFIED <file>` and fails. |

The check prints `files: N loaded, N out of scope, N known but not loaded, N unclassified`, one
`NOT LOADED <file>: <group>` line per known but not loaded file, and one `OUT OF SCOPE <group>: N files`
line per out-of-scope group. On the reference install (v1.2) the counts are 4433 loaded, 392 out of scope,
96 known but not loaded, 0 unclassified.

A mip level `<name>.N` (N from 1 to 9) is loaded only when `<name>.tga` and all levels below N exist, as the
game stops counting at the first gap, and when every level up to it is half the size of the one before; the
level of the wrong size and the levels after it are texture extras. A texture reads its levels from the
source of its base: the same folder, the same archive, or the override layer for an override texture.
A level that no texture reads, while another copy of its name is read, is a shadowed copy instead. On the
reference install these are 21 levels of `Textures/Index8` textures (`Zferengi.1`, `Z_mama.1`, and others)
whose `Textures/RGB` copies of the same name are read.

A file is loaded exactly when an asset kind reads it. A kind that looks a file up by bare name reads the copy
that wins the lookup below, so a file of the override layer (a loose file of `addon\`, or a member of an
`addon\*.zfs` archive) is loaded when a kind reads that name: a model, texture, definition, or tech tree,
and a font, key map, settings file, palette, interface configuration (`gui_*.cfg`), `splash.bmp`, or mip
level that replaces the stock one. Any other file there is known but not loaded (group "overrides no kind
loads"). The text tables are read by path and never replaced.

A shadowed copy is a file whose name another copy wins. What happens to it depends on how the kind lists
its files:

- Kinds that list by folder load the shadowed copy too, so it counts as loaded. These are the models and
  textures: each folder copy that another copy replaces is listed by its folder (`SOD/Software/x.sod`,
  `Textures/Index8/x.tga`) and checked.
- Kinds that list bare names load only the winning copy, so the stock copy is known but not loaded (group
  "shadowed copies"). These are the fonts, key maps, settings files, palettes, interface configurations,
  definitions, and tech trees. A mip level counts here too: a texture reads its levels from the source of
  its base, so the level of a copy that loses its name is not read. On the reference install there are 26
  shadowed copies: five definitions of `assets.zfs` that `addon\` replaces, and the 21 mip levels of
  `Textures/Index8` described above.

A new kind of file in a folder the rules do not know is unclassified until a rule places it; the rules live
in `src/Assets/InstallClassifier.cs`. A rule that cannot place a file (an error reading it) leaves it
unclassified with the reason, and an install folder the check cannot list fails the check with
`FAIL files: cannot classify the install: <reason>`.

## GOG install

The GOG installer is an Inno Setup file. `innoextract -m -d <folder> <installer>` unpacks it, and the check
reads the folder as an install. The game files of that folder are byte-identical to the retail install, and
the check exits 0 on it.

The files GOG adds beside the game are out of scope (group "GOG wrapper"): `goggame-*` metadata, the
`ipxwrapper-*` and `directplay-*` files, `firewall.cmd`, `firewall_u.cmd`, `dxcfg.ini`, `goglog.ini`, `webcache.zip`, and the folders
`__redist`, `__support`, `app`, `commonappdata`, and `tmp`. `Armada.exe` names none of them. `manual.pdf` is
out of scope as help. `Armada.prf` is known but not loaded (display preferences).

A GOG install has no `splash.exe`. The text table kind reads its decoding key from `splash.exe`, so the check
reports all six `.ldl` text tables as unsupported and does not fail on them. `label.map` differs from the
retail file in two strings.

`ScrnThms` and `Dcphr` are launcher marker files that hold the text `present`. The launcher script
`string.ldl` copies them from the CD and checks them to show the Decipher and Screen Themes buttons. They are
known but not loaded in every install (group "launcher resources").

## Lookup order

A bare file name (no folder) is looked up the way `Armada.exe` does; the first match wins:

1. a loose file of the install's `addon\` folder (the folder only, not its subfolders),
2. a member of an `addon\*.zfs` archive, archives in name order,
3. the folder or archive that `startrek.zix` assigns the name to.

The game does not find a name that neither `addon\` nor the index lists. The engine instead falls back to
the loose folders that hold the name's kind, chosen by extension, for a name the index does not list or
cannot resolve:

| Extension | Folders, in order |
|---|---|
| `.tga` | `Textures\RGB`, `Textures\Index8` |
| `.sod` | `SOD`, `SOD\Software` |
| `.pal` | install root, `Textures\RGB` |
| `.bmp`, `.map`, `.set`, `.ldl`, `.fnt`, `.exe` | install root |

A name with a folder (`SOD\Fente.sod`) is read from that path directly, with no override layer and no
index. An archive member is matched by the first 16 characters of its name. Text and names in game files
(definitions, sprite tables, archive and index names) are decoded as Windows-1252. The rules live in
`src/Assets/GameFileSystem.cs`.

## Unresolved references

The check follows these references and prints `UNRESOLVED <kind>/<asset>: <missing name>` for each one that
does not resolve. It counts them (`N unresolved references`) and does not fail on them.

| From | Names | Must exist as |
|---|---|---|
| Map | each object's class | definition `<class>.odf` |
| Definition | each `#include` | definition |
| Definition | `baseName`, `shotGeometry`, `dbName`, `particleArt`, `workerBeeName` | model `<name>.sod` |
| Definition | `physicsFile` | definition |
| Definition | any value ending `.wav` | sound |
| Definition | `Sprite`, `texture`, `AnimTexture`, `particleTexture`, `smokeTexture`, `steamTexture`, `sprayTexture`, `effectTexture`, `explosionSprite`, `mapSprite`, `weldingBeamSprite` | texture or sprite of any sprite table |
| Model | each mesh's texture | texture |
| Model | each animation reference | animation, or a sprite that plays one |
| Sprite table | each sprite's texture | texture |

The key list comes from probing every value of the 489 definitions of the reference install: each listed key
has values that resolve only as the kind named (`dbName` and `particleArt` only as `<name>.sod`;
`workerBeeName` as `<name>.sod` and, by coincidence of names, `.tga`, never as a definition). Keys such as
`weapon1`..`weapon8`, `buildItem0`..`buildItem12`, `fireball`, and `standardUnits1` name definitions, and the
check does not follow them. A definition's include that does not resolve is an unresolved reference,
listed as `UNRESOLVED definitions/<definition>: <include>`. The definition still resolves its own keys and
does not fail. An include cycle, an include that cannot be read, and a chain deeper than 64 are failures. A
definition's inherited values are reported once, for the definition that holds them. A missing include
whose includer is an enumerated definition is reported for that definition only. A missing include whose
includer is a loose file that is no enumerated definition (a file the index places in a folder, or a file
in a folder that shares its bare name with a definition) is reported for each enumerated definition that
reaches that file.
A `.wav` name resolves through `startrek.zix` and the override layer, or below `sounds/`: a bare name as a
file in any folder, a name with a folder (`effects/x.wav`) as that path below `sounds/`.

### Unresolved references of the reference install (105)

Models (16):

| Model | Missing |
|---|---|
| `Borpod9.SOD` | texture `noIcon` |
| `Wuitrbal.SOD` | animations `tex2x3`, `tex2x4` (in no sprite table) |
| `Mcomet.SOD` | texture `mdmooncor` |
| `Wshldinv.SOD` | texture `Wshldinv2` |
| `Mbg01.SOD` | textures `Mbg01.1` to `Mbg01.6` |
| `MbgX.SOD`, `Mplanet.SOD` | texture `Mplanet` (a model of that name exists, no texture) |
| `Mgalaxy.SOD` | textures `nebu4`, `soft` |
| `Wprobe.SOD` | texture `Wclass1probe` |

Definitions (89):

| Definition | Missing |
|---|---|
| `aster.odf`, `asteroid.odf`, `mafield.odf` | `baseName` model `sscr_1` |
| `dchant.odf` | sprite `wcover` |
| `particle.odf` | texture `particle.0` |
| `borg.odf` | sounds `bc14`, `bc15`, `bc16`, `bc17`, `bc19`, `bc25`, `bc26`, `bc27` (`.wav`) |
| `fed.odf`, `kling.odf`, `rom.odf` | sounds `gvofc01`, `gvofc011`, `gvofc022`, `gvofc023`, `gvofc024`, `gvofc03`, `gvofc05`, `gvofc07`, `gvofc09` (`.wav`), each |
| `bupgrade.odf` | sounds `abetty3`, `avsave0`, `avsave5`, `avsave6` (`.wav`) |
| `gcbreach.odf` | sound `shuddwn.wav` |
| `shell.odf` | sound `Ordin_c.wav` |
| `player.odf` | sounds `impulse.wav`, `warp.wav` |
| `mtest.odf` | sounds `carry`, `die`, `engage`, `fireall`, `fleetres`, `impulse`, `load`, `lock`, `makeitso`, `outahere`, `proceed`, `repair`, `standown`, `warp` (`.wav`) |
| `zkahless.odf` | sounds `avslfe1`, `avslfe3`, `avslfe5`, `avslfe6`, `avslfe9`, `avslfv3`, `avslfv4`, `avslfvb`, `avslfvc`, `avslfvd`, `avslfvf`, `avslfvh`, `avslfvk`, `avslfvp`, `carry`, `die`, `engage`, `fireall`, `fleetres`, `load`, `lock`, `makeitso`, `outahere`, `proceed`, `repair`, `standown`, `warp` (`.wav`) |

No map and no sprite table names a missing asset. The install ships none of the listed `.wav` files. How
the original game reacts to each missing sound, texture, or model was not tested.


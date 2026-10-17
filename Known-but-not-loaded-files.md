# Known but not loaded files

Open Armada's asset check classifies every file of an install. This page covers the files it places in
the class *known but not loaded*: the engine recognizes the file and says what it is, and no asset kind
reads it. The purposes below come from the file contents and from static analysis of `Armada.exe` v1.2
(no run of the game). "Not referenced" means no string or load path for the file exists in `Armada.exe`,
the root DLLs, `splash.exe`, `dll/*`, or `uninstall/*`.

## `misc/` Battlezone leftovers (10 files)

The `misc` folder holds 17 files; `startrek.zix` lists all 17. Five `gui_*.cfg` files are interface data
that the engine loads (interface configurations). `aipdef.h`, `usrmsn01.aip` are AI files (out of scope).
The other ten have no reader in `Armada.exe` and come from the Battlezone engine the game descends from.

| File | Content | Purpose |
|---|---|---|
| `usrmsn01.trn` | INI text: `[NormalView]`, `[World]`, `[Sky]` with fog, music track and sun texture keys | Battlezone terrain and environment settings. None of the keys occurs in the executable. |
| `usrmsn01.lgt` | 416 KiB binary of repeated byte runs | Unknown. By name a terrain light map. |
| `usrmsn01.des`, `misn18.des` | Plain-text mission briefings. `misn18.des` describes a Battlezone mission. | Not referenced by any map, definition or the objective texts. |
| `moon.act` | 768 bytes, 256 RGB entries | A palette. |
| `moon.alb`, `moon.lum`, `moon.tbl` | 64 KiB each, 256 x 256 byte tables | Unknown. By name colour, luminance and albedo lookup tables for the moon world. |
| `sprite8.stb`, `spritea.stb` | Binary records starting `stbr_bt0`, 16-byte names | Unknown. By name Battlezone 8-bit and alpha sprite tables. Armada uses `Sprites/*.spr` instead. |

Examined for these: strings of `Armada.exe` and every DLL, the decoded `assets.zfs`, and the `.bzn` texts.

## `giddi/` input device maps (11 files)

`giddi/*.std` are text files in the `input.map` grammar (`cmd_x { + joystick1 HorizPos ... }`) headed
`# BATTLEZONE Input Mapping`. They are the default control mapping for one input device each (joysticks,
SpaceOrb, Sidewinder and Wingman pads). `Armada.exe` parses `input.map` first. For each input device present
it then builds `giddi\<device name>.std` (trailing digits stripped) and parses it with the same grammar, and
it silently skips a missing file. It always tries `giddi\joystick.std`. The table from DirectInput device names
to file names was not traced. Open Armada does not load them.

## Configuration headers (7 files in the install root)

`game_cfg.h`, `RTS_CFG.h`, `ART_CFG.h`, `Dynamic_Localized_Strings.h`, `CCA.cfg` and `Collision.cfg` are
read by the game at start-up through a built-in C-subset interpreter (declarations such as `int X = ...;`,
`float`, `char[]`, struct arrays, and `#include`). It opens the file by path, not through `startrek.zix`.

| File | Purpose |
|---|---|
| `game_cfg.h` | General engine parameters: the missions and AI folders, the GameWatch location, button slots. |
| `RTS_CFG.h` | RTS tuning: camera, interface, gameplay. Includes `ART_CFG.h`. |
| `ART_CFG.h` | Graphics parameters: camera, chunk manager, starfield model (`mbgstars.sod`), clip planes. |
| `Dynamic_Localized_Strings.h` | A key-to-text table for interface strings (for example `GUI_SD_BORG_OFF_LABEL`). |
| `CCA.cfg` | Debug parameters of the inference engine. |
| `Collision.cfg` | Collision-avoidance tuning. |
| `shell_cfg.h` | Shell text colour, the font `Star Next`, main-menu button positions. Not referenced; whether the shell takes these values from elsewhere is unknown. |

## Texture folder extras (20 files)

The game builds `Textures\RGB\<name>.tga` or `Textures\Index8\<name>.tga`, then looks for the mip levels
`<name>.1` to `<name>.9`. It counts consecutive levels and stops at the first gap. Files outside that rule are
never opened:

| Files | Observation |
|---|---|
| `Index8/Xparticle02`, `Xpl1_00`, `Xpl2_00`, `Xshldx01`, `Xspark01` (no extension) | Valid 8-bit TGA, 128 x 128, same size as the `.tga` of that name, different bytes. They look like older copies saved without an extension. A name without an extension is never built. |
| `RGB/Fpod.6` | 4 x 4 TGA, level 6 of the 256 x 256 `Fpod.tga`. `Fpod.5` is absent, so the count stops after `.4`. |
| `RGB/Fpod.56` | 4 x 4 TGA with different bytes from `.6`. `.56` is not a level suffix. |
| `Bmining.2` to `.4`, `particle.2` to `.4` (`RGB` and `Index8`) | Levels past a gap: `.1` is absent. |
| `RGB/pspbrwse.jbf` | Paint Shop Pro thumbnail cache (`JASC BROWS FILE`). An authoring artefact. |

`Textures/RGB/StarTrek.pal` (768-byte RGB palette, different from the root `Armada.pal`) is not referenced
by the game. Open Armada lists it as a palette because it loads every `.pal` of that folder. Its purpose is
unknown; it is likely an authoring leftover. The folder `Textures/Compressed` is empty and unused.

## Other files in this class

| File(s) | Purpose |
|---|---|
| `events.odf` | A table of named events (`Marker`, `Text`, `Sound`, `Table` entries), for example the computer voice topics. The game opens it by name. The engine's definitions kind does not read it, since it has a different syntax from object definitions. |
| `bmp/*.bmp` (13), `wav/*.wav` (5) | Launcher and installer pictures and sounds (`Install1.bmp`, `STEF_*`, `Links.bmp`, `FCIntro.wav`). No plaintext reference in a shipped binary; the consumer is probably `splash.exe`, which reads encrypted data. Not established. |
| `ScrnThms`, `Dcphr` | Launcher marker files that hold the text `present`. The launcher script `string.ldl` copies them from the CD and checks them to show the Decipher and Screen Themes buttons. |
| `Armada.prf` | Display driver settings that `Armada.exe` names. A GOG install has it; the retail install does not. |
| `Credits.txt`, `Credits2.txt` | Text of the credits roll, with `@cls` and `@scale` markup. |
| `net.ini` | `[Net] MaxPing ...` network settings. No binary references it; the consumer is unknown. |
| `addon/<subfolder>/...` | The game reads `addon` without recursion, so no file in a subfolder is reached. The reference install has none. |

## Shadowed copies (26 files)

A file whose bare name another copy wins, where the kind that reads that name loads only the winning copy
(see the lookup order on [Asset loading](Asset-loading)). The shadowed stock copy is known but not loaded.
The reference install has 26:

| Files | Observation |
|---|---|
| `assets.zfs::borg.odf`, `fed.odf`, `kling.odf`, `rom.odf`, `chainp.odf` | Definitions that the `addon` override layer replaces. |
| `Textures/Index8/<name>.1` to `.3` for `Zferengi`, `Zcardbat`, `Zjembat`, `Zentity`, `Zjemyard`, `Zclonfac`, `Z_mama` (21 files) | Mip levels of an 8-bit texture whose name a `Textures/RGB` texture also holds. A texture reads its levels from the source of its base, so the game reads the full-color levels and never these. |

## Overrides no kind loads

A file of the override layer (a loose file of `addon\`, or a member of an `addon\*.zfs` archive) replaces
the file of its name for the game, but no asset kind reads that name. It is known but not loaded. The
reference install has none.

## Not examined further

`cursors/cursor_i.cur`, `BZONE.FNT`, `BZONEJ.FNT`, `mshelldemo.set` and the empty `Patches` folder have no
reference in the executable. Open Armada loads the four files with its cursor, font and settings kinds, so
they are not in this class (the fonts report as unsupported formats). Their use by the game is unknown.


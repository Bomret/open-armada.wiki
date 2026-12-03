# Play runs

A play run opens the map sandbox on a shipped map or on a layout and replays a play script on fixed simulated time under Godot's Movie Maker. Movie Maker writes one PNG per frame and one WAV of the mixed audio. The play run quits after the script's last step.

```
rm -rf play-out/<name> && mkdir -p play-out/<name>
godot-mono --path . --write-movie play-out/<name>/frame.png --fixed-fps 30 -- --game <install> --layout layouts/<layout>.jsonc --play play/<name>.play
```

Movie Maker opens its frame and WAV files before the script runs, so the output folder must exist first; a play run refuses to start without it.

`--map <map>` in place of `--layout` plays on a shipped map. A play run on a shipped map is slow under Movie Maker, and a long fight there can take hours. A small layout with only the units the run needs, placed close together, keeps a run short. A layout object can also start damaged, with less crew, lower shields, or destroyed ship systems, so a run can begin mid-fight. The page Map sandbox describes layouts.

## Small layouts for verification

Agents verify what a player sees or hears in the sandbox with a play run. They use the smallest layout that shows the thing: only the units it needs, a short script, and the lowest fixed frame rate that still shows it, such as 30 for a short visual event and 10 for unit state or a long fight. They reuse a checked-in layout from `layouts/` where one fits, and commit a new one with the play script that uses it. The checked-in `play/destroy.play` runs on `layouts/destroy.jsonc`: a Klingon warship destroys a sensor station, and the screenshots show the dying unit and the explosion. Other checked-in scripts show the shield effects (`play/shield.play`, `play/shield-red.play`, and `play/shield-hull.play`, which run on the stock maps `kling4` and `kling1`), the damage nodes (`play/damage.play` on `layouts/damage.jsonc`), and the damage emitters (`play/emitters.play` on `layouts/emitters.jsonc`). `play/unit-history.play` on `layouts/unit-history.jsonc` follows one crippled Klingon destroyer that is shot, captured by boarding, and destroyed, and checks its unit history.

## Play scripts

A play script has one step per line, run in file order. `wait <seconds>` advances simulated time. Other steps select units by click or box, order a move or an attack, press or hold a key, scroll and turn the camera, take a named screenshot, write a state dump, write the unit history, and expect a value of a unit's state. `hover <unit>` moves the mouse onto a unit without a click, and `leave` moves it out of the window. The values `expect` checks include `dying` (`true` from a critical hit until the unit leaves the map), `destroyed` (`true` once the unit has left the map), `changes` (the number of changes in the unit's history after its entry), and `changes:<what>` (the number of changes of one kind, such as `changes:hit`). A count takes a whole number.

A step names a unit by its map label, or by its class when the label is empty. When a name repeats, `name#k` is the k-th unit of that name in map order. `@<unit tag>` names a unit by its unit tag: the unit's definition name in lower case, a hyphen, and the count of the units of that definition from 1 in plan order, such as `@kvorcha-1`. A unit tag is unique and matches in any case, so it needs no `#k`, and a unit keeps it after it leaves the map.

Only the script's steps reach the sandbox during a play run. A real click, mouse move, wheel turn, key press, or joypad input in the run's window changes no selection, order, camera, or play pointer. It cannot change the run's output. The run keeps a play pointer in place of the real mouse: the point where its last mouse step left the cursor. A click, a box drag, a camera turn, a mouse-wheel scroll, and a `hover` each move it, and a key step or a failed step leaves it. The selection display shows through the unit under the play pointer, so a script can take screenshots of the shield bars and crew dots a player sees when hovering. Before the run's first mouse step, after a `leave`, and on the edge of the window, the play pointer hovers nothing. The team's bars and the crew dots fade in, so a script waits more than half a second after a hover before such a screenshot. `play/hover.play` on `layouts/hover.jsonc` shows each case.

## Size and hidden runs

A play run renders at a fixed size, 1152 × 648. Its frames, its whole-frame screenshots, and the screen points its mouse steps aim at have that size, whatever the size of the window, the display, or its scale. A window of another size shows the run scaled.

`--minimized` after `--` starts a hidden run: its window is minimized from the first frame, so a run does not cover the desktop. A hidden run still draws and writes every frame, so its output matches a visible run's. A hidden run whose window could draw on every frame logs the warning `play run: the window was never hidden` as it ends.

## Repeatable results

The play-run wrapper, `sh tools/play-run.sh <stem> --layout <file> --fps <n>`, builds the project, runs `play/<stem>.play`, and reuses a stored result while the run's inputs are unchanged. A stem starting with a dot is refused. With `--repro` it runs the repro check instead. It runs the script twice with the same inputs, once as a visible run and once as a hidden run. It compares the exit statuses and every file the two runs wrote, byte for byte. It exits 0 on a match of two runs that exited 0. It exits 8 on a match of two runs that exited 1, a stable failure that is no pass. On no match it exits 5 and names the first difference. It exits 6 when the hidden run's window was never hidden. It exits 7 when a run did not finish with exit code 0 or 1. Use the repro check after a change to the sandbox's drawing or input, and for a result that must not depend on the window.

## Results

Named screenshots, state dumps, and unit histories go to the run's output folder, the folder of its `--write-movie` path (`play-out/<name>/` above). The name of a `dump`, `history`, or `shot` is a plain file name: `.`, `..`, a name holding `/`, `\` or `:`, and a Windows reserved device name (`CON`, `NUL`, `COM1`, `LPT1`, and the like, in any case, also before an extension) make the script fail to parse, on every platform, so no step writes outside that folder. A state dump has one line per unit: team, position, shields, crew, systems, status, alert, order, and target. The status fields include `coasting`, `dying`, `destroyed`, and `shieldDown`. A unit that has left the map keeps its line and the values of its last state. A line with combat state ends with `damage=`, the damage nodes that the unit's model shows. Two play runs of one map or layout and one script at one frame rate write identical state dumps and identical unit histories. Runs at different frame rates can differ.

### Unit history

The unit history is the record of every change the combat rules and the player's orders made to the units of the run. A `history <name>` step writes it to `<name>.history.txt`, one line per change, the units in the order they entered and each unit's changes in the order they happened:

```
tick=<n> unit=<tag> <what> cause=<root>[(<ordered>)] actor=<actor> <field>=<old>-><new> ...
```

Each unit's first line is its entry, `enter`, with every recorded field set from an empty old value. A later line names only the fields that change wrote. The recorded fields are those of the state dump plus `transport`, `specialWeapon`, and `debris`. Numbers print at full precision. `<what>` names what made the change: a `hit`, a `swallow` by a black hole, the `removal` of a dying unit, a `transport` or `boarding` party, a `capture`, a player `order`, the `alert` stance, the unit AI's `think`, the ship's own `flight`, an `order-end`, the ticks of `regain`, `repair`, and `sustain`, a running `special` weapon, and a black hole's `pull`, a `push-out`, or a `separation` after a collision. `cause` is the order or rule at the start of the change's chain, such as `attack(fdestroy-1)` or `regain`, and `actor` is the tag of the unit that acted, or `none`. Recording the history changes no combat decision.

A play run that cannot start logs each problem as one error entry that reads `play run cannot start: <problem>`, quits with a non-zero exit code, and opens no window. The problems are a flag without a value, `--map` together with `--layout`, a missing movie output folder, and a launch rule that the run breaks, such as running without Movie Maker.

An expectation that does not hold, or a script line that cannot run, is logged with the script and the line, and the run quits with a non-zero exit code.

A WAV level tool in `tools/` reports the peak and RMS level of the recorded audio over a time window.

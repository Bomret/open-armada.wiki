# Play runs

A play run opens the map sandbox on a shipped map or on a layout and replays a play script on fixed simulated time under Godot's Movie Maker. Movie Maker writes one PNG per frame and one WAV of the mixed audio. The play run quits after the script's last step.

```
rm -rf play-out/<name> && mkdir -p play-out/<name>
godot-mono --path . --write-movie play-out/<name>/frame.png --fixed-fps 30 -- --game <install> --layout layouts/<layout>.jsonc --play play/<name>.play
```

Movie Maker opens its frame and WAV files before the script runs, so the output folder must exist first; a play run refuses to start without it.

`--map <map>` in place of `--layout` plays on a shipped map. A play run on a shipped map is slow under Movie Maker, and a long fight there can take hours. A small layout with only the units the run needs, placed close together, keeps a run short. A layout object can also start damaged, with less crew, lower shields, or destroyed ship systems, so a run can begin mid-fight. The page Map sandbox describes layouts.

## Small layouts for verification

Agents verify what a player sees or hears in the sandbox with a play run. They use the smallest layout that shows the thing: only the units it needs, a short script, and the lowest fixed frame rate that still shows it, such as 30 for a short visual event and 10 for unit state or a long fight. They reuse a checked-in layout from `layouts/` where one fits, and commit a new one with the play script that uses it. The checked-in `play/destroy.play` runs on `layouts/destroy.jsonc`: a Klingon warship destroys a sensor station, and the screenshots show the dying unit and the explosion. Other checked-in scripts show the shield effects (`play/shield.play`, `play/shield-red.play`, and `play/shield-hull.play`, which run on the stock maps `kling4` and `kling1`), the damage nodes (`play/damage.play` on `layouts/damage.jsonc`), and the damage emitters (`play/emitters.play` on `layouts/emitters.jsonc`).

## Play scripts

A play script has one step per line, run in file order. `wait <seconds>` advances simulated time. Other steps select units by click or box, order a move or an attack, press or hold a key, scroll and turn the camera, take a named screenshot, write a state dump, and expect a value of a unit's state. `hover <unit>` moves the mouse onto a unit without a click, and `leave` moves it out of the window. The values `expect` checks include `dying` (`true` from a critical hit until the unit leaves the map) and `destroyed` (`true` once the unit has left the map).

A step names a unit by its map label, or by its class when the label is empty. When a name repeats, `name#k` is the k-th unit of that name in map order.

The real mouse plays no part in a play run. The run keeps a play pointer instead: the point where its last mouse step left the cursor. A click, a box drag, a camera turn, a mouse-wheel scroll, and a `hover` each move it, and a key step or a failed step leaves it. The selection display shows through the unit under the play pointer, so a script can take screenshots of the shield bars and crew dots a player sees when hovering. Before the run's first mouse step, after a `leave`, and on the edge of the window, the play pointer hovers nothing. The team's bars and the crew dots fade in, so a script waits more than half a second after a hover before such a screenshot. `play/hover.play` on `layouts/hover.jsonc` shows each case.

## Results

Named screenshots and state dumps go to `play-out/<script name>/`. The name of a `dump` or `shot` is a plain file name: `.`, `..`, a name holding `/`, `\` or `:`, and a Windows reserved device name (`CON`, `NUL`, `COM1`, `LPT1`, and the like, in any case, also before an extension) make the script fail to parse, on every platform, so no step writes outside that folder. A state dump has one line per unit: team, position, shields, crew, systems, status, alert, order, and target. The status fields include `coasting`, `dying`, `destroyed`, and `shieldDown`. A unit that has left the map keeps its line and the values of its last state. A line with combat state ends with `damage=`, the damage nodes that the unit's model shows. Two play runs of one map or layout and one script at one frame rate write identical state dumps. Runs at different frame rates can differ.

A play run that cannot start logs each problem as one error entry that reads `play run cannot start: <problem>`, quits with a non-zero exit code, and opens no window. The problems are a flag without a value, `--map` together with `--layout`, a missing movie output folder, and a launch rule that the run breaks, such as running without Movie Maker.

An expectation that does not hold, or a script line that cannot run, is logged with the script and the line, and the run quits with a non-zero exit code.

A WAV level tool in `tools/` reports the peak and RMS level of the recorded audio over a time window.


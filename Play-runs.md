# Play runs

A play run opens the map sandbox on a shipped map and replays a play script on fixed simulated time under Godot's Movie Maker. Movie Maker writes one PNG per frame and one WAV of the mixed audio. The play run quits after the script's last step.

```
rm -rf play-out/<name> && mkdir -p play-out/<name>
godot-mono --path . --write-movie play-out/<name>/frame.png --fixed-fps 30 -- --game <install> --map <map> --play play/<name>.play
```

Movie Maker opens its frame and WAV files before the script runs, so the output folder must exist first; a play run refuses to start without it.

## Play scripts

A play script has one step per line, run in file order. `wait <seconds>` advances simulated time. Other steps select units by click or box, order a move or an attack, press or hold a key, scroll and turn the camera, take a named screenshot, write a state dump, and expect a value of a unit's state.

A step names a unit by its map label, or by its class when the label is empty. When a name repeats, `name#k` is the k-th unit of that name in map order.

## Results

Named screenshots and state dumps go to `play-out/<script name>/`. A state dump has one line per unit: team, position, shields, crew, systems, status, alert, order, and target. Two play runs of one map and one script write identical state dumps.

An expectation that does not hold, or a script line that cannot run, is logged with the script and the line, and the run quits with a non-zero exit code.

A WAV level tool in `tools/` reports the peak and RMS level of the recorded audio over a time window.

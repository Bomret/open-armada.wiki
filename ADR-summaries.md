## ADR 0001: Read original files at runtime

The engine loads every asset straight from the player's install through its own readers, each time it needs it, instead of converting the install into Godot resources first. One code path means the asset check tests exactly what the game runs, and nothing derived from the game's data is written to disk. A cache can be added later if load times demand it.

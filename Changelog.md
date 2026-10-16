## CSharpier code formatter

The C# code is formatted with CSharpier 1.3.0, installed as a local dotnet tool, at a line width of 120. Run `dotnet tool restore` once, then `dotnet csharpier format .` to format and `dotnet csharpier check .` to check. The full verification command fails on unformatted code.

## Team-color lookup

Team colors use the lookup rule of the game. Each of the 27 team-color slots takes its color from the first key in `teamcolor.odf` that starts with the slot name, regardless of case. A slot that no key matches is black, as in the game, and the engine does not report it. On the stock install, the slots `alien`, `burntsienna`, and `cerulean` are black. The asset check, the model preview, and the map sandbox no longer list them as notes. A first match whose value is not three numbers is black, and its note names the slot and the key.

## Move-order target clamped to the map

In the map sandbox, a right-click outside the map no longer sends ships off the map. The order goes to the nearest point of the map's edge, the same limit the camera uses for its look-at point. A click inside the map is unchanged.

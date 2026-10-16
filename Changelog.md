## CSharpier code formatter

The C# code is formatted with CSharpier 1.3.0, installed as a local dotnet tool, at a line width of 120. Run `dotnet tool restore` once, then `dotnet csharpier format .` to format and `dotnet csharpier check .` to check. The full verification command fails on unformatted code.

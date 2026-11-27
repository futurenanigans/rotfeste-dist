# rotfeste

Root-anchored reachability analysis for .NET, for coding agents. This repository holds release archives of the rotfeste Claude Code plugin; install it from the [toolchest](https://github.com/futurenanigans/toolchest) marketplace:

```
/plugin marketplace add futurenanigans/toolchest
/plugin install rotfeste@toolchest
```

Alpha builds. The plugin carries the `rot` tool as one `bin/rot.dll` and runs it with `dotnet`; the first run of each release unpacks the tool into the per-user data folder. It loads projects through MSBuild, so the prerequisite is the .NET 10 SDK on PATH; the runtime alone is not enough. Nothing is installed globally.

`rot` composes the application the way it starts, without starting it, reads the registries the composition filled, and reports which declarations no root reaches, with provenance and the sites the analysis cannot follow. Findings are ranked hypotheses and never change the exit code. The `rotfeste` skill covers running it and reading what it writes.

Each release lists the SHA-256 of its archive in `SHA256SUMS`; the toolchest entry pins the same hash, and Claude Code refuses an archive that does not match.

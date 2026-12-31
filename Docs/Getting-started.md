# Replace Stuff 1.0.0 getting started

## Prerequisites

- .NET SDK capable of building `net48` with C# 8.0 (`ReplaceStuff.csproj:3,10`).
- Local Oxygen Not Included installation providing the `Managed` directory containing `Assembly-CSharp.dll`, `Assembly-CSharp-firstpass.dll`, `0Harmony.dll`, `Newtonsoft.Json.dll`, and Unity modules (`ReplaceStuff.csproj:31-78`).
- Environment variable `ONI_MANAGED` pointing to ONI's `Managed` directory, or an explicit `-p:GameManaged=...` MSBuild property (`ReplaceStuff.csproj:19`).

## Build commands

Standalone Release build (runs `ILRepack.targets:3-19` after build to merge and internalize `PLib*.dll` into `bin/Release/ReplaceStuff.dll`):

```powershell
$env:ONI_MANAGED = "C:/Program Files (x86)/Steam/steamapps/common/OxygenNotIncluded/OxygenNotIncluded_Data/Managed"
dotnet build ReplaceStuff.csproj -c Release
```

Explicit property override without setting `ONI_MANAGED`:

```powershell
dotnet build ReplaceStuff.csproj -c Release -p:GameManaged="C:/Program Files (x86)/Steam/steamapps/common/OxygenNotIncluded/OxygenNotIncluded_Data/Managed"
```

The following wrapper and staging commands run from the parent ONIMods workspace, which supplies the `_local` directory.

Shared workspace build wrapper (`ONIMods/_local/build.ps1:3-16`): defaults `Configuration` to `Release` (`:3`) and supplies a default Steam `Managed` path (`:4`); looks up the project by key or repository name via `migration-record.json:7` (`:6-10`), passes `GameManaged` to `dotnet build`, and throws on an unknown mod or failed build (`:11-16`):

```powershell
./_local/build.ps1 -Mod ReplaceStuff
```

## Staging directory packaging

Create a UTC-stamped directory under `_local/packages/oni-replace-stuff-<timestamp>` (`ONIMods/_local/package.ps1:4-22`):

```powershell
./_local/package.ps1 -Mod ReplaceStuff
```

Operational notes on packaging:
- `ILRepack.targets:3,9-10,14-19` merges `PLib*.dll` only when `Configuration == Release`. A `Debug` build leaves `PLib*.dll` unmerged beside `ReplaceStuff.dll`.
- `_local/package.ps1:4-10` enforces two stop conditions before creating any directory (`:11-12`): first, it reads `_local/migration-record.json`, matches `-Mod` against either the mod key or repository name, and throws `"Unknown mod"` if `$entry.Count -ne 1` (both zero matches and multiple matches stop staging before checking for the DLL); second, it resolves the source directory and requires an existing `bin/Release/ReplaceStuff.dll` (`:9-10`, stopping if missing without rebuilding or checking freshness).
- After both checks pass, `_local/package.ps1:11-22` creates a plain directory via `New-Item -ItemType Directory` (no ZIP archive), copies `ReplaceStuff.dll`, and conditionally copies `mod.yaml`, `mod_info.yaml`, `NOTICE.md`, `LICENSE`, `LICENSE.md`, `LICENSE.txt`, uppercase `Preview.png`, and any `anim` or `translations` directory (silently skipping absent optional files; `README.md` has no copy rule).
- Because Git tracks lowercase `preview.png`, case-sensitive filesystems skip the preview image unless casing is aligned.
- Historical `ONIMods/_local/ReplaceStuff/publishing/Deploy.targets:1-23` is not imported by `ReplaceStuff.csproj`. The packager stages files only and does not install into ONI's local mods directory or publish to Steam Workshop.

## Runtime settings and storage

| Setting | Source | Type & default | Storage | Runtime effect |
|---|---|---|---|---|
| `EnableBuildings` | `Config/ReplaceStuffOptions.cs:12-16` | `bool`, default `true` | PLib shared `ReplaceStuff.json` (`[ConfigFile("ReplaceStuff.json", false, true)]` at `:7`, `[JsonProperty]` at `:15`) | **Unread by replacement logic** (registered with PLib and `[RestartRequired]` at `:9` to request JSON persistence, with no live write verified, but never consulted by any patch). Disable the mod in ONI's Mods menu to turn replacement off. |
| `OpenDiscord` | `Config/ReplaceStuffOptions.cs:18-22` | `Action<object>` (`[JsonIgnore]`) | Not persisted | Calls `UnityEngine.Application.OpenURL` with the options invite. Commit `61a0444` added this action and its invite constant. The help link at `61a0444:README.md` line 7 differed from that constant. |

## Next steps

- Inspect [Architecture](Architecture.drawio) tab `00 Architecture` for the full runtime topology.
- Read [Runtime](Runtime.md) for all 7 replacement groups, exact decision predicates, state lifecycle, and manual recovery.
- Use [Change guide](Change-guide.md) to locate the exact file, function, and verification checklist for any code change.

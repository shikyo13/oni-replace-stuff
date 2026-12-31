# Replace Stuff 1.0.0 development

## Configuration and compatibility

`mod.yaml:1-3` declares `staticID: "ReplaceStuff"`. `mod_info.yaml:1-3` sets `version: 1.0.0`, `minimumSupportedBuild: 737790`, and `APIVersion: 2`. No `supportedContent` field appears (no reason recorded).

`Config/ReplaceStuffOptions.cs:6-16` declares a `[RestartRequired]` PLib singleton backed by shared `ReplaceStuff.json` (`[ConfigFile("ReplaceStuff.json", false, true)]`). `EnableBuildings` defaults to `true` and is the sole `[JsonProperty]` configured for PLib persistence (no live write verified); no replacement or patch code reads it.

Commit `61a0444` added the `[JsonIgnore]` action `OpenDiscord`. The button passes the invite constant to `UnityEngine.Application.OpenURL` (`Config/ReplaceStuffOptions.cs:18-22`). At that revision the help link in `61a0444:README.md` line 7 differed from the options link. The parent commit, `0efd94f`, already declared `EnableBuildings` and had neither the invite constant nor the action. The command `git diff 0efd94f 61a0444 -- Config/ReplaceStuffOptions.cs` shows the change.

## Build

`ReplaceStuff.sln:2-17` declares solution format version `12.00` and Visual Studio version `17` (`:2-4`) with `Debug|AnyCPU` and `Release|AnyCPU` configurations referencing `ReplaceStuff.csproj`. `ReplaceStuff.csproj:1-21` targets `net48` with C# 8.0, `GenerateAssemblyInfo=true`, `AssemblyVersion=1.0.0.0`, `FileVersion=1.0.0.0`, `Authors=ZeroTheAbsolute`, `OutputPath=bin\$(Configuration)\`, `AppendTargetFrameworkToOutputPath=false`, `DebugType=portable`, and `CopyLocalLockFileAssemblies=true`.

Path resolution (`ReplaceStuff.csproj:19`): MSBuild property `GameManaged` falls back to environment variable `ONI_MANAGED` when empty (`<GameManaged Condition="'$(GameManaged)' == ''">$(ONI_MANAGED)</GameManaged>`).
- Standalone command: `dotnet build ReplaceStuff.csproj -c Release` (with `ONI_MANAGED` set or `-p:GameManaged=...`).
- Shared workspace wrapper: `./_local/build.ps1 -Mod ReplaceStuff` (`ONIMods/_local/build.ps1:3-16`): defaults `Configuration` to `Release` (`:3`) and supplies the default Steam `Managed` path (`:4`), maps the mod key or repository name via `migration-record.json:7` (`:6-10`, which maps project names rather than choosing the game path), passes `GameManaged` to `dotnet build`, and throws on an unknown mod or failed build (`:11-16`).

`PLib` `4.24.0` and `ILRepack.Lib.MSBuild.Task` `2.0.40` use `PrivateAssets=all` (`ReplaceStuff.csproj:23-29`). `ILRepack.targets:3,9-10,14-19` runs `AfterTargets="Build"` only when `Configuration == Release`, merging `ReplaceStuff.dll` and `PLib*.dll` with `Parallel="true"` and `Internalize="true"`.

All 12 game references (`ReplaceStuff.csproj:31-78`) use `Private=false`, with versions taken from the local ONI installation:
- 5 directly referenced by compiled types: `Assembly-CSharp`, `Assembly-CSharp-firstpass`, `0Harmony`, `Newtonsoft.Json`, `UnityEngine.CoreModule`.
- 7 referenced without direct source calls: `UnityEngine.UI`, `UnityEngine.UIModule`, `UnityEngine.ImageConversionModule`, `UnityEngine.TextRenderingModule`, `UnityEngine.InputLegacyModule`, `Unity.TextMeshPro`, `UnityEngine.TextCoreFontEngineModule`.

## Staging directory packaging and permissions

`ONIMods/_local/package.ps1:4-22` enforces two stop checks before creating a directory (`:11-12`): first, it reads `_local/migration-record.json`, matches `-Mod` against either the mod key or repository name, and throws `"Unknown mod"` when `$entry.Count -ne 1` (both zero matches and multiple matches stop staging before checking for the DLL); second, it resolves the source folder and requires an existing `bin/Release/ReplaceStuff.dll` (`:9-10`, stopping if absent without rebuilding or verifying freshness). After both checks pass, it creates a UTC-stamped directory `_local/packages/oni-replace-stuff-<timestamp>` via `New-Item -ItemType Directory` (no ZIP archive), copies `ReplaceStuff.dll`, and conditionally copies `mod.yaml`, `mod_info.yaml`, `NOTICE.md`, `LICENSE`, `LICENSE.md`, `LICENSE.txt`, uppercase `Preview.png`, and any `anim` or `translations` directory (silently skipping missing optional files; `README.md` is not copied). Because Git tracks lowercase `preview.png`, case-sensitive filesystems skip the preview image unless casing is aligned.

Historical `ONIMods/_local/ReplaceStuff/publishing/Deploy.targets:1-23` (which reads `$(USERPROFILE)`, deletes stale developer files, and copies a changelog) is not imported by `ReplaceStuff.csproj`. The packager neither installs nor publishes.

The standalone repository contains no `LICENSE` file (an older portfolio README stated MIT). Third-party distribution notices remain open. Game assemblies and assets are outside the distribution.

## External PowerShell checks and predicted conflicts

External PowerShell checks live under `ONIMods/_local/ReplaceStuff/tests/` and `ONIMods/_local/tools/` (outside the standalone repository; not executed during this review, so conflicts below are static predictions rather than observed test runs). No automated runtime test suite exists.

| Check | Inputs and static prediction |
|---|---|
| `ONIMods/_local/ReplaceStuff/tests/metadata-regression.ps1:4-85` | Requires source `mod.yaml`, `mod_info.yaml`, external `workshop-description.bbcode`, and `CHANGELOG.txt` (`:11-15`), enforces lowercase `mod.yaml` (`:17-23`), and rejects legacy `workshop-description.txt` (`:25-27`). **Predicted stop order**: with earlier prerequisites met, the script stops first on missing `supportedContent: ALL` in `mod_info.yaml` (`:46-47`; expecting `ALL` does not establish DLC compatibility) and does not reach the later obsolete monorepo source-URL check at `:66` (`workshop-description.bbcode:36` already uses `oni-replace-stuff`) on that run. Support-link differences do not cause these failures. |
| `ONIMods/_local/ReplaceStuff/tests/packaging-regression.ps1:4-62` | First checks existence of source `ReplaceStuff.csproj`, `Config/ReplaceStuffOptions.cs`, and lowercase `preview.png` (`:6-11`; not the staged package directory). **Predicted stop order**: with earlier checks met, the script stops first on missing `Name="DeployMod"` inside `ReplaceStuff.csproj` (`:29-30`), so on that run it does not reach the subsequent assertions for required deploy files, stale-file cleanup, and Workshop copy exclusion (`:33-47`), shared `ReplaceStuff.json` (`:49-50`), legacy monorepo URL in `[ModInfo]` (`:53`), or `preview.png` byte read (`:57`) and PNG signature validation (`:58-62`). |
| `ONIMods/_local/ReplaceStuff/tests/patch-targets-regression.ps1:11-47` & `ONIMods/_local/tools/check-patch-targets.ps1:13-54` | Reads the installed game `Assembly-CSharp.dll` against a hard-coded list of 33 names (30 building + 3 runtime targets); does not consume the compiled mod DLL. **Gaps**: keys on simple type and method names (`check-patch-targets.ps1:23,28-30`), omitting overload signatures and namespaces, and cannot verify optional companion lookup or that patches actually installed. |

Manual in-game verification for code changes should cover: same-group and cross-group previews, rotation, floor tiles, `EnableBuildings` disabled (once wired), both companion load orders, unrelated mods using `ReplacementCandidateLayers` or `ObjectLayer.ReplacementTravelTube`, multi-cell non-anchor floor tiles, refund counts, absent `KAnimGraphTileVisualizer`, and `SimCellOccupier.DestroySelf` callback when the captured object is null.

## Change history

| Date | Revision | Scope |
|---|---|---|
| March 2, 2026 | `8594ba2` | Consolidation under `ReplaceStuff` |
| April 13-14, 2026 | `6296e4f`, `df5efe4` | `net48` target and PLib ILRepack merge integration |
| July 2-8, 2026 | `6e535b8`, `301ae40`, `fef2dfd` | Airlock naming, Workshop metadata, and target import |
| September 13, 2026 | `26f9ba4`, `c7de0e9`, `4211a6d`, `33b20a7` | Standalone repository layout, `preview.png`, and source URL update |
| December 19-20, 2026 | `0efd94f`, `61a0444` | Hosted help text (hosted options file) and local `OpenDiscord` options action |

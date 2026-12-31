# Replace Stuff 1.0.0

Replace Stuff (`staticID: "ReplaceStuff"`, `APIVersion: 2`, `minimumSupportedBuild: 737790`, revision `61a0444`) adds 7 building replacement groups (15 vanilla building configurations plus optional runtime patching for 1 modded airlock door) to Oxygen Not Included's native replacement pipeline. When an incoming preview result is `true` and `ReplacementCandidateLayers` is non-empty, it vetoes the build preview if a candidate is missing or `CanReplace` returns `false` (`Patches/BuildToolPatches.cs:25-36`); it draws an `"Replacing <old> → <new>"` (U+2192) hover shadow bar when all 6 hover prerequisites pass (`UI/ReplaceToolTip.cs:20-55`); and when multi-cell replacements complete, it conditionally requests a material refund (only if `Deconstructable` is present, `Patches/ConstructionPatches.cs:51-53`) and requests removal of qualifying non-anchor `GameTags.FloorTiles` objects (`Patches/ConstructionPatches.cs:35-72`).

## Key operational caveats

- **Unread gameplay toggle**: `Config/ReplaceStuffOptions.cs:7,12-16` declares `EnableBuildings` (`default: true`, `[RestartRequired]`, with `[ConfigFile("ReplaceStuff.json", false, true)]` and `[JsonProperty]` requesting PLib shared JSON persistence; no live write was verified), but no replacement or patch code reads it. Disabling it in Mod Options does not disable replacement; disable the mod in ONI's Mods menu instead.
- **Optional companion airlock**: Integration with `FastInsulatedSelfSealingAirLock.FastInsulatedDoorConfig` relies on `AccessTools.TypeByName` during `ReplaceStuffMod.OnLoad` (`Core/ReplaceStuffMod.cs:32-49`) with no retry in `OnAllModsLoaded` and no log on miss. Its two method lookups (`CreateBuildingDef` and `DoPostConfigureComplete`) are independent, permitting zero, either one, or both postfixes.
- **Separate reachability mod**: Build Through is a separate mod for errand reachability and is not required by Replace Stuff.

## Bug report checklist

Include both building names, orientation, covered cells, active mods (including `FastInsulatedSelfSealingAirLock` or any other replacement mod), ONI build number, and the stage where the fault occurred. Preview veto (`Patches/BuildToolPatches.cs`), hover tooltip (`UI/ReplaceToolTip.cs`), and non-anchor tile refund/deletion (`Patches/ConstructionPatches.cs`) are independent hooks.

[Index](Navigation.md) | [Getting started](Getting-started.md) | [Runtime](Runtime.md) | [Change guide](Change-guide.md) | [Development](Development.md) | [Architecture](Architecture.drawio)

# Replace Stuff 1.0.0 change guide

## Where to change what

| Change goal | Primary file, symbol and lines | Also touch | Proposed verification |
|---|---|---|---|
| Make `EnableBuildings` actually toggle replacement | `Core/ReplaceStuffMod.cs:20-26`, `Patches/BuildingConfigPatches.cs:31-42`, `Patches/BuildToolPatches.cs:22-37`, `Patches/ConstructionPatches.cs:19-74`, `UI/ReplaceToolTip.cs:18-55` | `Config/ReplaceStuffOptions.cs:12-16` | Build Release; set `EnableBuildings = false`, restart ONI, verify all 7 groups, previews, hover bar, and non-anchor cleanup are inactive. |
| Add a vanilla building to an existing or new group | `Patches/BuildingConfigPatches.cs:20-26` (if new `static readonly Tag`) and add paired `CreateBuildingDef` + `DoPostConfigureComplete` postfix classes (`:44-236`) | `ONIMods/_local/ReplaceStuff/tests/patch-targets-regression.ps1`, `ONIMods/_local/ReplaceStuff/workshop-description.bbcode` | Run `patch-targets-regression.ps1`; build Release; test bidirectional same-group replacement and cross-group preview veto in ONI. |
| Add another companion door or address load-order sensitivity | `Core/ReplaceStuffMod.cs` -> `PatchModdedDoors` / `TryPatchDoor` (`:28-50`) | Consider overriding `OnAllModsLoaded` and logging when only 1 of 2 methods matches | Test in ONI with companion mod enabled (both load orders) and disabled. |
| Scope preview guard to Replace Stuff defs only | `Patches/BuildToolPatches.cs:29-36` (check `ReplacementTags` for `ReplaceStuff_*` tags) | `Patches/BuildingConfigPatches.cs:28-29,35` (allocate per-def `List<ObjectLayer>` instead of shared list) | Test Replace Stuff groups alongside another mod that sets `ReplacementCandidateLayers`. |
| Change hover tooltip text, localization, or null safety | `UI/ReplaceToolTip.cs:18-55` (add `Camera.main` and `HoverTextScreen.Instance` null checks; filter for `ReplaceStuff_*` tags if excluding travel tubes) | None | Hover over pending furniture replacement, normal tile replacement, and vanilla travel-tube replacement in ONI. |
| Harden multi-cell cleanup filtering, refunds, or null guards | `Patches/ConstructionPatches.cs:19-74` (null-check `building.PlacementCells`, verify candidate scoping, handle missing `Deconstructable`) | None | Replace 2+ floor tiles with a 1x2 door and a 2x3 building; verify refunded mass, solid sim cell clearance, and zero orphaned tiles. |
| Reconcile `supportedContent`, support-link mismatch, preview casing, or obsolete regression checks | `mod_info.yaml:1-3`, `Config/ReplaceStuffOptions.cs:18`, `61a0444:README.md` line 7 | `ONIMods/_local/package.ps1:14`, `ONIMods/_local/ReplaceStuff/tests/metadata-regression.ps1`, `packaging-regression.ps1` | Test base game and DLC compatibility before adding `supportedContent`; resolve obsolete `DeployMod`/monorepo checks separately from support-link consistency. |

## Code map (6 compiled C# files + 1 historical revision)

| File | Symbol | Lines | Role / Harmony target |
|---|---|---|---|
| `Core/ReplaceStuffMod.cs` | `ReplaceStuffMod.OnLoad(Harmony)` | `20-26` | `KMod.UserMod2` entry point: delegates to `base.OnLoad(harmony)`, calls `PUtil.InitLibrary`, `POptions.RegisterOptions`, `PatchModdedDoors` |
| `Core/ReplaceStuffMod.cs` | `PatchModdedDoors`, `TryPatchDoor` | `28-50` | Reflection lookup via `AccessTools.TypeByName` for `FastInsulatedSelfSealingAirLock.FastInsulatedDoorConfig`; independently patches `CreateBuildingDef` and `DoPostConfigureComplete` if resolved |
| `Core/ReplaceStuffMod.cs` | `DoorDef_Postfix`, `DoorTag_Postfix` | `52-60` | Forwarding postfixes calling `BuildingConfigPatches.InjectReplacementConfig` and `InjectReplacementTag` using `DoorTag` |
| `Config/ReplaceStuffOptions.cs` | `ReplaceStuffOptions` | `6-23` | `[ConfigFile("ReplaceStuff.json", false, true)]`, `[ModInfo]`, `[RestartRequired]`, unread `EnableBuildings`, local `OpenDiscord` (`:18-22`) |
| `Patches/BuildingConfigPatches.cs` | 7 `static readonly Tag` fields & `BuildingCandidateLayers` | `20-29` | `BedTag`, `internal DoorTag`, `Generator2x2Tag`, `Generator4x3Tag`, `StorageTag`, `ToiletTag`, `WashStationTag`; shared `{ ObjectLayer.Building }` |
| `Patches/BuildingConfigPatches.cs` | `InjectReplacementConfig`, `InjectReplacementTag` | `31-42` | Sets `Replaceable`, `ReplacementLayer = ReplacementTravelTube`, `ReplacementCandidateLayers`, per-def `ReplacementTags`, and `KPrefabID.AddTag` |
| `Patches/BuildingConfigPatches.cs` | 30 nested `*_Patch` / `*_Tag_Patch` classes | `46-236` | Declared postfixes on `CreateBuildingDef` and `DoPostConfigureComplete` for 15 vanilla building configs |
| `Patches/BuildToolPatches.cs` | `BuildingDef_IsValidReplaceLocation_Patch.Postfix` | `18-38` | `[HarmonyPatch(typeof(BuildingDef), "IsValidReplaceLocation", new[] { typeof(Vector3), typeof(Orientation), typeof(ObjectLayer), typeof(ObjectLayer) })]` |
| `Patches/ConstructionPatches.cs` | `Constructable_OnCompleteWork_Patch.Postfix` | `16-76` | `[HarmonyPatch(typeof(Constructable), "OnCompleteWork")]` (protected method matched by string name) |
| `UI/ReplaceToolTip.cs` | `SelectToolHoverTextCard_UpdateHoverElements_Patch.Postfix` | `15-57` | `[HarmonyPatch(typeof(SelectToolHoverTextCard), "UpdateHoverElements")]` |
| `0efd94f:Config/ReplaceStuffOptions.cs` (Git history) | `ReplaceStuffOptions` | `6-18` | The parent of `61a0444` declares `EnableBuildings` and predates `DiscordUrl` and `OpenDiscord`. |

## Dependencies

### Internal modules vs host discovery (acyclic, zero cycles)

- **Direct code calls**:
  - `Core/ReplaceStuffMod.cs:24` passes `typeof(Config.ReplaceStuffOptions)` to `POptions.RegisterOptions` (no module reads `EnableBuildings`).
  - `Core/ReplaceStuffMod.cs:7,54,59` calls `BuildingConfigPatches.InjectReplacementConfig` / `InjectReplacementTag` and reads `internal DoorTag`.
- **Host / Harmony attribute discovery (NOT direct calls from `ReplaceStuffMod`)**:
  - `Core/ReplaceStuffMod.cs:22` calls `base.OnLoad(harmony)` (`KMod.UserMod2`), through which the ONI host loader and `0Harmony` discover the 33 declared `[HarmonyPatch]` targets in `Patches/BuildingConfigPatches.cs`, `Patches/BuildToolPatches.cs`, `Patches/ConstructionPatches.cs`, and `UI/ReplaceToolTip.cs` (whether each target successfully installs is host-dependent and not verified by static source).
- **Optional runtime reflection link**:
  - `Core/ReplaceStuffMod.cs:32,37-49` queries `AccessTools.TypeByName("FastInsulatedSelfSealingAirLock.FastInsulatedDoorConfig")` and conditionally calls `harmony.Patch` up to twice (0, 1, or 2 requests; actual installation is host-dependent; zero compile-time reference).

### External NuGet packages (`ReplaceStuff.csproj:23-29`)

| Package | Version | Assets | Usage |
|---|---|---|---|
| `PLib` | `4.24.0` | `PrivateAssets=all` (merged & internalized in Release by `ILRepack.targets:3-19`) | `PUtil.InitLibrary()`, `POptions.RegisterOptions` (`Core/ReplaceStuffMod.cs:5-6,23-24`); `SingletonOptions<T>`, `[ConfigFile]`, `[ModInfo]`, `[RestartRequired]`, `[Option]` (`Config/ReplaceStuffOptions.cs:2,7-20`) |
| `ILRepack.Lib.MSBuild.Task` | `2.0.40` | `PrivateAssets=all` | Release-only assembly merge via auto-imported `ILRepack.targets:3-19` |

### External game assemblies (`ReplaceStuff.csproj:31-78`, `Private=false`, versions from ONI install)

- **Directly referenced by compiled C# types (5, verified from Release DLL TypeRef metadata)**:
  - `Assembly-CSharp`: `KMod.UserMod2`, `BuildingDef`, `ObjectLayer`, `GameTags`, 15 `*Config` types, `Orientation`, `Grid`, `Constructable`, `WorkerBase`, `Building`, `Deconstructable`, `KAnimGraphTileVisualizer`, `SimCellOccupier`, `SelectToolHoverTextCard`, `BuildingComplete`, `HoverTextScreen`
  - `Assembly-CSharp-firstpass`: TypeRef types `KPrefabID`, `Tag`, `TagManager`, `KInputManager` (separate from TypeRef types, source also calls the `DeleteObject()` extension method in `Patches/ConstructionPatches.cs:67,72`)
  - `0Harmony`: `Harmony`, `[HarmonyPatch]`, `HarmonyMethod`, `AccessTools`
  - `Newtonsoft.Json`: `[JsonObject]`, `MemberSerialization.OptIn`, `[JsonProperty]`, `[JsonIgnore]`
  - `UnityEngine.CoreModule`: `GameObject`, `Vector3`, `Camera`, `Application.OpenURL`
- **Referenced without direct source calls (7)**: `UnityEngine.UI`, `UnityEngine.UIModule`, `UnityEngine.ImageConversionModule`, `UnityEngine.TextRenderingModule`, `UnityEngine.InputLegacyModule`, `Unity.TextMeshPro`, `UnityEngine.TextCoreFontEngineModule` (no reason recorded).

## Coupled invariants

- Every building added to a replacement group MUST receive both `CreateBuildingDef` (`InjectReplacementConfig`) and `DoPostConfigureComplete` (`InjectReplacementTag`) postfixes; patching only one risks asymmetric replacement behavior (its exact in-game effect was not measured).
- `BuildingConfigPatches.cs:34` (`ObjectLayer.ReplacementTravelTube`) and `UI/ReplaceToolTip.cs:26` (`ObjectLayer.ReplacementTravelTube`) must stay on the same layer, or the hover shadow bar will stop matching pending replacements.
- `BuildingConfigPatches.cs:36` (`GameTags.FloorTiles`) and `Patches/ConstructionPatches.cs:47` (`HasTag(GameTags.FloorTiles)`) are coupled for multi-cell placement over floor tiles.

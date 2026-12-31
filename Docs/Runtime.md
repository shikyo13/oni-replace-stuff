# Replace Stuff 1.0.0 runtime

## Replacement groups and tag injection

Replace Stuff extends Oxygen Not Included's native replacement system through two Harmony postfixes per built-in configuration (`Patches/BuildingConfigPatches.cs:19-236`):

1. `CreateBuildingDef` Postfix calls `InjectReplacementConfig(BuildingDef def, Tag groupTag)` (`:31-37`):
   - `def.Replaceable = true;` (`:33`)
   - `def.ReplacementLayer = ObjectLayer.ReplacementTravelTube;` (`:34`)
   - `def.ReplacementCandidateLayers = BuildingCandidateLayers;` (`:35`, shared `private static readonly List<ObjectLayer> { ObjectLayer.Building }` declared at `:28-29`)
   - `def.ReplacementTags = new List<Tag> { groupTag, GameTags.FloorTiles };` (`:36`, a separate `List<Tag>` instance per injected definition)
2. `DoPostConfigureComplete` Postfix calls `InjectReplacementTag(GameObject go, Tag groupTag)` (`:39-42`):
   - `go.GetComponent<KPrefabID>().AddTag(groupTag);` (`:41`, unchecked null dereference if `KPrefabID` is absent)

| Group | `static readonly Tag` field (`BuildingConfigPatches.cs:20-26`) | Intended size (comment) | Configurations (omitting `Config` suffix) | Source lines |
|---|---|---|---|---|
| Bed | `ReplaceStuff_Bed` (`:20`) | 2x2 | `Bed`, `LadderBed` | `44-68` |
| Door | `ReplaceStuff_Door` (`:21`, `internal`) | 1x2 | `Door`, `ManualPressureDoor`, `PressureDoor` (+ optional `FastInsulatedDoorConfig`) | `70-106` (+ `Core/ReplaceStuffMod.cs:32-60`) |
| Generator2x2 | `ReplaceStuff_Generator2x2` (`:22`) | 2x2 | `ManualGenerator`, `WoodGasGenerator` | `108-132` |
| Generator4x3 | `ReplaceStuff_Generator4x3` (`:23`) | 4x3 | `HydrogenGenerator`, `MethaneGenerator` | `134-158` |
| Storage | `ReplaceStuff_Storage` (`:24`) | 1x2 | `StorageLocker`, `StorageLockerSmart` | `160-184` |
| Toilet | `ReplaceStuff_Toilet` (`:25`) | 2x3 | `Outhouse`, `FlushToilet` | `186-210` |
| WashStation | `ReplaceStuff_WashStation` (`:26`) | 2x3 | `WashBasin`, `WashSink` (note: `workshop-description.bbcode:18` says "Hand Sanitizer", which does not match `WashSinkConfig`) | `212-236` |

These 15 vanilla configurations declare 30 attribute-driven Harmony targets; the 3 vanilla door configurations run independently of optional companion detection. Fixed grouping expresses design intent for dimensions without any runtime check of `WidthInCells`, `HeightInCells`, or rotated footprints; actual eligibility also depends on `GameTags.FloorTiles`, the candidate lookup, and native `CanReplace`. Because `BuildingCandidateLayers` (`:28-29`) is assigned by reference (`:35`), an in-place mutation affects every definition still holding that shared list (including the companion if `CreateBuildingDef` patching succeeded), while reassigning the field on one `BuildingDef` does not affect the others.

## Mod startup and optional door integration

`ReplaceStuffMod.OnLoad(Harmony harmony)` (`Core/ReplaceStuffMod.cs:20-26`) executes in order:
1. `base.OnLoad(harmony)` (`:22`): delegates to `KMod.UserMod2.OnLoad`, where the host loader discovers and patches the assembly's 33 declared `[HarmonyPatch]` targets (30 config, 1 preview, 1 completion, 1 tooltip; whether every patch installs depends on the host game assemblies).
2. `PUtil.InitLibrary()` (`:23`) and `new POptions().RegisterOptions(this, typeof(Config.ReplaceStuffOptions))` (`:24`). `EnableBuildings` (`Config/ReplaceStuffOptions.cs:16`) is never read by any patch.
3. `PatchModdedDoors(harmony)` (`:25,28-33`) -> `TryPatchDoor(harmony, "FastInsulatedSelfSealingAirLock.FastInsulatedDoorConfig")` (`:32,35-50`):
   - Queries `AccessTools.TypeByName(typeName)` (`:37`) using the fully qualified namespace. If `configType == null` (`:38-39`), returns silently with no retry and no log.
   - Independently resolves `CreateBuildingDef` (`:41`) and `DoPostConfigureComplete` (`:42`). The two separate checks `if (createDef != null)` (`:44`) and `if (postConfig != null)` (`:47`) permit four combinations: zero, either one alone, or both Harmony postfixes (`DoorDef_Postfix` at `:52-55` for definition config; `DoorTag_Postfix` at `:57-60` for completed prefab tag).
   - Companion source (`Buildings/FastInsulatedDoorConfig.cs:6-12,97-104`) declares the matching namespace and both target methods; availability during `OnLoad` lookup remains a separate runtime load-order question.

## Build preview veto decisions

`BuildToolPatches` (`Patches/BuildToolPatches.cs:18-38`) postfixes `BuildingDef.IsValidReplaceLocation(Vector3, Orientation, ObjectLayer, ObjectLayer)` as a veto-only guard (it can force `__result = false`, never `true`, and creates or cancels no orders):
1. `if (!__result) return;` (`:25-26`): preserves incoming `false`.
2. `if (__instance.ReplacementCandidateLayers == null || __instance.ReplacementCandidateLayers.Count == 0) return;` (`:29-30`): preserves incoming `true` whenever candidate layers are null or empty (standard definition status is never tested).
3. `int cell = Grid.PosToCell(pos); var candidate = __instance.GetReplacementCandidate(cell);` (`:33-34`). `if (candidate == null || !__instance.CanReplace(candidate)) __result = false;` (`:35-36`): short-circuits on null `candidate` (bypassing `CanReplace`), or vetoes when native `CanReplace` returns `false`. No direct group-tag comparison runs here; an unrelated definition with non-empty `ReplacementCandidateLayers` also reaches this guard.

## Hover tooltip decisions

`ReplaceToolTip.SelectToolHoverTextCard_UpdateHoverElements_Patch` (`UI/ReplaceToolTip.cs:15-57`) postfixes `SelectToolHoverTextCard.UpdateHoverElements`. It computes `int cell = Grid.PosToCell(Camera.main.ScreenToWorldPoint(KInputManager.GetMousePos()))` (`:20`) and checks 6 sequential short-circuit gates before drawing:
1. `Grid.IsValidCell(cell)` (`:21-22`)
2. `go = Grid.Objects[cell, (int)ObjectLayer.ReplacementTravelTube]` non-null (`:26-28`; note that the comment at `:24-25` inaccurately says "on the Building layer")
3. `constructable = go.GetComponent<Constructable>()` non-null and `constructable.IsReplacementTile == true` (`:30-32`)
4. `newDef = go.GetComponent<Building>()?.Def` non-null (`:34-36`)
5. `candidate = newDef.GetReplacementCandidate(cell)` non-null (`:39-41`)
6. `oldDef = candidate.GetComponent<BuildingComplete>()?.Def` non-null (`:43-45`)

When all 6 pass, lines `:47-55` call `HoverTextScreen.Instance.BeginDrawing()` (`:47`), `BeginShadowBar()` (`:48`), `DrawText($"Replacing {oldDef.Name} → {newDef.Name}", __instance.Styles_BodyText.Standard)` (`:50-52`, using U+2192), `EndShadowBar()` (`:54`), and `EndDrawing()` (`:55`).

**Fragilities**: Neither `Camera.main` (`:20`) nor `HoverTextScreen.Instance` (`:47`) is null-checked. Because gate 2 reads `ObjectLayer.ReplacementTravelTube` without checking for a `ReplaceStuff_*` tag, other replacements using that layer can reach the subsequent guards (a tooltip still requires all 6 gates to pass).

## Multi-cell completion cleanup and lifecycle

`ConstructionPatches` (`Patches/ConstructionPatches.cs:16-76`) postfixes protected `Constructable.OnCompleteWork(WorkerBase worker)` because the mod author notes ONI replaces only the anchor cell (`:9`).

Outer guards (`:21-33`):
1. `if (!__instance.IsReplacementTile) return;` (`:21-22`)
2. `var building = __instance.GetComponent<Building>(); if (building == null) return;` (`:24-26`; returns without proving vanilla performed cleanup)
3. `int anchorCell = Grid.PosToCell(__instance.transform.GetPosition()); int[] cells = building.PlacementCells;` (`:28-29`); `if (cells.Length <= 1) return;` (`:32-33`, `PlacementCells` is not null-checked)

Per-cell loop (`foreach (int cell in cells)`, `:35-73`):
1. `if (cell == anchorCell) continue;` (`:37-38`)
2. `GameObject tileObj = Grid.Objects[cell, (int)ObjectLayer.Building]; if (tileObj == null) continue;` (`:41-43`)
3. `var tilePrefabID = tileObj.GetComponent<KPrefabID>(); if (tilePrefabID == null || !tilePrefabID.HasTag(GameTags.FloorTiles)) continue;` (`:46-48`; skips an occupant lacking `KPrefabID` before `HasTag` runs, and skips any prefab without `GameTags.FloorTiles`; no test ties the tile to the original order or an injected group)
4. Optional refund: `var deconstructable = tileObj.GetComponent<Deconstructable>(); if (deconstructable != null) deconstructable.SpawnItemsFromConstruction(worker);` (`:51-53`; absent `Deconstructable` skips only the refund and continues to step 5)
5. Optional visualizer flag: `var tileVis = tileObj.GetComponent<KAnimGraphTileVisualizer>(); if (tileVis != null) tileVis.skipCleanup = true;` (`:56-58`; absent visualizer skips only the flag and continues to step 6)
6. Removal request (`:61-72`): if `tileObj.GetComponent<SimCellOccupier>()` is non-null (`:61-62`), calls `simCell.DestroySelf(delegate { if (tileObj != null) tileObj.DeleteObject(); });` (`:64-68`, a null captured `tileObj` skips `DeleteObject`, and the loop resumes when `DestroySelf` returns with neither immediate advancement nor callback timing guaranteed by mod code); otherwise calls `tileObj.DeleteObject()` directly (`:72`). Every skip, `DestroySelf` return, and direct `DeleteObject` call advances to the next cell until `cells` is exhausted.

## State and storage inventory

| State / storage item | Owner | Persistence & scope | Lifecycle / notes |
|---|---|---|---|
| 7 `static readonly Tag` fields | `BuildingConfigPatches` (`:20-26`) | Volatile in-memory | Initialized via `TagManager.Create`; `DoorTag` is `internal` for `ReplaceStuffMod` (`:54,59`). |
| `BuildingCandidateLayers` | `BuildingConfigPatches` (`:28-29`) | Volatile in-memory | Single shared `List<ObjectLayer> { ObjectLayer.Building }` referenced by injected `BuildingDef`s still pointing to it. |
| Mutated `BuildingDef` & `KPrefabID` | ONI `Assets` | Re-applied on launch when host loading and callbacks succeed; no custom save schema | Pending ghosts occupy `ObjectLayer.ReplacementTravelTube`; order creation, cancellation, and building placement are host engine behavior outside these hooks. |
| `ReplaceStuffOptions.Instance` | `ReplaceStuffOptions` (`Config/ReplaceStuffOptions.cs:6-23`) | PLib shared JSON (`ReplaceStuff.json`) | Single `[JsonProperty]` `EnableBuildings = true` configured for PLib persistence (live write unverified; unread by replacement logic). |
| `mod.yaml`, `mod_info.yaml`, `preview.png` | ONI `KMod` loader | Static files in mod folder | `staticID: "ReplaceStuff"`, `version: 1.0.0`, `minimumSupportedBuild: 737790`, `APIVersion: 2`. |

## Recorded design rationale and undocumented choices

Recorded in `ONIMods/_local/docs/tier2-replacestuff-design.md` and code comments:
- **`ReplacementLayer = ObjectLayer.ReplacementTravelTube`** (`tier2-replacestuff-design.md:34,66`, `BuildToolPatches.cs:9-10`): using `ObjectLayer.Building` caused vanilla's `IsReplacementLayerOccupied` to block ghost placement.
- **`DoPostConfigureComplete` instead of `ConfigureBuildingTemplate`** (`tier2-replacestuff-design.md:65`): 6 vanilla building configs do not override `ConfigureBuildingTemplate`.
- **`GameTags.FloorTiles` in every group's `ReplacementTags`** (`tier2-replacestuff-design.md:37`): lets vanilla `TryReplaceTile(replace_tile: true)` exempt overlapped floor tiles from `IsAreaClear`.
- **Fixed groups instead of runtime dimension checks** (`tier2-replacestuff-design.md:36`): design intent to align footprints by static grouping without runtime size checks.
- **String `"OnCompleteWork"` instead of `nameof()`** (`tier2-replacestuff-design.md:67`): `Constructable.OnCompleteWork` is `protected`.
- **Piggybacking vanilla swap without custom temperature transfer or structural blocking** (`tier2-replacestuff-design.md:58-61`): intended to avoid empty-cell fluid rush and rely on native thermal behavior.
- **Shared PLib config storage** (`packaging-regression.ps1:49-50`, `migration-record.json:16`): intended to protect user settings during Workshop updates (`packaging-regression.ps1:49-50` checks the `[ConfigFile]` attribute statically rather than running a live update).

No reason recorded in repository or notes for:
- `EnableBuildings` having no runtime reader (`Config/ReplaceStuffOptions.cs:12-16`).
- 7 extra Unity UI / TextMeshPro assembly references in `ReplaceStuff.csproj:51-78`.
- Omission of `supportedContent` in `mod_info.yaml:1-3`.
- At commit `61a0444`, the invite in `Config/ReplaceStuffOptions.cs` line 18 differed from the help link in `61a0444:README.md` line 7.

## Failure modes and manual recovery

- **Unscoped multi-cell cleanup**: `ConstructionPatches` targets any non-anchor `GameTags.FloorTiles` object on `ObjectLayer.Building` for any multi-cell `IsReplacementTile` constructable without checking group membership or order association.
- **Delegate handoff without readback or rollback**: `SimCellOccupier.DestroySelf` receives a delegate that checks `if (tileObj != null)` before `tileObj.DeleteObject()` (`:64-68`), while the non-occupier branch calls `tileObj.DeleteObject()` directly (`:72`). Mod code contains no free-cell readback, retry, rollback, specified frame, or thread guarantee.
- **Manual recovery**: Inspect occupied cells, construction status, and dropped materials before issuing a new order. Deconstruct any remaining floor tiles or rebuild missing tiles manually; there is no mod-specific undo. Because `EnableBuildings` is unread, disable the mod in ONI's Mods menu and restart to turn replacement off.

# Replace Stuff 1.0.0 documentation index

## Source versions

The hosted source at `0efd94f` has no in-game Discord button. The development reference at `61a0444` adds `OpenDiscord` in the options class. The other source files are identical. Configuration citations for the button refer to the development revision.

## 5-minute entry (reading order)

1. Read [Overview](Project-overview.md) (30 s) for mod scope, the unread `EnableBuildings` option caveat, and optional companion airlock patching.
2. Read [Getting started](Getting-started.md) (1 min) for prerequisites, build and staging commands, `ONI_MANAGED` configuration, and shared PLib storage details.
3. Open [Architecture](Architecture.drawio), tab `00 Architecture` (1 min) to inspect how `ReplaceStuff.dll` integrates with ONI's native replacement pipeline, then tab `01 Replacement Groups & Tag Matrix` (1 min) for all 7 groups, 15 vanilla configs, and optional companion patching.
4. Walk tabs `02 Load & Placement Sequence` and `03 Hover & Completion Sequence` (1 min) to trace mod load, asset injection, preview veto, hover tooltip rendering, and multi-cell tile cleanup.
5. Before modifying code, check [Runtime](Runtime.md), tab `06 Failure Modes & Fragility Map`, [Change guide](Change-guide.md), and [Development](Development.md).

## Documentation set

| Document | Scope and status |
|---|---|
| [Overview](Project-overview.md) | Summary of replacement behavior, unread `EnableBuildings` option warning, optional companion dependency, and bug-report fields. |
| [Getting started](Getting-started.md) | Newcomer entry guide: build prerequisites, `ONI_MANAGED` / `GameManaged`, standalone and workspace commands, Release ILRepack output, staging directory behavior, and runtime options. |
| [Runtime](Runtime.md) | End-to-end runtime hooks, 7 replacement groups, exact decision predicates, state/storage, recorded design rationale, failure modes, and manual recovery. |
| [Change guide](Change-guide.md) | Code map of all 6 compiled C# files and 33 declared Harmony targets, acyclic dependency tables, "Where to change what" lookup table, and coupled invariants. |
| [Development](Development.md) | Manifests, build configuration, Release-only ILRepack, staging directory behavior, external PowerShell checks (predicted conflicts), and Git revision history. |
| [Architecture](Architecture.drawio) | 8-tab dark-mode (`adaptiveColors="none"`) editable draw.io diagram set covering system context, tag matrix, load/runtime sequences, decision trees, cleanup lifecycle, fragility clusters, and build/test inputs. |

## Source references

The source revision is `61a0444`. The Git notation `revision:path` identifies the version of a file stored in a commit. For example, `git show 61a0444:README.md` displays the help text referenced by the support-link comparison. Paths beginning with `_local/` refer to the parent ONIMods workspace. Those scripts and historical Workshop files are external to this repository.

## Historical document corrections

- `_local/ReplaceStuff/CHANGELOG.txt:5-10` accurately notes 7 replacement groups and hover tooltip support, while `EnableBuildings` has no runtime reader.
- `_local/ReplaceStuff/workshop-description.bbcode:9-36` lists "Hand Sanitizer" (`:18`), whereas `Patches/BuildingConfigPatches.cs:212-236` patches `WashBasinConfig` and `WashSinkConfig` (Sink). The Workshop text also actively claims a same-frame swap (`:23`), automatic return of materials (`:24`), a working toggle via PLib mod options (`:28`), and base-game/DLC support through `supportedContent: ALL` (`:32`), whereas `mod_info.yaml:1-3` omits `supportedContent`, material refunds require `Deconstructable` (`Patches/ConstructionPatches.cs:51-53`), solid tiles use the `SimCellOccupier.DestroySelf` delegate without a frame guarantee (`:62-68`), and `EnableBuildings` has no runtime reader in replacement code (`Config/ReplaceStuffOptions.cs:12-16`).
- Group membership is fixed by config-type tag assignment and always includes `GameTags.FloorTiles` (`Patches/BuildingConfigPatches.cs:36`).
- The previous options file is available from Git as `0efd94f:Config/ReplaceStuffOptions.cs`. That revision declares `EnableBuildings`. Commit `61a0444` added the invite constant and the `OpenDiscord` action.

## Diagram coverage and kind selection

| Tab | Diagram kind | Why this kind fits this subject | Primary source coverage |
|---|---|---|---|
| `00 Architecture` | Zoned system context and integration map | Shows host boundaries (ONI runtime, `ReplaceStuff.dll`, optional companion, manifests/JSON, external support action) and direct links to detail tabs. | `Core/ReplaceStuffMod.cs`, `Config/ReplaceStuffOptions.cs`, `Patches/*.cs`, `UI/ReplaceToolTip.cs`, `ReplaceStuff.csproj`, `ILRepack.targets`, `mod.yaml`, `mod_info.yaml`, `61a0444:README.md` |
| `01 Replacement Groups & Tag Matrix` | 3-column data and tag-mapping matrix | Maps 7 `ReplaceStuff_*` static readonly tags cleanly to 15 vanilla configs (with independent paths for the 3 vanilla doors) and optional companion patching. | `Patches/BuildingConfigPatches.cs:20-236`, `Core/ReplaceStuffMod.cs:32-60` |
| `02 Load & Placement Sequence` | Vertical-lifeline sequence diagram (3 phases) | Captures `OnLoad` base-loader delegation, AccessTools/Harmony reflection checks, per-target `*Config` asset injection callbacks (separate from `BuildingDef` and `Grid`), and `BuildingDef.IsValidReplaceLocation` preview veto with early returns. | `Core/ReplaceStuffMod.cs:20-60`, `Config/ReplaceStuffOptions.cs:6-23`, `Patches/BuildingConfigPatches.cs:31-42`, `Patches/BuildToolPatches.cs:18-38` |
| `03 Hover & Completion Sequence` | Stacked dual-scenario sequence diagram | Separates nested `SelectToolHoverTextCard_UpdateHoverElements_Patch` hover rendering (`BeginDrawing`..`EndDrawing` `:47-55`, `BeginShadowBar` at `:48`) from multi-cell completion cleanup, loop resumption after `DestroySelf`, and callback vs direct deletion. | `UI/ReplaceToolTip.cs:15-57`, `Patches/ConstructionPatches.cs:16-76` |
| `04 Preview & Tooltip Decisions` | Side-by-side dual decision trees | Exposes every short-circuit predicate in exact code order (3 veto gates in `BuildToolPatches` beside 6 sequential gates in `ReplaceToolTip`). | `Patches/BuildToolPatches.cs:18-38`, `UI/ReplaceToolTip.cs:15-57` |
| `05 Multi-Cell Cleanup & Object Lifecycle` | Split flowchart and state machine | Pairs the complete `Constructable.OnCompleteWork` outer guards and `foreach (int cell in cells)` loop (including null `KPrefabID`, skip/continue back-edges, and loop exit) with object lifecycles and callback null-check. | `Patches/ConstructionPatches.cs:16-76`, `Patches/BuildToolPatches.cs:22-37`, `UI/ReplaceToolTip.cs:26-55` |
| `06 Failure Modes & Fragility Map` | Cause-impact-recovery swimlane matrix | Separates independent fault conditions, possible consequences, and proposed manual remediation without conflating guarded refund skips with unchecked dereferences or support-link drift with regression failures. | `Config/ReplaceStuffOptions.cs:12-22`, `Core/ReplaceStuffMod.cs:28-50`, `Patches/*.cs`, `UI/ReplaceToolTip.cs:20-55`, `mod_info.yaml:1-3`, `61a0444:README.md` line 7 |
| `07 Dependencies, Build & Regression Suite` | Two-zone dependency DAG and build/test pipeline | Separates host discovery from direct code calls, shows project-wide assembly references using real repo filenames (`ReplaceStuff.csproj`, `ILRepack.targets`), shows both staging stop gates (`migration-record.json` exact-one match and existing Release DLL), and routes build, staging, and external checks to their actual inputs. | All 6 compiled C# files, `ReplaceStuff.sln`, `ReplaceStuff.csproj`, `ILRepack.targets`, `_local/build.ps1`, `_local/package.ps1`, external PowerShell scripts |

## Omitted diagram kinds

| Omitted kind | Reason omitted |
|---|---|
| Database / ER data model | No SQL database, table, or custom save-game schema exists. Persistent storage consists of one JSON boolean (`EnableBuildings` in PLib shared `ReplaceStuff.json`) and two 3-line YAML manifests (`mod.yaml`, `mod_info.yaml`). |
| Network / multi-machine deployment | Replace Stuff compiles to a single in-process `.NET 4.8` DLL loaded inside Oxygen Not Included. No sockets, HTTP endpoints, RPC services, or cross-machine links exist; the only external action is a user-clicked `UnityEngine.Application.OpenURL` call (`Config/ReplaceStuffOptions.cs:22`). |
| Standalone processes and threads | Zero child processes, background threads, or locks exist in mod code. The single delegate handoff (`SimCellOccupier.DestroySelf` at `Patches/ConstructionPatches.cs:64-68`) is shown on tabs `03` and `05`. |

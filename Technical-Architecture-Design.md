Technical Architecture

## Purpose

Goose is a Space Engineers Programmable Block script that manages inventory across connected cargo containers and production blocks on a grid. It sorts items into role-tagged containers, fills reactors and gas generators, feeds refineries, queues assembler crafts, and reports status on LCD surfaces. This document defines the **architecture** that supports those features. Per-subsystem feature specifications will be produced separately.

---

## 1. Architectural Principles

- **Bounded per-tick work.** Any step must be able to pause and resume. No step is allowed to assume it runs to completion in a single tick.
- **Rebuild the transient, persist the learned.** Block lists and inventory snapshots are cheap enough to reconstruct on a timer. Blueprint mappings and ore yields are not — those go to `Storage`.
- **Wrap state, iterate primitives.** Blocks that carry per-block behavior or persistent state get wrapper classes; blocks that are operated on uniformly stay as raw SE interfaces in typed lists.
- **Subsystems are partial-class files.** Each subsystem lives in its own `Program.Xxx.cs` partial so the entry-point file stays small and subsystem boundaries are visible in the file tree.
- **MyIni everywhere for configuration.** PB and per-block config under `[Goose]`. Persistent learned data under `[Goose.Learned]` in `Storage`. No bespoke text formats.
- **Degrade, don't halt.** An exception in one step logs and advances; the script keeps running the other subsystems.

---

## 2. Cycle Management

### 2.1 Update cadence

The PB runs on `Runtime.UpdateFrequency = UpdateFrequency.Update10` (one tick per ~0.167 s of sim time). A single cadence keeps the dispatcher simple. If per-tick latency becomes a problem after testing, the dispatcher is built so we can split work and display onto `Update1 + Update10` without rewriting step bodies.

### 2.2 Step-coroutine runner

Work is organized as an **ordered list of named steps**. Each step is implemented as a method returning `IEnumerator<YieldReason>` so it can pause mid-execution by yielding:

```csharp
enum YieldReason
{
    BudgetHit,       // instruction budget threshold crossed
    ChunkBoundary,   // natural seam inside a long loop
    ExternalWait,    // waiting on a game-side action (rare)
}

struct Step
{
    public string Name;
    public Func<IEnumerator<YieldReason>> Factory;
}
```

The dispatcher (`StepRunner`) holds:

- the ordered `Step[]`,
- the current step index,
- the current step's live `IEnumerator<YieldReason>` (null if the next tick starts a new step).

Each tick, `Main` calls `StepRunner.Tick()`:

1. If no live enumerator, create one from the current step's factory.
2. While within the tick's instruction budget, call `enumerator.MoveNext()`.
3. If `MoveNext` returns `false`, the step is finished — dispose, clear the enumerator, advance the step index (wrap to 0 at end of list), and optionally start the next step in the same tick if budget allows.
4. If `MoveNext` returns `true`, the step yielded — keep the enumerator, end the tick.
5. Any exception inside `MoveNext` is caught, logged with `step.Name`, the enumerator is discarded, and the step index advances. The failing step does **not** retry in a tight loop.

### 2.3 Instruction budget

A single helper governs yielding from inside step bodies:

```csharp
bool BudgetExceeded()
    => Runtime.CurrentInstructionCount > Config.InstructionBudgetFraction * Runtime.MaxInstructionCount;
```

`InstructionBudgetFraction` defaults to ~0.5 — half of what the script is allowed to consume in a tick, leaving headroom for other scripts on the same construct and for Space Engineers' own work. Step bodies call `BudgetExceeded()` at loop seams and `yield return YieldReason.BudgetHit` when it fires.

Steps may also yield at explicit chunk boundaries (e.g. every N containers processed) with `YieldReason.ChunkBoundary` even when the budget isn't stressed, so a single tick never monopolizes the schedule.

### 2.4 Step list

Order is significant — later steps depend on state produced by earlier ones. Exact grouping is a subsystem concern.

| # | Step | Subsystem | v1? |
|---|---|---|---|
| 0 | Rescan blocks if due | Discovery | ✅ |
| 1 | Parse PB config if dirty | Config | ✅ |
| 2 | Categorize containers by tag | Blocks | ✅ |
| 3 | Scan inventories into item totals | Blocks | ✅ |
| 4 | Fulfill stock container quotas | Sorting | ✅ |
| 5 | Sort generic cargo by type | Sorting | ✅ |
| 6 | Balance same-role containers | Sorting | v2+ |
| 7 | Feed refineries | Production | v2+ |
| 8 | Update assembler queues | Production | v2+ |
| 9 | Fill reactors | Production | v2+ |
| 10 | Fill gas generators & bottles | Production | v2+ |
| 11 | Render displays | Display | v2+ |
| 12 | Persist learned state if dirty | State | v2+ |

**v1 implements steps 0–5 only.** Steps 6–12 are designed-for but not yet wired into the dispatcher. The dispatcher's `StepFor(int i)` switch only maps 0–5 in v1; later versions will extend it.

The step list lives in one place (the dispatcher's init) so its order and membership are visible at a glance.

### 2.5 Error boundary

The dispatcher's try/catch around `MoveNext` is the **only** place step-level exceptions are caught. Subsystems do not need internal try/catch except when they want to suppress a specific expected failure. The logger receives step name, exception type, and message — not a stack trace (too expensive and the PB environment scrubs most frames anyway).

No "N consecutive errors → halt" behavior. Logging is enough; the user sees failures on the warnings surface and decides what to do.

---

## 3. State Management

### 3.1 Three kinds of state

| Kind | Example | Where it lives | Rebuild cadence |
|---|---|---|---|
| Transient | Block lists, inventory snapshots, per-cycle totals | Fields on `Program` (cleared & refilled) | Every cycle or every N cycles (see §3.2) |
| Config | User toggles, quotas, tags | PB CustomData `[Goose]` section, per-block CustomData `[Goose]` section | On rescan or on explicit argument trigger |
| Learned | Blueprint mappings, ore yield ratios | `Storage` under `[Goose.Learned]` | Written only when it changes |

### 3.2 Rescan policy

Block lists are cached between rescans. A rescan is triggered by:

- timer (configurable, default ~30 s of sim time),
- user argument `rescan`,
- detection of a `null` or non-valid block during a step (opportunistic).

Every access to a cached block validates `block != null && !block.Closed && block.IsSameConstructAs(Me)` before use; stale entries are dropped in place. This tolerates destroyed or detached blocks without waiting for the next scheduled rescan.

### 3.3 Config loading

`[Goose]` section on PB CustomData is parsed via `MyIni` at startup and on each rescan. Per-block config (stock container quotas, display surface roles, exclusions) is parsed when that block is first seen after a rescan. Parsing results are stored on the block's wrapper (if any) or in a side dictionary keyed by the block.

Parse failures do not abort the rescan — they log a warning for that specific block and the block is skipped.

### 3.4 Persistence

**v1: no persistence.** `Save()` is empty; no learned data is written. The design below applies to v2+ when learning ships.

`Save()` writes `Storage` once. The script also writes opportunistically when learned data changes (gated by a dirty flag so we don't serialize on every cycle). Format:

```
[Goose.Learned]
blueprint.<ItemTypeId> = <BlueprintDefinitionId>
oreyield.<OreTypeId>.<IngotTypeId> = <ratio>
```

Learned data is rebuilt over time from observation. Loss of `Storage` (server restart corruption, etc.) is not fatal — the script re-learns.

---

## 4. Block Handling

### 4.1 Targeted wrapper classes

Wrapper classes exist **only** for blocks that carry non-trivial per-block state. The rest are iterated as raw SE interfaces in typed lists.

| Wrapper | Wraps | Reason |
|---|---|---|
| `StockContainer` | `IMyTerminalBlock` with cargo inventory | Owns per-container quota list, priority, quota-template dirty state |
| `ManagedAssembler` | `IMyAssembler` | Owns learning-mode state, observed-output buffer, blueprint candidate set |
| `DisplaySurface` | `IMyTextSurface` | Owns role (status / log / autocraft / level / inventory), scroll cursor, last-draw hash |
| `ManagedRefinery` (v2, optional) | `IMyRefinery` | Only if/when ore-yield learning is implemented; until then, refineries are raw |

Wrappers hold a reference to their underlying block and a small amount of cached-across-cycles state. They do **not** own the subsystem logic — a `StockContainer` doesn't know how to run a sort cycle; the sorting step reads from and writes to `StockContainer` instances.

### 4.2 Raw typed lists

```csharp
List<IMyCargoContainer>     cargoContainers;
List<IMyReactor>            reactors;
List<IMyGasGenerator>       gasGenerators;
List<IMyGasTank>            gasTanks;
List<IMyShipConnector>      connectors;
List<IMyMechanicalConnectionBlock> mechanicals;
List<IMyRefinery>           refineries;          // until a wrapper is needed
List<IMyAssembler>          rawAssemblers;       // input to wrapper rebuild
List<IMyTextSurfaceProvider> surfaceProviders;   // input to DisplaySurface rebuild
```

Wrapper collections live alongside:

```csharp
List<StockContainer>    stockContainers;
List<ManagedAssembler>  assemblers;
List<DisplaySurface>    displaySurfaces;
```

The rescan step rebuilds raw lists via `GridTerminalSystem.GetBlocksOfType<T>` and then rebuilds wrappers from those, preserving wrapper state where the underlying block still exists (match by `EntityId`).

---

## 5. File Organization

One partial `class Program : MyGridProgram` spread across per-subsystem files.

```
Program.cs                  // constructor, Main, Save, root fields
Program.Dispatcher.cs       // StepRunner, Step, YieldReason, BudgetExceeded, step registration
Program.Discovery.cs        // block scanning, categorization, rescan
Program.Config.cs           // MyIni parsing, config object, argument dispatch
Program.State.cs            // Storage persistence for learned data
Program.Logging.cs          // action log ring buffer, warnings list
Program.Blocks.cs           // wrapper classes (StockContainer, ManagedAssembler, DisplaySurface, ...)
Program.Sorting.cs          // type-based sorting, stock-container quotas, balancing steps
Program.Production.cs       // refinery / assembler / reactor / gas generator steps
Program.Display.cs          // display rendering steps, sprite helpers
```

Each subsystem file exposes **steps** (methods matching `IEnumerator<YieldReason>` signature) that `Program.Dispatcher.cs` wires into the step list. Shared helpers (e.g. `IsExcluded(IMyTerminalBlock)`) live in whichever subsystem owns the concept, not in a generic `Utils` bucket.

MDK2's minifier will collapse this into a single file for deployment; the split is for authoring ergonomics only.

---

## 6. Tag & Configuration Conventions

Mixed: **role via tags in block names, quantitative config via `[Goose]` MyIni in CustomData.**

### 6.1 Tags on block names

**Two name-tag conventions** are used together:

- **Category tags** are bare words (no brackets) anywhere in the block's `CustomName`. They classify what items the container accepts.
- **Operator / special tags** are bracket-wrapped tokens anywhere in the name. They control script behavior on a block.

Both are matched by case-sensitive substring scan against `CustomName`.

**Category tags (v1, 11 categories — bare words):** `Ingots`, `Ores`, `Components`, `Prototech`, `Tools`, `Weapons`, `Ammo`, `Consumables`, `Ingredients`, `Meals`, `Misc`

Examples that route ingots to a container: `Cargo Ingots`, `Ingots Bin`, `Forward Ingots Storage`.

**Operator and special tags (bracketed):**
- `[Stock]` — per-container quota list in CustomData (see §6.2).
- `[P:NN]` — priority in the container name. Lower number = higher priority. `[P:01]` is highest, `[P:99]` lowest. No tag = default priority 100.
- `[Ignore]` and `[Locked]` — script does not access the block. Functionally identical in v1; `[Locked]` is the spelling players tend to use for blocks they have manually locked.
- `[Type/Subtype:Value]` (stock containers only) — inline per-item quota override, e.g. `[Ingot/Iron:100M]`. Mirrors CustomData quota grammar; takes precedence over CustomData on conflict. See §6.2.

**Display surfaces (v2+):** `[GooseStatus]`, `[GooseLog]`, `[GooseAutocraft]`, `[GooseLevel]`, `[GooseInventory]`

**Multi-category containers** (e.g. `Cargo Ingots Ores`) are added to every matching category bucket — equal treatment, first-match-wins iteration order at routing time.

**Note:** Earlier drafts of this doc proposed a 9-tag set with `[Ore]`, `[Ingot]`, etc. (singular, bracketed) and `[NoGoose]` / `[NoSort]` as exclusion tags. The 11-category plural taxonomy from the functional design supersedes that, and category tags are bare words rather than bracketed (smoke-test feedback). `[Ignore]` / `[Locked]` operator tags from the functional design replace `[NoGoose]` / `[NoSort]`.

### 6.2 `[Goose]` section in CustomData

- **PB CustomData** — master configuration. v1 keys:
  ```
  [Goose]
  rescanIntervalTicks=600
  budgetFraction=0.5
  debugLogging=false
  maxActionLogEntries=48
  maxWarningEntries=32
  Override.MyObjectBuilder_Component/SteelPlate=Misc
  ```
  `Override.<TypeId>/<SubtypeId>=<ItemCategory>` overrides the built-in classifier for a specific item.

- **Stock container CustomData** — per-item quotas. Keys are item SubtypeId; values use a single-letter suffix (case-insensitive) to choose the mode:
  ```
  [Goose]
  SteelPlate=100        ; Exact: target 100, push excess away
  Girder=50M            ; Minimum: keep at least 50, ignore excess
  InteriorPlate=200L    ; Limiter: don't add, cap at 200, push excess away
  Construction=All      ; Fill to capacity
  ```
  Suffix `M`/`m` → Minimum, `L`/`l` → Limiter, no suffix → Exact, `All` literal → All. Container priority is set via `[P:NN]` in the **block name**, not in CustomData.

  **Name-tag quota overrides.** Stock-container quotas may also be set inline in the block name using `[Type/Subtype:Value]` tokens — for example, `Cargo Stock [Stock] [Ingot/Iron:100M] [Component/SteelPlate:50]`. The value half mirrors CustomData (bare integer = Exact, `M` = Minimum, `L` = Limiter, `All` = uncapped). When a name tag and a CustomData entry both target the same item, the **name tag wins silently** — the CustomData document is left untouched and the auto-template (commented "Observed items" lines) is unaware of name tags. Whitespace inside the brackets and around the colon is tolerated. A bracketed token without both `/` and `:` is not a quota tag and is skipped silently, so `[Stock]`, `[P:NN]`, `[Ignore]`, and bare category tags don't collide. A token containing both `/` and `:` that fails to parse fires a one-shot warning.

- **Display surface CustomData** (v2+, when displays ship) — which surface index maps to which role:
  ```
  [Goose]
  surface.0 = Status
  surface.1 = Log
  ```

**Note:** Earlier drafts placed container priority in CustomData (`priority = 3`). The functional design's `[P:NN]` in-name notation supersedes that and is what v1 implements.

### 6.3 Learned data in Storage

See §3.4. Separate `[Goose.Learned]` section keeps user-facing config (CustomData) cleanly separated from machine-maintained state (`Storage`). **Not implemented in v1.**

---

## 7. Logging & Display Pipeline

### 7.1 Log channels

- **Action log** — ring buffer of the last N human-readable events (default 48). Rendered on `[GooseLog]` surfaces.
- **Warnings** — distinct list, deduplicated by message, surfaced on `[GooseStatus]` and in a section of `[GooseLog]` if present.
- **Step-failure log** — subset of warnings tagged with the failing step name (for diagnostic display).

All three are fields on `Program`, reused across cycles. The logger does not call `Echo` during normal operation; `Echo` is reserved for responses to user arguments.

### 7.2 Display rendering

`DisplaySurface` instances encapsulate one rendered role each. The display step iterates them and, for each, calls the role-specific renderer (e.g. `RenderStatus(surface)`). Renderers use a single `MySpriteDrawFrame` per surface and yield at surface boundaries so a long list of LCDs doesn't blow the budget.

Renderers are expected to be idempotent and cheap — they read from already-computed state (totals, warnings, stock container summaries) rather than recomputing.

---

## 8. Argument Dispatch

User arguments are parsed via `MyCommandLine` in `Main`. A `Dictionary<string, Action<MyCommandLine>>` maps command names to handlers. Arguments that change persistent behavior (toggles, learning triggers) update the config object and mark it dirty; the next rescan picks up the change.

Initial command surface (names tentative — subsystem specs will finalize):

- `rescan` — force an immediate rescan on the next tick
- `reset-learned` — clear `[Goose.Learned]` from Storage
- `pause` / `resume` — suspend / restart the step runner
- `debug <on|off>` — verbose logging toggle

---

## 9. Feature Coverage Summary

Architecture choices above are sized to support the following features across subsystems. Each will be specified in its own subsystem document. **v1 implements the Sorting bullets marked with ✅; the rest are designed-for but deferred to later versions.**

**Sorting**
- ✅ Type-based routing into role-tagged containers (11 categories)
- ✅ Stock containers with per-item quotas (exact / minimum / limiter / All)
- ✅ Exclusion of `[Ignore]` / `[Locked]` blocks
- ✅ Drain production-block OUTPUT inventories into category routes (refinery / assembler input is left untouched in v1)
- v2+: Balancing across same-role containers
- v2+: Cross-connector sorting via `[ALLOW]` tags

**Production**
- Refinery auto-feed (ore → refinery inventories)
- Assembler queue maintenance from autocraft quotas (assemble, disassemble, priority, hidden)
- Reactor uranium fill with per-grid-size defaults
- Gas generator ice fill with bottle-refill headroom
- Bottle refill (H₂ / O₂) via generators or tanks

**Display**
- Status dashboard (inventory totals, warnings, spinner)
- Action log with timestamps
- Autocraft quota panel (interactive via CustomData)
- Per-container fill-level panel
- Per-container inventory listing panel

**Learning**
- Blueprint discovery (pattern-guess + observational learning on tagged assemblers)
- Ore yield learning (optional; drives refinery prioritization)

**Multi-grid**
- Subgrid inclusion by default; per-connector or per-grid exclusion tags
- Multi-PB coexistence via a priority declared in PB CustomData (v2; noted but not v1)

Features not in v1 scope but not precluded by the architecture: cross-grid IGC messaging, mining-drone integration, historical metrics persistence.

---

## 10. Verification

Because SE programmable-block scripts cannot be unit-tested outside the game, verification is in-game:

1. `dotnet build Goose.csproj -c Debug` — must compile with zero warnings under `<LangVersion>6</LangVersion>`.
2. Load the built script into a PB on a test grid containing at least one of each managed block type.
3. Confirm the step runner advances through the step list (visible on `[GooseLog]`).
4. Introduce a deliberate exception in a step and confirm it logs and the dispatcher advances rather than halting.
5. Force budget exhaustion (large container count) and confirm `BudgetHit` yields appear in the log without missed work.
6. Reload the world and confirm `[Goose.Learned]` survives and is re-applied.

---

## 11. Out of Scope for This Document

- Subsystem-internal algorithms (sorting order, refinery priority, assembler queue logic)
- Display visual design (layout, color palette, font metrics)
- Exact command names and argument grammars
- Tag and role taxonomy beyond the examples given

These belong in the per-subsystem specs that follow.

---

## 12. v1 Implementation Notes

Lessons captured during v1 implementation. These are real gotchas future contributors are likely to hit.

### 12.1 Update cadence

v1 runs on `Update10` only. The §2.1 note about a possible `Update1 + Update10` split remains a future option but is not used in v1.

### 12.2 Production-block draining

`GetSortableInventory(IMyTerminalBlock)` returns `OutputInventory` for `IMyProductionBlock` (refineries, assemblers) and `GetInventory(0)` otherwise. v1 only drains the OUTPUT side. Auto-feeding refinery / assembler INPUT is a v2 feature and not implemented; sorting will not push items into a refinery's input queue.

### 12.3 Cross-connector sorting

Not implemented in v1. The script ignores `[ALLOW]` tags and treats only the local construct (per `IsSameConstructAs(Me)`) as in-scope. The functional doc's "default-off cross-connector with `[ALLOW]` opt-in" rule is preserved as v2 design intent.

### 12.4 Iterator-boundary exception swallowing

`StepRoot` consumes its child step iterators with an explicit `while (step.MoveNext()) yield return step.Current;` pump rather than `foreach`. The explicit pump keeps the outer state machine flat so exceptions inside child iterators surface to `RunOneTick`'s `try/catch`. Replacing the pump with `foreach` re-introduces the exception-swallowing failure mode observed in MDK2 reference scripts. **Don't change it.**

### 12.5 Stock-quota cold-start

`TryReadStockQuota` only resolves a quota key if `_knownSubtypes` already contains that SubtypeId, and `_knownSubtypes` is populated by the inventory-scan step from items it actually sees in inventories. Consequence: in a brand-new world with no Uranium yet placed in any inventory, a stock quota of `Uranium=100M` will be deferred (logged once) until the first time Uranium appears anywhere. v1 deliberately avoids embedding a vanilla-item table.

### 12.6 PB API gotchas

These are real PB API quirks that bit the v1 implementer; future contributors should be aware.

- **`MyFixedPoint` cast from `long` is ambiguous.** `MyFixedPoint` defines explicit operators from `int`, `float`, `double` but not from `long` directly, and the implicit `long → int / float / double` choice is ambiguous. Cast through `double` first: `(MyFixedPoint)(double)remaining`.
- **`IMyInventory.TransferItemTo` 4-argument form is ambiguous.** The signature is `bool TransferItemTo(IMyInventory destination, int sourceItemIndex, int? destItemIndex = null, bool? stackIfPossible = null, MyFixedPoint? amount = null)`. Calling `TransferItemTo(dst, i, true, amount)` (4 args) maps `true` to `int? destItemIndex`, which fails to compile (`CS1503`). Use the 5-argument form `TransferItemTo(dst, i, null, true, amount)` — `null` for `destItemIndex` means auto-place.

### 12.7 Warning eviction

`LogWarningOnce(key, msg)` adds the message to the warnings list (deduplicated by message text, with FIFO eviction at the cap). At the start of every full step cycle, `ResetOneShotWarnings` clears both the per-cycle key set AND removes the corresponding messages from the warnings list. Consequence: a warning logged via `LogWarningOnce` only stays visible while its underlying condition still triggers — once the user resolves it (e.g. by tagging a container for the missing category), the warning disappears within one cycle.

Persistent warnings (`LogError`, parse-failure messages via plain `LogWarning`) are not tracked in this set and remain visible across cycles. The two paths must use different message text (otherwise the persistent message gets evicted along with the transient one).

### 12.8 v1-deferred runtime improvements

Captured from v1 code review for v2 attention:

- `MoveAllOfType` currently returns `bool`; `TryMove` therefore performs two `GetCurrentAmount` walks (before / after) per move to recover the actual delta. Changing `MoveAllOfType`'s signature to `long moved` would let `TryMove` become a thin wrapper that needs no extra walk.
- Layer 1 of `PullItemFromSources` skips `Minimum`-mode source quotas — a `Minimum=100` source holding 200 will not donate the 100 surplus. This matches the spec ("Minimum means *don't drain below*, not *share excess*") but a one-line code comment is worth adding.
Technical Architecture

## Purpose

Goose is a Space Engineers Programmable Block script that manages inventory across connected cargo containers and production blocks on a grid. It sorts items into role-tagged containers, fills reactors and gas generators, feeds refineries, and reports status on LCD surfaces. This document defines the **architecture** that supports those features. Per-subsystem feature specifications will be produced separately.

> Scope note: Assembler queue management (autocrafting) is **out of scope** for Goose. That work lives in a separate, future script.

---

## 1. Architectural Principles

- **Bounded per-tick work.** Any step must be able to pause and resume. No step is allowed to assume it runs to completion in a single tick.
- **Rebuild the transient, persist the learned.** Block lists and inventory snapshots are cheap enough to reconstruct on a timer. Ore yields and similar learned data are not; those go to `Storage`.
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

Each tick, `Main` calls `StepRunner.Tick()`, which **pumps the work iterator repeatedly until the budget is hit** rather than running a single `MoveNext` per tick:

1. If no live enumerator, create one from the current step's factory.
2. Call `enumerator.MoveNext()`.
3. If `MoveNext` returns `false`, the step is finished: dispose, clear the enumerator, advance the step index (wrap to 0 at end of list), and end the tick (the next tick starts the next step fresh).
4. If `MoveNext` returns `true`, the step yielded: keep the enumerator. If `BudgetExceeded()` is now true, end the tick; otherwise loop back to step 2 immediately. A `YieldReason.ChunkBoundary` no longer costs a full tick of latency; only a `BudgetHit` (or hard-cap) actually ends the tick.
5. Any exception inside `MoveNext` is caught, logged with `step.Name`, the enumerator is discarded, and the step index advances. The failing step does **not** retry in a tight loop.

### 2.3 Instruction budget

A single helper governs yielding from inside step bodies:

```csharp
bool BudgetExceeded()
    => Runtime.CurrentInstructionCount > Config.InstructionBudgetFraction * Runtime.MaxInstructionCount;
```

`InstructionBudgetFraction` defaults to `0.8`, most of what the script is allowed to consume in a tick, leaving roughly 20% headroom for other scripts on the same construct and for Space Engineers' own work. Step bodies call `BudgetExceeded()` at loop seams and `yield return YieldReason.BudgetHit` when it fires. Lower it via `budgetFraction=` in PB CustomData if other scripts on the construct need more headroom.

Steps may also yield at explicit chunk boundaries (e.g. every N containers processed) with `YieldReason.ChunkBoundary` even when the budget isn't stressed, so a single tick never monopolizes the schedule.

### 2.4 Step list

Order is significant; later steps depend on state produced by earlier ones. Exact grouping is a subsystem concern.

| # | Step | Subsystem | v1? |
|---|---|---|---|
| 0 | Rescan blocks if due | Discovery | ✅ |
| 1 | Parse PB config if dirty | Config | ✅ |
| 2 | Categorize containers by tag | Blocks | ✅ |
| 3 | Probe consumer kind (reactors / gas / weapons) | Balancer | ✅ |
| 4 | Scan inventories into item totals | Blocks | ✅ |
| 5 | Fulfill stock container quotas | Sorting | ✅ |
| 6 | Sort generic cargo by type | Sorting | ✅ |
| 7 | Balance consumer blocks (Uranium fill, Ice fill, ammo fill) | Balancer | ✅ |
| 8 | Balance same-role generic containers (opt-in via `enableSameRoleBalancing`) | Sorting | ✅ |
| 9 | Feed refineries | Production | v2+ |
| 10 | Bottle refill (H₂ / O₂ via generators) | Production | v2+ |
| 11 | Render displays | Display | v2+ |
| 12 | Persist learned state if dirty | State | v2+ |

**v1 implements steps 0–8.** Step 8 is off by default; opt in via `enableSameRoleBalancing=true` in PB CustomData. Steps 9–13 are designed-for but not yet wired into the dispatcher. The dispatcher's `StepFor(int i)` switch maps 0–8 explicitly in v1 with a defensive no-op enumerator for any higher index; later versions will extend it. See §13 for the Container Balancing subsystem (steps 3, 7, and 8).

The step list lives in one place (the dispatcher's init) so its order and membership are visible at a glance.

### 2.5 Error boundary

The dispatcher's try/catch around `MoveNext` is the **only** place step-level exceptions are caught. Subsystems do not need internal try/catch except when they want to suppress a specific expected failure. The logger receives step name, exception type, and message, not a stack trace (too expensive and the PB environment scrubs most frames anyway).

No "N consecutive errors → halt" behavior. Logging is enough; the user sees failures on the warnings surface and decides what to do.

---

## 3. State Management

### 3.1 Three kinds of state

| Kind | Example | Where it lives | Rebuild cadence |
|---|---|---|---|
| Transient | Block lists, inventory snapshots, per-cycle totals | Fields on `Program` (cleared & refilled) | Every cycle or every N cycles (see §3.2) |
| Config | User toggles, quotas, tags | PB CustomData `[Goose]` section, per-block CustomData `[Goose]` section | On rescan or on explicit argument trigger |
| Learned | Ore yield ratios | `Storage` under `[Goose.Learned]` | Written only when it changes |

### 3.2 Rescan policy

Block lists are cached between rescans. A rescan is triggered by:

- timer (configurable, default ~30 s of sim time),
- user argument `rescan`,
- detection of a `null` or non-valid block during a step (opportunistic).

Every access to a cached block validates `block != null && !block.Closed && block.IsSameConstructAs(Me)` before use; stale entries are dropped in place. This tolerates destroyed or detached blocks without waiting for the next scheduled rescan.

The scope set (the grid IDs the script considers in-scope, distinct from the block list) is recomputed by dispatcher step 0 (`RebuildScope`). A cheap FNV-1a hash over mechanical attach state, connector dock state, and the scope-affecting tags (`[NoSubgrid]`, plus each connector's local and remote `[Federate]` tag and parsed priority) runs every tick; when it differs from the stored hash, a full rebuild is triggered. A change in the multi-Goose arbitration decision (see [§3.5](#35-multi-goose-coordination)) also forces a rebuild even without physical drift, so a peer Goose starting or stopping while docked is picked up. The interval rescan (`rescanIntervalTicks`, default 600) is the safety net for things the hash misses: modded blocks not enumerated through the cached raw lists, and new blocks built between rebuilds.

### 3.3 Config loading

`[Goose]` section on PB CustomData is parsed via `MyIni` at startup and on each rescan. Per-block config (stock container quotas, display surface roles, exclusions) is parsed when that block is first seen after a rescan. Parsing results are stored on the block's wrapper (if any) or in a side dictionary keyed by the block.

Parse failures do not abort the rescan; they log a warning for that specific block and the block is skipped.

### 3.4 Persistence

**v1: no persistence.** `Save()` is empty; no learned data is written. The design below applies to v2+ when learning ships.

`Save()` writes `Storage` once. The script also writes opportunistically when learned data changes (gated by a dirty flag so we don't serialize on every cycle). Format:

```
[Goose.Learned]
oreyield.<OreTypeId>.<IngotTypeId> = <ratio>
```

Learned data is rebuilt over time from observation. Loss of `Storage` (server restart corruption, etc.) is not fatal; the script re-learns.

### 3.5 Multi-Goose coordination

Two situations require Goose instances to be aware of each other: an accidental second Goose on the same construct, and two grids (each running Goose) docking together. Both are resolved over a dedicated IGC presence beacon, separate from the Goose ↔ Crane bridge channel.

**Beacon (`GooseBeacon`, `Shared/Federation/`).** Each instance broadcasts a periodic *announce* carrying its PB EntityId, a **construct signature**, and its construct grid set. The transport (`IgcFederationTransport`) broadcasts at `TransmissionDistance.ConnectedConstructs` so a docked grid is reachable; the same construct signature is what distinguishes a same-grid twin from a docked peer. The beacon maintains a peer table with stale eviction (drops a peer after `PeerStaleMultiplier` missed announces) and is driven every main tick — *including while the instance is halted* — so duplicate/standby states recover once peers leave. The protocol logic is pure and unit-tested against a fake transport.

**Construct signature.** `ScopeBuilder.ComputeConstructSignature` is an order-independent FNV-1a hash over the **mechanically-reachable** grid set only (connector federation excluded). Two PBs on the same physical construct produce identical signatures; a station and a docked ship never collide. Federation membership is deliberately excluded so two mutually-federated grids do not hash alike and falsely trip duplicate detection.

**Arbitration (`ScopeArbitration.Decide`, pure).** Given the local connector edges, construct signature, PB EntityId, and the live peer table, it returns three things:

- `DuplicateScope` — a peer reports the identical construct signature with a different PB EntityId. Both instances halt (`HaltReason.DuplicateScope`).
- `StandDown` — a directly `[Federate]`-linked peer Goose strictly outranks this instance on any link (`HaltReason.DeferredFederation`).
- `ApprovedFederateGrids` — the remote grids this instance may federate this tick.

Per connector link (local connector that is connected and `[Federate]`-tagged): the remote connector must also be `[Federate]`-tagged (**mutual consent**) or the link is skipped. If no peer Goose covers the remote grid, it federates (dumb-ship case). If a peer Goose does cover it, priorities are compared (lower wins; bare `[Federate]` = `0`): a strictly-higher peer makes this instance stand down, equal priorities federate nothing, and a strictly-lower peer is added to `ApprovedFederateGrids`. The rule is pairwise — standing down to any one outranking neighbor clears all approvals.

**Wiring.** `FederationTick` (in `Program.Federation.cs`) runs before the work gate in `Main`, enumerates a private copy of the scope edges, drives the beacon, runs arbitration, and stores the halt reason and approved-grid set. `RebuildScope` then feeds `ApprovedFederateGrids` into the arbitration-aware `BuildScope` overload instead of re-deriving federation from tags. While halted, the four inventory-mutating pipeline steps (6–9) are skipped and the Goose ↔ Crane bridge is suspended, but discovery and status rendering keep running so the `** HALT **` / `** STANDBY **` banner shows on Echo and `[GError]` screens. Master switch: `[Goose].enableMultiGooseArbitration` (default `true`); when off, Goose falls back to the legacy single-side federation path and never halts.

---

## 4. Block Handling

### 4.1 Targeted wrapper classes

Wrapper classes exist **only** for blocks that carry non-trivial per-block state. The rest are iterated as raw SE interfaces in typed lists.

| Wrapper | Wraps | Reason |
|---|---|---|
| `StockContainer` | `IMyTerminalBlock` with cargo inventory | Owns per-container quota list, priority, quota-template dirty state |
| `DisplaySurface` | `IMyTextSurface` | Owns role (status / log / level / inventory), scroll cursor, last-draw hash |
| `ManagedRefinery` (v2, optional) | `IMyRefinery` | Only if/when ore-yield learning is implemented; until then, refineries are raw |

Wrappers hold a reference to their underlying block and a small amount of cached-across-cycles state. They do **not** own the subsystem logic; a `StockContainer` doesn't know how to run a sort cycle; the sorting step reads from and writes to `StockContainer` instances.

### 4.2 Raw typed lists

```csharp
List<IMyCargoContainer>     cargoContainers;
List<IMyReactor>            reactors;
List<IMyGasGenerator>       gasGenerators;
List<IMyGasTank>            gasTanks;
List<IMyShipConnector>      connectors;
List<IMyMechanicalConnectionBlock> mechanicals;
List<IMyRefinery>           refineries;          // until a wrapper is needed
List<IMyTextSurfaceProvider> surfaceProviders;   // input to DisplaySurface rebuild
```

Wrapper collections live alongside:

```csharp
List<StockContainer>    stockContainers;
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
Program.Blocks.cs           // wrapper classes (StockContainer, DisplaySurface, ...)
Program.Sorting.cs          // type-based sorting, stock-container quotas, balancing steps
Program.Production.cs       // refinery / reactor / gas generator steps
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

**Category tags (v1, 12 categories, bare words):** `Ingots`, `Ores`, `Components`, `Prototech`, `Tools`, `Weapons`, `Ammo`, `Consumables`, `Ingredients`, `Meals`, `Seeds`, `Misc`

Examples that route ingots to a container: `Cargo Ingots`, `Ingots Bin`, `Forward Ingots Storage`.

**Operator and special tags (bracketed):**
- `[Stock]`: per-container quota list in CustomData (see §6.2).
- `[P:NN]`: priority in the container name. Lower number = higher priority. `[P:01]` is highest, `[P:99]` lowest. No tag = default priority 100.
- `[Ignore]` and `[Locked]`: script does not access the block at all (rescan filter excludes it). Functionally identical in v1; `[Locked]` is the spelling players tend to use for blocks they have manually locked.
- `[NoSubgrid]` (rotor / piston / hinge **base** only): excludes the base's top grid from the scope BFS, which transitively excludes every grid mechanically downstream. The base block itself is still managed (it's on the PB's grid or another in-scope grid); only the cascade past it is pruned. Read by `RebuildScope` from `CustomName`; honored by `BuildScope` as a `continue` before enqueueing the top grid.
- `[Federate]` / `[Federate P:n]` (connector): admits the remote (`OtherConnector.CubeGrid`) of a currently-locked connector into the scope set when **both** the local and remote connectors are `[Federate]`-tagged (mutual consent; a single-side tag does nothing). `P:n` parses a federation priority (lower wins; bare `[Federate]` = `0`) used by the multi-Goose arbitration in [§3.5](#35-multi-goose-coordination) to decide which of two Geese manages the shared scope. Non-transitive through further connectors; a docked grid's own `[Federate]` connectors are ignored. Mechanical edges on the docked grid are followed normally, so its rotor / piston / hinge subgrids are still managed. Master kill-switches: `[Goose].enableConnectorFederation` (default `true`) for federation overall, and `[Goose].enableMultiGooseArbitration` (default `true`) for the mutual-consent + priority negotiation; with arbitration off, Goose reverts to legacy single-side opt-in.
- `[NoBalance]`: opts the block out of the balancer (§13) only. The sorter still iterates it as a normal generic container. Use `[Ignore]` if you want the script to leave the block alone entirely.
- `[Balance=N]` (consumer blocks only): per-block override of the class target with a unit count, e.g. `Big Reactor [Balance=200]` fills exactly 200 Uranium ingots regardless of `reactorUraniumIngotsPer1000L`. Works on reactors, gas / irrigation blocks (Ice units), and weapons (total magazine count). Tagged blocks bypass the class enable check, so a `[Balance=N]`-tagged block runs even when its class target is 0.
- `[Type/Subtype:Value]` (stock containers only): inline per-item quota override, e.g. `[Ingot/Iron:100M]`. Mirrors CustomData quota grammar; takes precedence over CustomData on conflict. See §6.2.

**Display surfaces (v2+):** `[GooseStatus]`, `[GooseLog]`, `[GooseLevel]`, `[GooseInventory]`

**Multi-category containers** (e.g. `Cargo Ingots Ores`) are added to every matching category bucket: equal treatment, first-match-wins iteration order at routing time.

**Note:** Earlier drafts of this doc proposed a 9-tag set with `[Ore]`, `[Ingot]`, etc. (singular, bracketed) and `[NoGoose]` / `[NoSort]` as exclusion tags. The 11-category plural taxonomy from the functional design supersedes that, and category tags are bare words rather than bracketed (smoke-test feedback). `[Ignore]` / `[Locked]` operator tags from the functional design replace `[NoGoose]` / `[NoSort]`.

### 6.2 `[Goose]` section in CustomData

- **PB CustomData**: master configuration. v1 keys:
  ```
  [Goose]
  rescanIntervalTicks=600
  budgetFraction=0.8
  debugLogging=false
  maxActionLogEntries=48
  maxWarningEntries=32
  blockGroup=                     ; optional terminal-group name; when set, limits managed targets (see below)
  Override.MyObjectBuilder_Component/SteelPlate=Misc
  reactorUraniumIngotsPer1000L=0  ; uranium ingots per 1000L of reactor volume; 0 disables; suggested 10; (floor(volumeL/1000)+1) buckets
  gasIceFillPercent=0             ; 0-100, percent of each gas/irrigation block's inventory volume
  weaponAmmoFillPercent=0         ; 0-100, percent of each weapon's inventory volume
  enableSameRoleBalancing=false   ; redistribute items across same-role non-Stock containers
  ```
  `Override.<TypeId>/<SubtypeId>=<ItemCategory>` overrides the built-in classifier for a specific item.

  The three balancer keys (`reactorUraniumIngotsPer1000L`, `gasIceFillPercent`, `weaponAmmoFillPercent`) plus `enableSameRoleBalancing` configure the Container Balancing subsystem (§13). All default to disabling state (`0` for the target keys, `false` for same-role balancing) so an existing grid behaves identically until the feature is turned on. Out-of-range `gasIceFillPercent` / `weaponAmmoFillPercent` values are clamped to 0–100 with a one-shot warning (`balancer:bad-percent:<key>`); negative `reactorUraniumIngotsPer1000L` is clamped to 0 with `balancer:bad-ratio:reactorUraniumIngotsPer1000L`. The deprecated `reactorUraniumFillPercent` key is silently ignored after a one-shot deprecation warning (`balancer:deprecated:reactorUraniumFillPercent`).

  **Live-merge:** the script appends any of the four balancer-related keys (plus `blockGroup`) that are missing from `[Goose]` with their default value and a commented hint, on the first parse after they are absent. Existing keys and user comments are preserved untouched.

  **`blockGroup` (managed-target filter).** Optional terminal-group name resolved in `RebuildScope` via `GridTerminalSystem.GetBlockGroupWithName` + `GetBlocks` into a `HashSet<long>` of member EntityIds. This is **distinct from scope**: scope (the in-scope grid set, §3.2) still governs *discovery*, so Goose continues to scan every in-scope inventory for items and grid-wide totals. The group narrows only the set of **managed destinations/targets**, decided by the pure helper `ScopeBuilder.IsManagedTarget(groupModeActive, groupBlockIds, entityId)` (`!groupModeActive || groupBlockIds.Contains(entityId)`), wrapped per-script as `IsInGroup(block)`. Effects: in `StepCategorizeContainers` only group members receive category/`[Stock]` destination roles (out-of-group tagged containers fall back to plain sources and are drained into in-group targets); in the consumer balancer only group-member reactors/gas/weapons are stocked, and out-of-group consumers are excluded as balance sources so they are never drained. Empty (default) ⇒ all in-scope blocks are eligible targets. A configured name that does not resolve admits **no** targets and fires a one-shot warning (`scope:group-missing:<name>`), never silently widening to the whole grid. Membership edits are picked up by the interval rescan or the `rescan`/`reset-scope` commands; the scope drift hash does not track group membership. Crane carries the same key with the same semantics, limiting its managed assemblers and refineries (not cargo sources, item totals, or `[CCraft]`/`[CError]` LCDs).

- **Stock container CustomData**: per-item quotas. Keys are item SubtypeId; values use a single-letter suffix (case-insensitive) to choose the mode:
  ```
  [Goose]
  SteelPlate=100        ; Exact: target 100, push excess away
  Girder=50M            ; Minimum: keep at least 50, ignore excess
  InteriorPlate=200L    ; Limiter: don't add, cap at 200, push excess away
  Construction=All      ; Fill to capacity
  ```
  Suffix `M`/`m` → Minimum, `L`/`l` → Limiter, no suffix → Exact, `All` literal → All. Container priority is set via `[P:NN]` in the **block name**, not in CustomData.

  **Name-tag quota overrides.** Stock-container quotas may also be set inline in the block name using `[Type/Subtype:Value]` tokens, for example, `Cargo Stock [Stock] [Ingot/Iron:100M] [Component/SteelPlate:50]`. The value half mirrors CustomData (bare integer = Exact, `M` = Minimum, `L` = Limiter, `All` = uncapped). When a name tag and a CustomData entry both target the same item, the **name tag wins silently**; the CustomData document is left untouched and the auto-template (commented "Observed items" lines) is unaware of name tags. Whitespace inside the brackets and around the colon is tolerated. A bracketed token without both `/` and `:` is not a quota tag and is skipped silently, so `[Stock]`, `[P:NN]`, `[Ignore]`, and bare category tags don't collide. A token containing both `/` and `:` that fails to parse fires a one-shot warning.

- **Display surface CustomData** (v2+, when displays ship): which surface index maps to which role:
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

- **Action log**: ring buffer of the last N human-readable events (default 48). Rendered on `[GooseLog]` surfaces.
- **Warnings**: distinct list, deduplicated by message, surfaced on `[GooseStatus]` and in a section of `[GooseLog]` if present.
- **Step-failure log**: subset of warnings tagged with the failing step name (for diagnostic display).

All three are fields on `Program`, reused across cycles. The logger does not call `Echo` during normal operation; `Echo` is reserved for responses to user arguments.

### 7.2 Display rendering

`DisplaySurface` instances encapsulate one rendered role each. The display step iterates them and, for each, calls the role-specific renderer (e.g. `RenderStatus(surface)`). Renderers use a single `MySpriteDrawFrame` per surface and yield at surface boundaries so a long list of LCDs doesn't blow the budget.

Renderers are expected to be idempotent and cheap; they read from already-computed state (totals, warnings, stock container summaries) rather than recomputing.

---

## 8. Argument Dispatch

User arguments are parsed via `MyCommandLine` in `Main`. A `Dictionary<string, Action<MyCommandLine>>` maps command names to handlers. Arguments that change persistent behavior (toggles, learning triggers) update the config object and mark it dirty; the next rescan picks up the change.

Initial command surface (names tentative; subsystem specs will finalize):

- `rescan`: force an immediate rescan on the next tick
- `reset-learned`: clear `[Goose.Learned]` from Storage
- `reset-scope`: clear the in-scope grid set and force a full BFS rebuild on the next tick (in-game troubleshooting for federation / subgrid scope issues)
- `pause` / `resume`: suspend / restart the step runner
- `debug <on|off>`: verbose logging toggle

---

## 9. Feature Coverage Summary

Architecture choices above are sized to support the following features across subsystems. Each will be specified in its own subsystem document. **v1 implements the Sorting bullets marked with ✅; the rest are designed-for but deferred to later versions.**

**Sorting**
- ✅ Type-based routing into role-tagged containers (11 categories)
- ✅ Stock containers with per-item quotas (exact / minimum / limiter / All)
- ✅ Exclusion of `[Ignore]` / `[Locked]` blocks
- ✅ Drain production-block OUTPUT inventories into category routes (refinery input is left untouched in v1)
- ✅ Same-role container balancing (opt-in via `enableSameRoleBalancing`; see §13.11)
- v2+: Cross-connector sorting via `[ALLOW]` tags

**Production**
- Refinery auto-feed (ore → refinery inventories)
- Bottle refill (H₂ / O₂) via generators or tanks

**Container Balancing** (v1, see §13)
- ✅ Reactor Uranium fill (percent-of-volume target per reactor; per-block `[Balance=N]` unit-count override)
- ✅ O2/H2 generator + irrigation Ice fill (percent-of-volume per block; per-block `[Balance=N]` override)
- ✅ Weapon ammo fill (percent-of-volume per weapon across any accepted ammo magazine; per-block `[Balance=N]` override = total magazine count)
- ✅ Excess drain back to category containers
- ✅ Per-block opt-out via `[NoBalance]` name tag
- ✅ Live-merge of balancer keys into PB CustomData (default 0, commented hints)
- ✅ Detection by item-acceptance probing; modded reactors / generators / weapons work without a vanilla-interface whitelist
- ✅ Auto-disable each balanced block's `UseConveyor` toggle so the in-game auto-pull doesn't fight the balancer
- ✅ Proportional fill under scarcity: when supply is short, every untagged block of a kind fills to the same fraction of its own volume; tagged blocks reserve their full count first
- v2+: Modded fuel/control items beyond `Ingot/Uranium` and `Ore/Ice`

**Display**
- Status dashboard (inventory totals, warnings, spinner)
- Action log with timestamps
- Per-container fill-level panel
- Per-container inventory listing panel

**Learning**
- Ore yield learning (optional; drives refinery prioritization)

**Multi-grid**
- Subgrid inclusion by default; per-connector or per-grid exclusion tags
- Multi-PB coexistence via a priority declared in PB CustomData (v2; noted but not v1)

Features not in v1 scope but not precluded by the architecture: cross-grid IGC messaging, mining-drone integration, historical metrics persistence.

---

## 10. Verification

Because SE programmable-block scripts cannot be unit-tested outside the game, verification is in-game:

1. `dotnet build Goose.csproj -c Debug`: must compile with zero warnings under `<LangVersion>6</LangVersion>`.
2. Load the built script into a PB on a test grid containing at least one of each managed block type.
3. Confirm the step runner advances through the step list (visible on `[GooseLog]`).
4. Introduce a deliberate exception in a step and confirm it logs and the dispatcher advances rather than halting.
5. Force budget exhaustion (large container count) and confirm `BudgetHit` yields appear in the log without missed work.
6. Reload the world and confirm `[Goose.Learned]` survives and is re-applied.

---

## 11. Out of Scope for This Document

- Subsystem-internal algorithms (sorting order, refinery priority)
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

`GetSortableInventory(IMyTerminalBlock)` returns `OutputInventory` for `IMyProductionBlock` (refineries, assemblers) and `GetInventory(0)` otherwise. v1 only drains the OUTPUT side. Auto-feeding refinery INPUT is a v2 feature and not implemented; sorting will not push items into a refinery's input queue.

### 12.3 Cross-connector sorting

Not implemented in v1. The script ignores `[ALLOW]` tags and treats only the local construct (per `IsSameConstructAs(Me)`) as in-scope. The functional doc's "default-off cross-connector with `[ALLOW]` opt-in" rule is preserved as v2 design intent.

### 12.4 Iterator-boundary exception swallowing

`StepRoot` consumes its child step iterators with an explicit `while (step.MoveNext()) yield return step.Current;` pump rather than `foreach`. The explicit pump keeps the outer state machine flat so exceptions inside child iterators surface to `RunOneTick`'s `try/catch`. Replacing the pump with `foreach` re-introduces the exception-swallowing failure mode observed in MDK2 reference scripts. **Don't change it.**

### 12.5 Stock-quota cold-start

`TryReadStockQuota` only resolves a quota key if `_knownSubtypes` already contains that SubtypeId, and `_knownSubtypes` is populated by the inventory-scan step from items it actually sees in inventories. Consequence: in a brand-new world with no Uranium yet placed in any inventory, a stock quota of `Uranium=100M` will be deferred (logged once) until the first time Uranium appears anywhere. v1 deliberately avoids embedding a vanilla-item table.

### 12.6 PB API gotchas

These are real PB API quirks that bit the v1 implementer; future contributors should be aware.

- **`MyFixedPoint` cast from `long` is ambiguous.** `MyFixedPoint` defines explicit operators from `int`, `float`, `double` but not from `long` directly, and the implicit `long → int / float / double` choice is ambiguous. Cast through `double` first: `(MyFixedPoint)(double)remaining`.
- **`IMyInventory.TransferItemTo` 4-argument form is ambiguous.** The signature is `bool TransferItemTo(IMyInventory destination, int sourceItemIndex, int? destItemIndex = null, bool? stackIfPossible = null, MyFixedPoint? amount = null)`. Calling `TransferItemTo(dst, i, true, amount)` (4 args) maps `true` to `int? destItemIndex`, which fails to compile (`CS1503`). Use the 5-argument form `TransferItemTo(dst, i, null, true, amount)`; `null` for `destItemIndex` means auto-place.

### 12.7 Warning eviction

`LogWarningOnce(key, msg)` adds the message to the warnings list (deduplicated by message text, with FIFO eviction at the cap). At the start of every full step cycle, `ResetOneShotWarnings` clears both the per-cycle key set AND removes the corresponding messages from the warnings list. Consequence: a warning logged via `LogWarningOnce` only stays visible while its underlying condition still triggers; once the user resolves it (e.g. by tagging a container for the missing category), the warning disappears within one cycle.

Persistent warnings (`LogError`, parse-failure messages via plain `LogWarning`) are not tracked in this set and remain visible across cycles. The two paths must use different message text (otherwise the persistent message gets evicted along with the transient one).

### 12.8 v1-deferred runtime improvements

Captured from v1 code review for v2 attention:

- `MoveAllOfType` currently returns `bool`; `TryMove` therefore performs two `GetCurrentAmount` walks (before / after) per move to recover the actual delta. Changing `MoveAllOfType`'s signature to `long moved` would let `TryMove` become a thin wrapper that needs no extra walk.
- Layer 1 of `PullItemFromSources` skips `Minimum`-mode source quotas: a `Minimum=100` source holding 200 will not donate the 100 surplus. This matches the spec ("Minimum means *don't drain below*, not *share excess*") but a one-line code comment is worth adding.

---

## 13. Container Balancing

The balancer keeps fuel and ammo levels at a configurable target on three classes of consumer block: reactors, gas generators / irrigation systems, and weapons. It owns dispatcher steps 3 (`StepCategorizeConsumers`) and 7 (`StepBalanceConsumers`), and adds a one-line guard to `StepSortGenericCargo` so the sorter no longer drains consumer inventories.

### 13.1 Configured items and class targets

The fuel item types are hardcoded for v1. Reactors use an ingots-per-1000L target; gas and weapon classes use a percent-of-volume target.

| Class | Item type | PB key | Target semantics | Default |
|---|---|---|---|---|
| Reactor | `Ingot/Uranium` | `reactorUraniumIngotsPer1000L` | Uranium ingots per 1000L of inventory volume; target = `(floor(volumeL / 1000) + 1) × ratio` (first 1000L earns one bucket, each additional 1000L adds another) | `0` |
| Gas | `Ore/Ice` | `gasIceFillPercent` | Volume-percent target (0–100): fill each gas / irrigation block to this fraction of its volume capacity with Ice | `0` |
| Weapon | any accepted `AmmoMagazine/*` subtype | `weaponAmmoFillPercent` | Volume-percent target (0–100): fill each weapon to this fraction of its inventory volume | `0` |

A `0` value disables that class entirely, so the feature is opt-in and adding the balancer to an existing grid is a no-op until the user sets at least one non-zero value. Negative values for `reactorUraniumIngotsPer1000L` are clamped to `0` (warning key `balancer:bad-ratio:reactorUraniumIngotsPer1000L`); out-of-range `gasIceFillPercent` / `weaponAmmoFillPercent` values are clamped to 0–100 (warning key `balancer:bad-percent:<key>`). The deprecated `reactorUraniumFillPercent` key is silently ignored after a one-shot deprecation warning.

**Live-merge.** If any of the three keys is missing under `[Goose]` when the script parses PB CustomData, `EnsureBalancerKeysPopulated` injects it with default `0` and a one-line `MyIni` comment hint, then writes the result back to `Me.CustomData` and updates `_lastSeenCustomData` so the next cycle does not re-parse. User-set values and existing comments are preserved untouched.

**Per-block override via `[Balance=N]`.** Tagging a consumer block's `CustomName` with `[Balance=N]` (where `N` is a non-negative integer) overrides the class target with a unit count for that single block:

```
"Big Reactor [Balance=200]"          -> fill exactly 200 Uranium ingots
"Cargo O2 Generator [Balance=300]"   -> fill exactly 300 Ice
"Forward Turret [Balance=50]"        -> fill exactly 50 magazines (any accepted ammo)
```

Tagged blocks bypass the class enable check, so a `[Balance=N]` reactor is balanced even when `reactorUraniumIngotsPer1000L=0`. The tag is parsed by `ParseBalanceTagCount` (alongside `ParsePriorityFromName`) and cached on `ContainerEntry.BalanceTagCount` during the categorize step, with `-1` as the absence sentinel.

### 13.2 Detection by item-acceptance probing

`StepCategorizeConsumers` runs once per rescan and probes each managed block's inventory with `IMyInventory.CanItemsBeAdded` against a small set of test items. The result is cached on the block's `ContainerEntry`:

| Detected `ConsumerKind` | Required-accept | Required-reject |
|---|---|---|
| `Reactor` | `Ingot/Uranium` | `Component/SteelPlate` |
| `Gas` | `Ore/Ice` | `Component/SteelPlate` |
| `Weapon` | *any* known `AmmoMagazine/*` | `Component/SteelPlate` |
| `None` | (no match, or the block is a generic cargo container that accepts SteelPlate) | - |

Probe precedence is Reactor → Gas → Weapon → None. The control item (`Component/SteelPlate`) rejects generic cargo containers (a real cargo container accepts SteelPlate, but a reactor or weapon does not), so a single positive probe is unambiguous.

For weapons, the *accepted* magazine subtypes are cached on the entry so the balance step does not re-probe each tick. The candidate ammo list combines a vanilla seed list (NATO 25 mm, NATO 5.56 mm, missiles, autocannon, medium- and large-calibre) with every `AmmoMagazine/*` entry in `_knownItems`, so modded magazines are picked up after the catalog has seen one.

The probing approach intentionally avoids a vanilla-interface whitelist. Modded irrigation systems, modded reactors, and modded turrets work as long as their inventory accepts the corresponding fuel/ammo and rejects generic components.

### 13.3 Balance algorithm

`StepBalanceConsumers` runs three sub-passes per cycle: reactors first, then gas, then weapons. Class order is intentional: under scarcity, critical-power demand wins. Inside each class, blocks are processed in `_entryByBlock` iteration order; fill-in-order under scarcity is the documented v1 behaviour.

`BalanceConsumersOfKind` dispatches per block based on the block's tag state and class:

| Tag state | Class enabled | Class disabled |
|---|---|---|
| **Tagged** (`BalanceTagCount >= 0`) | Count-based fill to N units | Count-based fill to N units |
| **Untagged Reactor** | Count-based fill to `ComputeReactorIngotTarget(MaxVolume, ratio) × factor` ingots | Skip |
| **Untagged Gas / Weapon** | Percent-of-volume fill to class percent | Skip |

**Count-based path (tagged blocks).** For reactor and gas, compare `GetCurrentAmount(item)` against `N`; pull from any other entry until the count matches, or push excess to the relevant category container. For weapons, sum the magazine count across `entry.AcceptedAmmo`, pull/push to match `N` total magazines (push iterates in-inventory items oldest-stack-first, scaled to bulk transfers). Cross-consumer transfers are intentional: a `[Balance=200]` reactor and a `[Balance=100]` reactor naturally redistribute Uranium when one is over-target and the other is under.

**Percent-of-volume path (untagged gas / weapon blocks).** Compute `targetVolume = ComputeFillTargetVolume(inv.MaxVolume, classPercent) * factor`, where `factor` is the proportional-fill factor from §13.4. Then bulk-pull from any source until `inv.CurrentVolume >= targetVolume`, or bulk-push back to category-tagged routes when over target. Both directions use a probe-then-bulk pattern (measure per-unit volume on the first transfer, cache it, then compute the remaining headroom in units and pass that as the `TryMove` `maxAmount`) so a small-unit fill (e.g. Ice at ~0.00037 m^3/unit) doesn't loop tens of thousands of times against the 50K instruction budget.

**Reactor ingots-per-1000L path (untagged reactors).** Compute `natural = ComputeReactorIngotTarget(inv.MaxVolume, ingotsPer1000L)`, then `scaled = round(natural × factor, MidpointRounding.AwayFromZero)` where `factor` is the proportional-fill factor from §13.4. If `scaled > 0`, dispatch through `BalanceConsumerByCount` (the same code path used by `[Balance=N]` tagged blocks), so reactor pulls and pushes are by ingot count rather than by volume. `ComputeReactorIngotTarget` computes the natural target as `(floor(volumeL / 1000) + 1) × ingotsPer1000L`; the first 1000L of inventory volume earns one full bucket and there is no special small-reactor floor (a 500L reactor wants `1 × ratio` ingots; a 1500L reactor wants `2 × ratio`).

When no category route exists for an excess push, log `balancer:no-route:<Category>` once and leave the excess. Each sub-pass yields on `BudgetExceeded()` per block and `ChunkBoundary` every five blocks; the inner bulk helpers also call `BudgetExceeded()` and bail early as a defensive net.

### 13.4 Proportional fill under scarcity

When total supply of an item is less than the sum of natural targets across blocks of a kind, the balancer scales every untagged block's target by the same factor (rather than filling some blocks fully and starving the rest in iteration order).

For reactors, demand volume is summed in **ingot units**: each untagged reactor contributes `ComputeReactorIngotTarget(inv.MaxVolume, ingotsPer1000L) × volPerUnit` to `untaggedDemandVolume`. Tagged reactors contribute `BalanceTagCount × volPerUnit` to `taggedReservedVolume`. A grid with 200 uranium ingots, three untagged reactors whose natural targets sum to 500 ingots, and one `[Balance=100]` reactor sees `factor = (200 × volPerUnit − 100 × volPerUnit) / (500 × volPerUnit) = 0.2`, so each untagged reactor's effective target is its natural target × 0.2 (rounded half-away-from-zero).

For gas, demand volume is computed as `MaxVolume × (classPercent / 100f)` per untagged block (unchanged). For weapons, demand is the same percent-of-volume formula and indivisible-magazine effects apply (also unchanged).

The factor is computed once per kind per cycle in `ComputeFactorForKind`, with the pure-static math exposed as `ComputeProportionalFactor(supplyVolume, taggedReservedVolume, untaggedDemandVolume)`:

```
factor = clamp((supplyVolume - taggedReservedVolume) / untaggedDemandVolume, 0, 1)
```

Tagged blocks (`[Balance=N]`) are *reserved their full count* from the supply pool before the factor is computed, so the scaling only applies to untagged blocks. A tagged block whose reservation alone exceeds total supply still gets best-effort first-come fill from the supply, but the factor for untagged blocks in that case is 0 and they get nothing; explicit per-block intent always wins over class-wide fairness.

For weapons, indivisible-magazine units make the proportional math naturally produce "5 weapons get 1 magazine, 5 get 0" when supply is half of demand; the volume-fill loop overshoots a fractional target by one whole magazine, exhausting the supply.

**Cache lifecycle.** `_balanceVolumeCache` is persistent across cycles, not cleared at the start of each balance pass. The factor needs per-unit volume *before* any transfer in the cycle, and the cache is only populated when a transfer actually happens. The first cycle ever (cold cache) falls back to `factor = 1.0` (no scaling) and behaves like the pre-iter-4 first-come fill; subsequent cycles compute the factor accurately. This is a one-time bootstrapping difference, not a steady-state issue.

For weapons, supply is summed by walking every managed inventory and totaling magazine `amount * volPerUnit` for any `AmmoMagazine/*` whose volPerUnit is in the cache. Magazines whose volPerUnit hasn't been measured yet are skipped (they conservatively understate supply, biasing the factor downward, which is safe). Tagged-reservation for weapons converts tag count to volume via the average cached AmmoMagazine volPerUnit, an approximation that's close enough for the typical case where most weapons accept the same magazine type.

### 13.5 UseConveyor auto-disable

Reactors, gas generators, irrigation systems, and weapons all expose a `UseConveyor` terminal property that lets the block auto-pull what it needs from the conveyor system on its own. Left enabled, this fights the balancer's pull/push logic: the block re-pulls immediately after the balancer pushes excess out, or insists on its own internal target while the balancer is trying to drain to a different target.

`StepCategorizeConsumers` disables `UseConveyor` on every block the balancer will act on this cycle. The decision is gated by the pure-static predicate `WillBlockBeBalanced(kind, tagCount, classActivator)`:

- `kind == None` → not balanced (covers `[NoBalance]` and non-consumer blocks)
- `BalanceTagCount >= 0` → balanced (tagged blocks bypass the class enable check)
- otherwise → balanced only when the class activator is non-zero (ingots-per-1000L for reactors, percent for gas / weapon)

`DisableUseConveyor` reads the property first and only writes when it's currently `true`, so subsequent cycles are no-ops on the same block. The call is wrapped in try/catch so modded blocks that don't expose `UseConveyor` are silently ignored.

This is a one-way change for v1: there is no automatic restore when the balancer later stops acting on a block. Re-enabling auto-pull requires the user to toggle the block's terminal control manually.

### 13.6 Sort interaction guard

`StepSortGenericCargo` iterates every block as a potential source. Without a guard, it would classify a reactor's Uranium as `Ingots` and move it to the nearest `[Ingots]`-tagged container, defeating the balancer. The guard, immediately after the existing `[Stock]` skip:

```csharp
ContainerEntry srcEntry;
_entryByBlock.TryGetValue(block, out srcEntry);
if (srcEntry != null && srcEntry.ConsumerKind != ConsumerKind.None) continue;
```

Blocks tagged `[NoBalance]` have their `ConsumerKind` forced to `None` by the categorize step, so they fall through and continue to participate in normal sort.

### 13.7 `[NoBalance]` vs `[Ignore]`

A user-facing distinction worth surfacing in any future doc:

- **`[NoBalance]`** excludes the block from the balancer only. The sorter still iterates it as a generic container. Use this when the consumer-detection probing mis-classifies a normal cargo container as a consumer and you want it to keep participating in normal sort.
- **`[Ignore]`** (existing) makes `IsManaged` return false during rescan, so the block is invisible to the entire script: sorter, balancer, and stock-fulfill all skip it. Use this when you have hand-loaded a reactor with extra Uranium and don't want anything to touch it.

### 13.8 Out of scope for v1

Captured here so future contributors don't re-litigate:

- **Modded fuel / control items** beyond `Ingot/Uranium` and `Ore/Ice`. A modded thorium reactor is detected as a `Reactor` consumer (its inventory accepts Uranium and rejects SteelPlate), but only its Uranium slot is balanced; thorium passes through untouched.
- **Per-item fine-grained class config** (e.g. `Ingot/Uranium=100` line under `[Goose]` to scope a class to a specific item subtype). Per-block overrides via `[Balance=N]` are supported (iter 2), but per-item-type class config is rejected; the three class-scalar percent keys plus the per-block tag are the full configuration surface.
- **Round-robin distribution under scarcity.** v1 fills in iteration order: three untagged reactors at 80% fill on a grid with 250 Uranium total ends with the first two reactors fully fueled and the third partial, not all three at the same fraction.
- **Refinery input feeding.** Wiki §9 already lists this as separate v2+ Production work.
- **Cross-grid (connector) balancing.** Inherits the same-construct rule from `IsManaged`.

### 13.9 Files

| File | Role |
|---|---|
| `Goose/Program.Balancer.cs` | New partial; owns `ConsumerKind`, the three lazy item-type properties, ammo-candidate cache, `StepCategorizeConsumers`, `StepBalanceConsumers` (per-block dispatch on tag-or-not), helpers including `ComputeFillTargetVolume`, `ComputeReactorIngotTarget`, and `IsConsumerKindFromProbes`. |
| `Goose/Program.Blocks.cs` | `ContainerEntry` extended with `ConsumerKind`, `AcceptedAmmo`, and `BalanceTagCount` fields; `ParseBalanceTagCount` helper next to `ParsePriorityFromName`. |
| `Goose/Program.Config.cs` | `GooseConfig` extended with `ReactorUraniumIngotsPer1000L`, `GasIceFillPercent`, `WeaponAmmoFillPercent`; `StepParseConfigIfDirty` parses + clamps + calls `EnsureBalancerKeysPopulated` to live-merge the three keys with hint comments; `ClampPercent` helper (still used by gas / weapon; reactor inlines its own `>= 0` clamp). |
| `Goose/Program.Dispatcher.cs` | Step list grew from 6 to 8; `StepFor` rewritten with explicit cases and a defensive `NoOpStep` fallback. |
| `Goose/Program.Sorting.cs` | One-line guard in `StepSortGenericCargo`. |
| `Goose.Tests/BalancerTests.cs` | Theory tests for `ComputeFillTargetVolume` and `IsConsumerKindFromProbes`. |
| `Goose.Tests/BlocksTests.cs` | Theory tests for `ParseBalanceTagCount`. |
| `Goose.Tests/ConfigTests.cs` | Theories for `ClampPercent`. |

### 13.10 Test gotcha: `MyItemType` ctor and the test runner

The three balancer item types (`IngotUranium`, `OreIce`, `ComponentSteelPlate`) are exposed as **lazy-init properties** rather than `static readonly` fields. The `MyItemType` ctor performs a `MyDefinitionManager` registry lookup that throws `KeyNotFoundException` outside the SE runtime. With static-readonly fields, `Program`'s static ctor would run at first test access and the lookup would fail every test in the suite, not just the ones that touch the field. Lazy properties defer the lookup until first runtime use, so test cases that touch unrelated `Program.*` static helpers no longer trip it.

The same gotcha applies to any future feature that needs a hardcoded `MyItemType`. Mirror the lazy-property pattern in `Program.Balancer.cs` rather than reaching for a static-readonly field.

### 13.11 Same-role container balancing (step 8)

Step 8 (`StepBalanceSameRoleContainers`, `Goose/Program.RoleBalancer.cs`) redistributes items across **non-Stock** containers that share a category tag so each priority **tier** holds an equal share per item type. Off by default; opt in with `enableSameRoleBalancing=true` in PB CustomData. The script live-merges the key on first parse with a commented hint, so a fresh PB self-documents the option.

#### Data flow

For each entry in `_containersByCategory`, the step filters out:

- `[Stock]` containers (`e.IsStock == true`): owned by step 5 (`StepFulfillStockQuotas`).
- Consumer blocks (`e.ConsumerKind != ConsumerKind.None`): owned by step 7 (`StepBalanceConsumers`).
- Closed/destroyed blocks (`!ValidateBlock(...)`).
- Entries with a `null` inventory.

Surviving candidates are partitioned into **tiers** by their `[P:NN]` priority (entries are already sorted ascending in `_containersByCategory`). Tiers process ascending: the highest-priority tier (lowest numeric `[P:NN]`) goes first.

#### Per-tier algorithm

For each tier `T`, ascending:

1. **Pull-up.** For every item type observed in any tier below `T` **that classifies into the current category**, drain the lower tiers into containers in `T` (round-robin upper-by-position, then lower-by-position). The existing `MoveAllOfType` helper clamps each transfer to the destination's reported capacity, so partial fits are handled naturally. The phase ends when every upper container refuses further transfers of every in-category type.
2. **Within-tier even split.** For each item type observed in tier `T` **that classifies into the current category**:
    - Build per-container holdings into a `long[]` indexed by tier position.
    - Probe each container's additional capacity for the type via `ProbeAdditionalCapacity`, a coarse log-scale series of `CanItemsBeAdded` calls that returns `long.MaxValue` for "unbounded" and `0` for "full."
    - Compute equal-share targets via the pure helper `ComputeEqualSplitTargets(holdings, capacity, targets)`. The helper water-fills around capacity caps: if a small container can't hold its naive equal share, the helper assigns it its ceiling and redistributes the leftover to the still-uncapped containers.
    - Apply targets pairwise: for each over-target source, transfer to each under-target destination via `TryMove` (which returns the actual delta, accounting for partial-fit clamps).

When a tier is genuinely full and lower tiers still hold items of the same type, the leftovers are left in the lower tiers; the next-iteration tier (`T+1`) processes them via its own within-tier split. There is no explicit overflow phase.

#### Multi-tag containers and the per-category filter

Both phases gate every item type they touch through `Classify(type) == category` so a multi-tag container only contributes its in-category items to the current pass. Without this filter, a container tagged `Ores Ingots [P:50]` sitting alongside two `Ores [P:01]` containers would have its Ingots pulled up into the Ores boxes; the next sort cycle would route them back, oscillating items between containers and burning instruction budget every tick. With the filter, the multi-tag container participates in the `Ores` pass for its ores only, then again in the `Ingots` pass for its ingots only, naturally separating the two concerns.

#### Yielding cadence

The step yields aggressively to stay within the per-tick instruction budget (`BudgetExceeded()`):

- `BudgetHit` after each transfer pair.
- `BudgetHit` after each item type within a tier.
- `BudgetHit` between tiers.
- `ChunkBoundary` between categories.

A full pass typically spreads across many ticks on a busy grid; per-tick work stays well below the 50K instruction limit. The C# iterator state machine preserves loop indices across yields, so resuming is automatic and no separate snapshot/restore code is needed.

#### Pure helpers (testable)

- `ComputeBalanceTransfer(srcCount, dstCount, dstRemainingCapacity)`: half-the-diff with capacity clamp; convenience for callers that prefer pair-at-a-time math.
- `ComputeEqualSplitTargets(currentHoldings, additionalCapacity, outTargets)`: water-fills equal-share targets across a tier given per-container capacity ceilings.
- `WillSameRoleBalancingRun(configEnabled, candidateCount)`: predicates step entry; captures the off-by-default + needs-≥2-candidates gate.

#### Excluded (by design)

| Container kind | Why excluded |
|---|---|
| `[Stock]` | Quotas already authoritative (step 5). |
| Consumer blocks (`ConsumerKind != None`) | Consumer fill already authoritative (step 7). |
| `[NoBalance]` | Tag scopes only to the consumer balancer; same-role balancer ignores it. (Containers tagged for both `[NoBalance]` and a category are still balanced; the tag is a no-op here.) |
| `[Ignore]` / `[Locked]` | `ValidateBlock` filters them out for the entire script. |

#### Files

| File | Role |
|---|---|
| `Goose/Program.RoleBalancer.cs` | New partial; owns `StepBalanceSameRoleContainers`, the per-tier iterators, and the static helpers `ComputeBalanceTransfer`, `ComputeEqualSplitTargets`, `WillSameRoleBalancingRun`. |
| `Goose/Program.Config.cs` | `GooseConfig.EnableSameRoleBalancing` field; `StepParseConfigIfDirty` parses the bool; `EnsureBalancerKeysPopulated` live-merges the key with a hint. |
| `Goose/Program.Dispatcher.cs` | Step list grew from 9 to 10; `StepFor` adds `case 9`. |
| `Goose.Tests/RoleBalancerTests.cs` | Theory tests for the three pure helpers. |

## Goose ↔ Crane Bridge

A lightweight script-to-script bridge built on Space Engineers IGC lets Goose and Crane coordinate when they run on the same grid. The bridge is opt-in (default on), self-healing, and falls back cleanly to today's independent behavior when disabled or the peer is absent.

### Transport

- **Channel**: `IMyIntergridCommunicationSystem` broadcast at `TransmissionDistance.CurrentConstruct`. No antenna needed; traffic never leaves the grid the two PBs share.
- **Tag**: default `se.goose.bridge.v1`. The `:v1` suffix is the protocol version — future incompatible changes ship as `:v2` and old peers simply fail to detect each other.
- **Payload**: plain strings, semicolon-separated `k=v` pairs. The only multi-valued fields are `keys` in `catalogSnapshot` (`|` delimiter) and `need` in `assemblerHold` (`,` delimiter).

### Module layout

`Shared/Bridge/` ships three files compiled into both scripts:

| File | Role |
|---|---|
| `BridgeProtocol.cs` | Constants (tag default, kinds, payload keys, role strings), the `IBridgeTransport` injection seam, `BridgePeerStatus`/`BridgeHoldHint` snapshot types. |
| `BridgeMessage.cs` | Envelope parse/serialize and convenience builders for each kind. Catalog-snapshot chunking is here. |
| `Bridge.cs` | Main `Bridge` class (Initialize, Tick, AnnounceCatalogAdd, AnnounceAssemblerHold, IsAssemblerHeld, GetHoldHint, PeerStatus) and the default `IgcBridgeTransport`. |

### Message protocol

| Kind | Direction | Payload | Trigger | Receiver action |
|---|---|---|---|---|
| `hello` | both | `role=goose\|crane;v=1` | Once at boot; resent each heartbeat tick while no peer is linked | Mark peer linked; schedule a `catalogSnapshot` send (subject to 60s debounce) |
| `heartbeat` | both | `role=...;v=1;cat=<count>` | Every `bridgeHeartbeatTicks` (default 60 ≈ 10s at Update10) | Refresh peer-last-seen; if local catalog exceeds peer's `cat` by >5 keys, schedule a `catalogSnapshot` |
| `catalogAdd` | both | `key=Type/Subtype` | When local `RecordItem` returned "newly added" | Merge via `RecordItem` (idempotent) |
| `catalogSnapshot` | both | `keys=Type/Subtype1\|Type/Subtype2\|...` | After receiving the first `hello`; chunked when payload would exceed 2048 chars | Merge each key |
| `assemblerHold` | Crane → Goose | `id=<long>;ttl=<ticks>;need=Ingot/Iron:200,Ingot/Cobalt:50` | Crane just queued (or has unconsumed queue on) an assembler | Goose records `(entityId, expiryTick)` in a TTL-bounded hold map consulted by the balancer's source-collection step |

### Bootstrap and steady state

1. Each PB constructor instantiates `Bridge`, registers the broadcast listener, sends initial `hello`.
2. Within one heartbeat the peer responds (its own boot `hello` or a `heartbeat`), and both sides flip to `linked`.
3. The side with the larger catalog emits a `catalogSnapshot`; both catalogs converge.
4. Steady-state traffic is just `heartbeat` plus rare `catalogAdd` and (during active crafting) `assemblerHold`.

### Safety

- Bridge code never throws into the main loop: every send, parse, and callback is wrapped in `try`/`catch` that records a one-shot warning and continues.
- TTL on every transient state: holds self-heal in ≈5s if Crane crashes; peer-linked indicator goes stale after `3 × heartbeat` ≈ 30s with no traffic.
- `bridgeMaxHoldsTracked` (Goose-only, default 64) caps the hold map; oldest entries evicted FIFO when exceeded.
- `enableBridge=false` makes `Initialize` a no-op; every public method becomes a fast return so behavior is identical to a script without the bridge.

### Configuration keys

Both scripts: `enableBridge` (default `true`), `bridgeChannelTag` (default `se.goose.bridge.v1`), `bridgeHeartbeatTicks` (default `60`).
Goose only: `bridgeMaxHoldsTracked` (default `64`).
Crane only: `assemblerHoldTtlTicks` (default `30` ≈ 5s).

### Integration hooks

| Side | File | Hook |
|---|---|---|
| Goose | `Program.Catalog.cs` | `Catalog_RecordItem` returns `bool`; new keys are announced via `_bridge.AnnounceCatalogAdd`. `Catalog_HandlePeerKey` merges incoming `catalogAdd` / `catalogSnapshot`. |
| Goose | `Program.Balancer.cs` | `StepBalanceConsumers` skips entries whose block has an active hold; the balancer never drains a held assembler's input. |
| Goose | `Program.Logging.cs` | Echo line `Crane: linked Xt ago` / `Crane: stale` / `Crane: not seen`. |
| Crane | `Shared/Inventory/ItemTotalsBuilder.cs` | Optional `onNewCatalogKey` callback; Crane wires it to `_bridge.AnnounceCatalogAdd`. |
| Crane | `Program.Autocraft.cs` | `ReconcileAssembler` calls `BridgeAnnounceHold(asm)` after a successful Assembly-mode queue add (or when an existing assembly queue persists into this cycle). |
| Crane | `Program.AutocraftBlueprints.cs` | `[CCraft]` LCD header gains a `Goose: linked Xt ago` / `Goose: stale` / `Goose: not seen` line. |

### Implementation deviations from initial spec

- The initial design contemplated a per-assembler material feeder on Goose biased by the hold's `need` list. Goose has no per-assembler feeder; the feeder is on Crane (it has direct knowledge of what it queued). The `need=` field is preserved in the wire format for forward compatibility, but the current implementation sends it empty and Goose ignores it.
- Crane's `need` field is currently always empty: the PB API does not expose blueprint-input prerequisites without a definition-table cache that is out of scope for this PR. The hold itself is sufficient to gate Goose's balancer drain, which is the primary use case.

## 1. Overview

**Crane** is a companion script to Goose. It runs on its own programmable block, alongside Goose, and owns two production-side subsystems:

1. **Autocrafting**: drives assembler queues from a user-maintained build dictionary on a dedicated `[CCraft]` LCD. Supports both crafting (Minimum mode) and disassembly (Exact mode above target).
2. **Refinery Management**: Crane takes over each in-scope refinery's input (turns off its conveyor system) and feeds it ore by a configurable rare-to-common priority order, with per-ingot min/max thresholds that bias feeding toward ingots running low.

> **Scope note (Crane v1):** Refinery **input feeding** and **ingot threshold bias** are implemented (§5.1, §5.3, §5.4). Still deferred: per-refinery `[Refine:X]` role tags (§5.2) and the autocraft↔refinery **demand cascade** (§5.5). Refinery **output** remains Goose's responsibility.

Crane is purely additive relative to Goose. Goose continues to handle inventory sorting, stock quotas, balancers, federation, scope, and same-role tier balancing. Crane does **not** sort, does **not** manage stock containers, and does **not** drain refinery outputs; those remain Goose's responsibility. Crane only writes to assembler queues and refinery inputs/queues.

> **Refinery feeding overlap.** Goose ships its own basic refinery feeder (per-refinery ore priority list; see [Refinery Feeding](Goose-Refinery-Feeding)) for users who run Goose without Crane. The two never fight: Goose detects Crane over the Goose-Crane bridge and **disables its refinery feeder entirely** whenever a Crane peer is linked, leaving refinery input feeding to Crane. So in any grid running both scripts, Crane owns refinery input as described below; Goose's feeder is dormant.

### 1.1 Two-script Coexistence

| Concern | Goose | Crane |
|---|---|---|
| Inventory sorting | Owns | - |
| Stock container quotas | Owns | - |
| Same-role tier balancing | Owns | - |
| Reactor / gas / weapon fill | Owns | - |
| Refinery **output** drain | Owns (via sorter) | - |
| Refinery **input** feed & queue | Fallback only (disabled when Crane is linked) | Owns |
| Assembler queues & mode | - | Owns |
| Assembler **Output** drain (Assembly mode) | Owns (via sorter, mode-aware) | - |
| Assembler **Input** drain (Disassembly mode) | Owns (via sorter, mode-aware) | - |
| Assembler **Input** feed (Assembly mode, ingot top-up) | - | Owns (`StepFeedAssemblers`) |
| Assembler **Output** stage (Disassembly mode, queued components) | - | Owns (`StepFeedAssemblers`) |
| Assembler cleanup when queue empty | - | Owns (drains both sides) |
| Block-tag taxonomy (`[Stock]`, `[Locked]`, `[Ignore]`, `[P:NN]`, `[Federate]`, etc.) | Defines | Honors |

Each script has its own programmable block and its own `CustomData` config section (`[Goose]` for Goose, `[Crane]` for Crane). Neither *requires* a manually configured block group; both auto-discover the blocks they manage by building a scope from `Me.CubeGrid` plus mechanical subgrids and `[Federate]`-tagged docked grids. Each also accepts an *optional* `blockGroup` key that narrows its **managed targets** to a named terminal group (for Crane: which assemblers and refineries it drives) without changing what it scans for sources or item totals. Most coordination happens implicitly through shared SE inventories and shared on-block tag conventions. The scripts also exchange a few explicit messages over a same-grid IGC bridge (`Shared/Bridge/`): catalog sync and Crane→Goose assembler holds. The bridge is optional — each script degrades gracefully when its peer is absent. Crane does **not** ask Goose for inventory counts; it scans the grid itself (see §4.4).

## 2. Similar Functionality (Prior Art)

The build-list-on-LCD pattern is directly inspired by community scripts such as Isy's Inventory Manager and Whip's Auto Crafting Script, which use a designated LCD whose `CustomData` holds an item dictionary doubling as both config and status board. We adopt that interaction model: one block to read, one block to edit, no separate config UI.

## 3. Core Concepts

| Concept | Where it lives | Purpose |
|---|---|---|
| `[CCraft]` LCD | Any LCD or display surface | Holds the autocraft dictionary in CustomData; renders crafting status |
| Direct queue control | Every non-`[Ignore]` assembler in Crane's group | Script writes each assembler's queue itself; no SE cooperative mode (cooperative mode does not assist with disassembly) |
| Mode-split allocation | Per-tick decision | Pool is partitioned between Assemble and Disassemble modes proportional to relative queue size, ≥1 assembler per side when both queues are non-empty |
| `[Refine:X]` tag | Refinery name | Restricts which ores this refinery accepts |
| Demand cascade | Cross-step | Autocraft shortfall → ingot demand → ore demand → refinery queue priority |

## 4. Autocrafting

### 4.1 `[CCraft]` LCD CustomData Format

Crane uses a `[Crane]` INI section on the `[CCraft]` LCD's CustomData. Keys are fully-qualified `Type/Subtype`:

```
[Crane]
; Crane Autocraft: edit values to activate management.
; Replace `x` with a target number to manage that item.
; Suffix `E` = exact mode (assemble below, disassemble above).
; No suffix = minimum (assemble below, surplus allowed).
Component/SteelPlate=5000
Component/InteriorPlate=2000
Component/Construction=200E
Component/MotorComponent=x
Component/LargeTube=200
```

| Form | Mode | Behavior |
|---|---|---|
| `Type/Subtype=N` | Minimum | Craft until grid total ≥ N. No upper bound. Surplus is allowed. |
| `Type/Subtype=NE` | Exact | Assemble below N. Disassemble above N. |
| `Type/Subtype=NL` | Exact (alias) | Silent alias for `NE`. Migration window for users on earlier specs that used `L` for Limiter. |
| `Type/Subtype=x` | Ignored | Managed by Crane (line preserved in the dictionary, regenerates as new items are observed) but no quota action. This is the auto-seed default for every catalog item. |

Items resolve via `MyItemType.Parse("MyObjectBuilder_<Type>/<Subtype>")`. Unknown identifiers produce a deduped warning on the `[CError]` LCD; the line is skipped.

### 4.2 Auto-seed + Live-merge

The dictionary is **live-merged** on every cycle from the union of (a) every key currently observed on the grid (Crane's catalog) and (b) every user-edited line already in the `[Crane]` section. Keys are written alphabetically by `Type/Subtype`. New catalog items are seeded as `=x` (managed but inactive); user-edited lines are preserved verbatim, including their target/suffix.

Crane writes the dictionary only on diff. User edits to existing lines are preserved across cycles; the only automatic change is appending new catalog items as `=x`.

### 4.3 Assembler Pool Management

Crane directly controls every non-`[Ignore]` assembler in its configured group. SE's `CooperativeMode` is **not used**; it only assists with assembly, leaving disassembly serial on a single block, which makes it unsuitable for a system that needs both directions in parallel. Every managed assembler has `CooperativeMode = false` set explicitly so a manually-flipped block doesn't drift back into shared behavior.

Pool membership is recomputed each rescan: the set of all assemblers in Crane's scope, minus those tagged `[Ignore]` or `[Manual]`, and (when the optional `blockGroup` key is set) minus any assembler outside that terminal group. Order within the pool is stable across ticks (sorted by block name) so round-robin assignment doesn't churn.

### 4.4 Quota Engine + Multi-assembler Dispatch

Each engine tick (subject to dispatcher budget):

1. **Read totals.** Crane builds grid-wide item totals from its own inventory scan, the same way Goose does: every in-scope inventory-bearing block (cargo, assemblers, refineries, connectors, gas tanks, etc., minus the PB and ship controllers) is enumerated via the shared `InventoryScan.IsScannableInventoryBlock` predicate and summed by the shared `ItemTotalsBuilder` into `_itemTotals`. Because this scan and the assembler-queue read happen in the same pipeline pass, the "already have" count and the "already queued" count are temporally consistent — which is what keeps an Exact (`=NE`) quota from rubberbanding around its target. Crane only acts on assemblers and refineries; it counts items everywhere else purely to know how much already exists.
2. **Compute deltas.** For each `=N` (Minimum) entry where `actual + queued < N`, record an Assemble deficit. For each `=NE` (Exact) entry where `actual - queued > N`, record a Disassemble surplus. `queued` uses ceiling-rounding of `MyFixedPoint` queue amounts to avoid off-by-one drift on in-progress crafts.
3. **Capability filter.** For each work item, probe `IMyAssembler.CanUseBlueprint` per (assembler, blueprint) and cache the result per catalog key. Build a `capableByKey: Dictionary<string, HashSet<long>>` for items in `assembleWork`. The capability cache is **shadowed** by an EntityId-set snapshot of the pool; on pool divergence (rescan / connector flicker), the cache is cleared.
4. **Pool split with reservation.** Given pool size `P`, `assemblePending = assembleWork.Count`, `disassemblePending = disassembleWork.Count`:
   - If only one side has work: that side gets all `P`.
   - If both sides have work and `P > 1`: **reserve one assembler for Disassemble**, then proportionally split the remaining `P-1` (rounded, both sides clamped to ≥1). `reservedActive = true`.
   - If `P == 1`: assemble wins (no reservation).
5. **Reserved-assembler selection (hysteresis).** If `reservedActive` and the previously-reserved assembler is still capable of any item in the current Disassemble work-set → keep it. Otherwise pick the assembler that is capable of the most distinct items in the work-set (tiebreak: lowest EntityId). When `reservedActive` is false, the reserved id is cleared to 0.
6. **Mode-lock.** Compute desired mode per assembler. Apply only when the assembler's queue is **empty**; Crane never flips mode with non-empty work. There is no unconditional `ClearQueue()`. An assembler that cannot flip this tick stays in its current mode and is treated as not-capable for the desired side.
7. **Deficit fanout.** For each work item, `capableSlice = pool-slice ∩ capableByKey[key]`. If empty: status = `BlockedNoCapableAsm` (or `BlockedNeedsLearn` when the blueprint is unresolved). Otherwise call `SplitDeficit(demand, capableSlice.Count, minBatch=5)`:
   - `demand < minBatch` → entire deficit goes to one assembler.
   - Otherwise → `ceil(demand / N)` per assembler, last absorbs remainder.
8. **Reconcile each assembler.** For each assigned (key, share) pair on this assembler:
   - Strip pass: remove queue items not in the assignment.
   - Top-up: if `share > queuedOnThisAsm`, add the diff via `AddQueueItem`.
   - Trim surplus: if `share < queuedOnThisAsm`, trim via `RemoveQueueItem`.

The engine is **idempotent**: running it twice with no inventory change produces the same per-assembler queues, the same reserved assembler, and the same capability cache.

### 4.5 Blueprint Resolution (3-tier chain)

PB API does not expose `MyBlueprintDefinitionBase` for direct construction. Crane resolves a blueprint for each managed catalog key in this order:

1. **Cache hit**: `_blueprintMap[itemKey]`. Persisted across recompiles in the `[CCraftBlueprints]` section of the `[CCraft]` LCD CustomData. Survives user edits to the `[Crane]` section.
2. **Curated mismatch map**: for items whose blueprint subtype differs from the item subtype, Crane probes a built-in lookup table (e.g. `Construction → ConstructionComponent`, `Computer → ComputerComponent`, `Detector → DetectorComponent`, `Explosives → ExplosivesComponent`, `Girder → GirderComponent`, `Medical → MedicalComponent`, `Motor → MotorComponent`, `RadioCommunication → RadioCommunicationComponent`, `Reactor → ReactorComponent`, `Thrust → ThrustComponent`). On success, the mapping is cached and persisted.
3. **Direct probe**: `MyDefinitionId("MyObjectBuilder_BlueprintDefinition/" + itemSubtype)`. Wrapped in `try/catch`; on failure, falls through.
4. **NeedsLearn**: if the resolution chain fails, the key is flagged. A deduped warning emits to `[CError]`. **Passive learning:** every tick, Crane walks every assembler's queue and learns the blueprint subtype for any flagged key whose item subtype (or curated-map target) matches a queued blueprint. The operator manually queues one of the item to seed the cache; Crane captures the mapping on the next tick.

The `[CCraftBlueprints]` section of the `[CCraft]` LCD CustomData is written only on diff and is sorted alphabetically by catalog key:

```
[CCraftBlueprints]
Component/Construction=ConstructionComponent
Component/SteelPlate=SteelPlate
```

Items still flagged `NeedsLearn` after resolution emit a deduped `[CError]` warning; the `[CCraft]` LCD shows `BlockedNeedsLearn` for those rows.

### 4.6 Cross-script Coordination (Mode-based, No Handshake)

Crane and Goose coordinate around each managed assembler using nothing but the
assembler's current mode plus a per-script rule about which side to touch.
**There is no explicit ownership signal**: no `[CraneOwned]` tag, no IPC, no
shared lock. Each script just reads the assembler's `Mode` and acts on the side
that's safe for that mode.

#### The rule

**Goose drains the side where finished material *exits* the assembler.** The
sorter's per-block routing decision (`GetSortableInventory` in
`Goose/Program.Sorting.cs`) is mode-aware:

- `Assembly` → drain `OutputInventory` (finished components, unchanged behavior).
- `Disassembly` → drain `InputInventory` (produced ingots).

**Crane fills the side where raw material *enters* the assembler, and stages
work or cleans up as queue state demands.** The feeder
(`StepFeedAssemblers` in `Crane/Program.AutocraftFeeder.cs`) handles three cases
per assembler:

| Assembler state | Input | Output |
|---|---|---|
| **Empty queue** | Drain to any cargo container in scope | Drain to any cargo container in scope |
| **Assembly mode** | Drain non-ingots; top each known ingot type up to `assemblerIngotKeep` | *Left alone* (Goose drains it) |
| **Disassembly mode** | Drain everything (Goose also drains here; harmless overlap) | Drain non-queued items; stage each queued component up to its queued amount |

The two scripts never target the same inventory in opposing directions, so no
handshake is required. Where they overlap (Disassembly Input), both move items
the same direction (assembler → cargo); the worst case is duplicate work, not a
fight. The standard opt-out tags (`[Ignore]`, `[Manual]`, `[Locked]`) still
remove a block from both scripts' attention.

#### Sourcing pool

Crane's feeder pulls from every `IMyCargoContainer` in scope that doesn't carry
`[Ignore]`. There is no `[Stock]` deprioritization and no category-aware route
selection: first match wins. This is intentional simplicity: Goose's sorter is
responsible for *placing* items into the right containers in the first place,
so by the time Crane needs an ingot, the containers it walks already reflect
Goose's policy.

#### Edge cases

- **Goose-only setup, player flips an assembler to Disassembly manually.**
  Goose now drains the Input side (produced ingots), so disassembly output isn't
  lost, but any leftover components in the Output side are not drained by either
  script. The player can move them manually if needed.
- **Crane-only setup, no Goose running.** Crane will still queue and feed
  assemblers but will not drain finished components from `OutputInventory` in
  Assembly mode. Components accumulate until the assembler's output fills,
  which back-pressures further queueing. This is the expected outcome of running
  Crane without its sorter counterpart.
- **One-tick race when Crane flips an assembler's mode between Goose ticks.**
  Goose may briefly drain the wrong side; self-corrects on the next cycle.

## 5. Refinery Management

> **Scope note:** §5.1, §5.3, and §5.4 are **implemented in Crane v1**. §5.2 (per-refinery `[Refine:X]` role tags) and §5.5 (demand cascade) remain **deferred**. Refinery output continues to be Goose's responsibility via its sorter.

Crane manages every `IMyRefinery` in scope; the `[Ignore]` name tag excludes one. On each balancing cycle Crane sets `UseConveyorSystem = false` on each managed refinery so it owns the input feed. Configuration lives in a dedicated `[CRefine]` section of the PB CustomData (auto-populated with defaults on first parse).

### 5.1 Input Feeding & Ordering

Crane tops up each enabled refinery's `InputInventory` toward a configurable target fill (`refineryTargetFillPercent`, default 50% of input capacity), pulling ore from any in-scope cargo container in priority order (§5.3). Ore is pulled in batches; feeding for a refinery stops once its input reaches the target fill or the available ore is exhausted.

After feeding, Crane **reorders the input inventory** so its stacks follow the dynamic priority order (§5.3–§5.4), highest priority first. Because a refinery consumes the first stack in its input, this ensures the highest-priority available ore is refined next. Ores not present in the order list are left after the prioritized ones. When nothing is below its `min`, ordering follows the base priority list.

The `[CRefine]` order and thresholds are re-read whenever the PB CustomData changes (the config step runs each cycle and detects edits), so changing the order takes effect without a recompile.

### 5.2 Per-refinery Role Tagging *(deferred)*

```
Refinery [Refine:Iron,Nickel]
Refinery [Refine:Uranium]
Refinery [Refine:All]    (default if no [Refine:...] tag is present)
```

*Not implemented in v1.* The eventual design restricts which ores a given refinery accepts. Today every managed refinery accepts the full priority order.

### 5.3 Ore Priority

Refineries are fed and ordered by a configurable priority order (the `order` line in the `[CRefine]` section). Default:

1. Stone
2. Platinum
3. Uranium
4. Gold
5. Silver
6. Magnesium
7. Cobalt
8. Silicon
9. Nickel
10. Iron

Ore→ingot mapping is 1:1 by subtype name (`Ore/Iron` → `Ingot/Iron`). Stone has no corresponding single ingot, so the threshold bias (§5.4) never applies to it; it simply holds its configured position in the base order. Ice is not handled.

### 5.4 Ingot Threshold Bias (Hysteresis)

`min`/`max` thresholds drive a **hysteresis** band that decides when an ore is high priority. Each cycle Crane computes grid-wide ingot totals (cargo + refinery outputs + assembler inventories) and, per ore subtype:

- When the ingot **drops below `min`**, the ore becomes **high priority** and is bumped to the **front** of the feed/order (provided ore for it is available). Multiple bumped ores keep their relative base-order ordering.
- It **stays** high priority through the `min`–`max` band until the ingot **reaches `max`**, at which point it reverts to **normal** priority. It is still fed normally at/above `max` (no hard cap).
- `min 0` disables the bump; `max 0` means it never reverts (stays high once triggered). The latched state persists across cycles (reset on recompile).

**Defaults:** ingots without an explicit `[CRefine]` line use `refineDefaultIngotMin` (500) and `refineDefaultIngotMax` (1000). Per-ingot `<IngotSubtype> = <min>,<max>` lines override the defaults for that ingot. Example: with the defaults, Iron ingots below 500 push Iron ore to the front until Iron ingots reach 1000.

Stone is **exempt** from the threshold system: it has no single corresponding ingot (its total would always read 0 and falsely latch high priority), so it is never bumped and simply holds whatever position it has in the `order` line.

### 5.5 Demand Cascade (Closed Loop) *(deferred)*

*Not implemented in v1.* The PB API exposes no blueprint→ingot recipe, so detecting which ingot a stalled assembler is waiting on would be heuristic; this is deferred. The eventual design is triggered when an autocraft `Minimum` entry is blocked because:

- An ingredient ingot is below its required amount, AND
- Ore for that ingot exists in a non-`[Stock]` cargo container, AND
- A refinery whose `[Refine:...]` tag includes that ore exists.

Action: on the matching refinery, Crane issues:

1. `GetQueue()` snapshot
2. `ClearQueue()`
3. `AddQueueItem(<priority ore>, <enough to cover deficit>)`
4. Replay the snapshot via `AddQueueItem` so prior work resumes after the priority slug

Cascade priority is broken on next tick once the ingot deficit is satisfied. To prevent thrash, a single cascade reorder per refinery per tick is enforced; subsequent reorders within the same tick are deferred.

### 5.6 Output

Refinery `OutputInventory` is **Goose's responsibility**: its sorter drains ingots into `[Ingots]`-tagged or `[Stock]`-tagged cargo as configured. Crane adds nothing here.

## 6. Status Display: `[CCraft]` LCD

The same LCD that holds the dictionary renders status. Layout:

```
=== Crane Autocraft ===
Pool: 6 assemblers (4 Assemble / 2 Disassemble)
Queued: 12 items  ETA: 4m 18s

ITEM                TARGET   ACTUAL   STATUS
SteelPlate          5000     3210     Crafting on Assembler 1 (1240 queued)
InteriorPlate       2000     2105     OK
Construction        10000L   12300    Disassembling on Assembler 5 (2300 queued)
LargeTube           200      0        Blocked: NoBlueprint

=== Refinery Queue Override ===
[Refinery 2]: priority=Iron Ore (cascade: SteelPlate)
```

If the LCD is too small, the table truncates and a marker row indicates omission. Multi-surface LCDs follow the same surface-role convention Goose uses (`surface.0 = CCraft`, `surface.1 = Log`, etc.).

## 7. Tag & Config Summary

### Block tags (Crane-defined)

| Tag | Block type | Meaning |
|---|---|---|
| `[CCraft]` | LCD / display | Autocraft control & status board |
| `[CError]` | LCD / display | Crane error/warning log |
| `[Refine:X[,Y...]]` | Refinery | Restrict accepted ore types (`[Refine:All]` is the default) |

### Block tags inherited from Goose (honored by Crane)

| Tag | Effect in Crane |
|---|---|
| `[Stock]` | Sourcing deprioritization: Crane pulls from non-`[Stock]` cargo first, falls back to `[Stock]` only when necessary. `[Stock]` quotas are also read for the ingot-deficit signal feeding §5.4 bias. |
| `[Locked]` | Honored: locked containers are never sourced or filled by Crane. |
| `[Ignore]` | Production block is invisible to Crane (queue, mode, inputs untouched). |
| `[Manual]` | Production block is invisible to Crane. Functionally identical to `[Ignore]` from Crane's perspective; semantic distinction is preserved for the user's benefit. |
| `[Federate]` | Production blocks on federated-connected grids participate in Crane's pool. |
| `[P:NN]` | Not used by Crane (priority is a sorter concept). |

### `[Crane]` INI keys (on Crane's PB)

| Key | Default | Purpose |
|---|---|---|
| `enableAutocraft` | `true` | Master switch for the autocraft engine |
| `enableConnectorFederation` | `true` | When `true`, `[Federate]`-tagged connectors on this PB's grid admit the docked remote grid into Crane's scope |
| `enableRefineryBalancing` | `true` | Master switch for refinery balancing (input feed + conveyor takeover) |
| `refineryTargetFillPercent` | `50` | Target % of refinery input capacity Crane tops each input toward |
| `refineDefaultIngotMin` | `500` | Default low watermark: ingots below this (no explicit `[CRefine]` line) make their ore high priority |
| `refineDefaultIngotMax` | `1000` | Default high watermark: a high-priority ingot reverts to normal once it reaches this |
| `autocraftMaxQueueDepth` | `100` | Per-assembler cap on queued units of a single item type (overflow spills to the next round-robin assembler) |
| `assemblerIngotKeep` | `50` | Per-ingot floor the feeder maintains in each assembler's Input inventory while it has assembly work queued (units). |

Refinery balancing is configured in a separate `[CRefine]` section (auto-populated on first parse):

```ini
[CRefine]
order = Stone,Platinum,Uranium,Gold,Silver,Magnesium,Cobalt,Silicon,Nickel,Iron
; Per-ingot thresholds:  <IngotSubtype> = <min>,<max>
;   ingot below min -> ore becomes high priority (bumped to the front)
;   stays high until ingot reaches max, then reverts to normal (still fed)
;   omitted ingots use refineDefaultIngotMin/Max (500/1000)
; Iron = 5000,8000
```

## 8. Dispatcher Integration

Crane runs its own dispatcher (the shared `WorkDispatcher` class, same pattern Goose uses; see Goose's [Technical Architecture Design](Technical-Architecture-Design#cycle-management)). Crane's per-tick step list (Crane v1):

1. `StepRebuildScopeIfDue`: refresh `_scopeGrids` via shared `ScopeBuilder` when needed.
2. `StepRescanIfDue`: discover blocks in the configured group; classify assemblers, `[CCraft]` LCDs, `[CError]` LCDs.
3. `StepParseConfigIfDirty`: parse the PB's `[Crane]` CustomData; live-merge default keys back into the PB.
4. `StepScanInventories`: build `_itemTotals` via shared `ItemTotalsBuilder` over the managed scope; records new types into the catalog.
5. `StepLoadCCraftConfig`: parse the `[Crane]` section of the `[CCraft]` LCD CustomData; live-merge the catalog into it.
6. `StepQuotaEngine`: diff targets vs actuals; produce assemble/disassemble work lists.
7. `StepAssemblerPool`: refresh pool snapshot; compare against the capability-cache shadow; clear cache on divergence.
8. `StepDispatchAndReconcile`: pool split with reservation; capability filter; deficit fanout; per-assembler reconcile (strip + top-up + trim).
9. `StepFeedAssemblers`: per-assembler material feeder. Drains mode-mismatched items into cargo, tops ingots in Input up to `assemblerIngotKeep` while assembling, stages queued components into Output while disassembling, drains both sides when the queue is empty. See §4.6.
10. `StepBalanceRefineries`: claim refinery inputs (conveyor off), compute grid ingot/ore totals, build the dynamic feed order (base order + below-min bumps + max-cap drops), top up each enabled refinery's input toward `refineryTargetFillPercent`, then reorder the input so the highest-priority ore is consumed first. See §5.
11. `StepRenderStatus`: render `[CCraft]` status + `[CError]` warning surfaces; passive blueprint learning; persist `[CCraftBlueprints]` on diff.
12. `StepPersistCatalog`: write the catalog to Storage on diff.

All steps respect a `BudgetExceeded()` / `YieldReason` contract; partial work resumes next tick. PB's 50K-instruction limit is the hard ceiling; Crane defaults to probe-then-bulk for inventory work and an early-exit budget check in non-iterator helpers.

## 9. Interactions with Goose

| Goose feature | Crane interaction |
|---|---|
| `[Stock]` container quotas | Goose-owned. Crane no longer parses `[Stock]` quotas; the feeder pulls from any cargo container in scope. Goose's sorter still places items into `[Stock]` containers per the user's quotas. |
| `[Stock]` quota syntax (`M`/`L`/exact/`All`) | Goose-side syntax only. The `[CCraft]` quota syntax (no suffix = Minimum, `E` = Exact, `x` = ignore) is independent. |
| `[Locked]` | Honored by Crane: locked containers are never sourced or filled. |
| `[Ignore]` / `[Manual]` on assemblers/refineries | Skipped entirely by Crane; queue, mode, and inputs untouched. |
| `[Federate]` connectors | Production blocks on federated grids participate in Crane's pool. |
| Same-role `[P:NN]` balancing | Not relevant to Crane; continues to run on the Goose side. |
| Reactor / gas / weapon balancing | Not relevant to Crane; continues to run on the Goose side. |
| Refinery **output** drain | Goose's job. Crane writes refinery inputs and queue; Goose pulls ingots out. |
| Assembler **Input** supply (Assembly mode) | Crane's feeder (`StepFeedAssemblers`) tops ingots in `InputInventory` up to `assemblerIngotKeep`. Goose's sorter doesn't push anything into the Input side. |
| Assembler **Output** drain (Assembly mode) | Goose's sorter drains finished components per its category routing. Crane leaves the Output side alone in Assembly mode. |
| Assembler **Input** drain (Disassembly mode) | Goose's sorter drains produced ingots (mode-aware behavior in `GetSortableInventory`). Crane also drains here as part of the per-tick feeder pass; the overlap is harmless (both move ingots → cargo). |
| Assembler **Output** stage (Disassembly mode) | Crane's feeder stages each queued component into `OutputInventory` so the disassembler has material to break down. Goose leaves the Output side alone in Disassembly mode. |

## 10. Crane Scope vs Future

**In Crane v1 (this release):**

- `[CCraft]` LCD: dictionary parsing with `=x` sentinel + `E` Exact suffix, auto-seed via live-merge, status render
- Direct queue control across the full assembler pool (no SE cooperative mode)
- Multi-assembler dispatch: capability filter, deficit fanout (`SplitDeficit`), pool split with reservation, mode-lock (no flip with non-empty queue)
- Reserved-assembler hysteresis for stable Disassemble side
- Capability cache with EntityId-shadow drift detection
- 3-tier blueprint resolution (cache → curated map → direct probe → NeedsLearn) with passive queue-observation learning
- `[CCraftBlueprints]` persistence in the `[CCraft]` LCD CustomData (write-on-diff)
- Per-assembler material feeder (`StepFeedAssemblers`): drains mode-mismatched items, tops up ingots while assembling, stages components while disassembling, drains both sides when idle. Coordinates with Goose's mode-aware sorter via the rule in §4.6, with no explicit ownership signal.
- Refinery balancing: conveyor takeover + input feeding and stack reordering by configurable ore priority (`[CRefine] order`), per-ingot min/max threshold bias, `[Ignore]` opt-out. See §5.
- INI keys per §7 (autocraft + refinery balancing)

**Deferred to Crane v2+:**

- Refinery management: per-refinery `[Refine:X]` role tags, the autocraft↔refinery demand cascade
- Build-list / one-off project queueing (`craft 10 Reactor` argument)
- Per-category assembler tagging (e.g. `[Craft:Components]` to dedicate specific assemblers to a category)
- Per-queue-item ETA aggregation across the full queue
- `[CIngotPlan]` preview LCD (forecasted ingot production rate)
- Auto-blueprint discovery without manual seed
- Cross-grid production over wireless / antennas
- IPC channel with Goose (e.g. shared catalog or live deficit signal) to avoid each script independently parsing `[Stock]` CustomData


## Goose Coordination (Catalog Sync & Assembler Holds)

When Goose runs on the same grid, Crane and Goose exchange traffic on a low-traffic IGC channel (`se.goose.bridge.v1`):

- **Catalog convergence.** Every time either side observes a new item type, it announces the key to the peer. After bootstrap, both scripts agree on the full set of known `Type/Subtype` keys, so a `[CCraft]` quota template is never blocked by an ingot that only Goose has seen (or vice versa).
- **Assembler holds.** Each cycle Crane dispatches blueprints, it broadcasts an `assemblerHold` for every assembler with active assembly-mode work. Goose's balancer treats held assemblers as not-a-source: ingots staged into an input inventory stay there long enough for the assembler to consume them.

The hold's TTL is `assemblerHoldTtlTicks` (default 30 main-loop ticks ≈ 5s at Update10). Crane's `[CCraft]` LCD shows the peer status (`Goose: linked Nt ago` / `Goose: stale` / `Goose: not seen`).

When `enableBridge=false` (on either side) or no peer is present, autocraft behaves exactly as before. See the Technical Architecture Design's "Goose ↔ Crane Bridge" section for the full protocol.

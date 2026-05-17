## 1. Overview

V2 introduces two new managed subsystems on top of the V1 sorter:

1. **Autocrafting** — drives assembler queues from a user-maintained build dictionary on a dedicated `[GCraft]` LCD. Supports both crafting (Minimum quota) and disassembly (Limiter quota).
2. **Refinery Management** — feeds ores into refineries, prioritizes the queue, and supports per-refinery role tagging.

The two subsystems are coupled: an autocraft entry that lacks the required ingot can reach back into refinery queues to **prioritize the missing ore**, closing the loop from finished-component demand all the way down to ore processing.

V2 is purely additive — V1 stock containers, balancers, federation, scope, and same-role tier balancing all behave unchanged. Production blocks were already discovered in V1; V2 wires up their input side and queue control.

> **Implementation status:** the autocrafting half is shipping first (see PRs against `feat/autocraft-blueprint-resolver` and `feat/autocraft-engine`); refinery management and the demand cascade are still on the roadmap and remain documented below as designed.

## 2. Similar Functionality (Prior Art)

The build-list-on-LCD pattern is directly inspired by community scripts such as Isy's Inventory Manager and Whip's Auto Crafting Script, which use a designated LCD whose `CustomData` holds an item dictionary doubling as both config and status board. We adopt that interaction model: one block to read, one block to edit, no separate config UI.

## 3. Core Concepts

| Concept | Where it lives | Purpose |
|---|---|---|
| `[GCraft]` LCD | Any LCD or display surface | Holds the autocraft dictionary in CustomData; renders crafting status |
| Direct queue control | Every non-`[Ignore]` assembler | Script writes each assembler's queue itself; no SE cooperative mode (cooperative mode does not assist with disassembly) |
| Mode-split allocation | Per-tick decision | Pool is partitioned between Assemble and Disassemble modes proportional to relative queue size, ≥1 assembler per side when both queues are non-empty |
| `[Refine:X]` tag | Refinery name | Restricts which ores this refinery accepts |
| Demand cascade | Cross-step | Autocraft shortfall → ingot demand → ore demand → refinery queue priority |

## 4. Autocrafting

### 4.1 `[GCraft]` LCD CustomData Format

The LCD's CustomData has two sections. The `[Goose]` section holds the user-managed quota dictionary; the auto-generated `[GCraftBlueprints]` section persists resolved blueprint mappings so they survive a programmable block swap.

```
[Goose]
Component/SteelPlate=5000
Component/InteriorPlate=2000
Component/Construction=10000E
Component/MotorComponent=x
Component/LargeTube=200
Component/Computer=x

[GCraftBlueprints]
; Auto-generated. User-typed entries here win on conflict.
; Format: <Type>/<Subtype>=<MyDefinitionId>
Component/Construction=MyObjectBuilder_BlueprintDefinition/ConstructionComponent
Component/SteelPlate=MyObjectBuilder_BlueprintDefinition/SteelPlate
```

| Form | Mode | Behavior |
|---|---|---|
| `Item=N` | Minimum (default, no suffix) | Craft until grid total ≥ N. No upper bound. Surplus is allowed. |
| `Item=NE` (or `Ne`) | Exact | Hold grid total at exactly N — craft when below, disassemble when above. Bidirectional. |
| `Item=x` (or `X`) | Ignore | Default value for every catalog item. Line is kept in the dictionary but the item is unmanaged. Replace `x` with a count to start managing. |

The legacy `L` suffix from earlier versions (where it meant "Limiter — disassemble surplus only") is still accepted as a silent alias for `E` and now behaves bidirectionally. Old configs continue to load without errors; on the next live-merge they're preserved verbatim. The earlier `M` suffix has been removed — the bare integer is the Minimum form.

Every catalog item is rendered as an **active** line. The default value is the literal `x`, meaning "ignore this item." To start managing an item, replace `x` with a count (`5000`, `10000E`). To stop managing it again, set the value back to `x`. The dictionary is always the source of truth — there are no commented-out hint lines for items.

`Item` is the fully-qualified catalog key (`Type/Subtype`, e.g. `Component/SteelPlate`) — the same form used by V1 stock container quotas. Unknown identifiers (and malformed values that aren't `x`, a count, or `count[E]`) produce a deduped warning via the existing `_warnings` channel; the line is skipped. A dedicated `[GError]` LCD destination is still on the roadmap.

User-typed lines in the `[GCraftBlueprints]` section override anything the resolver would auto-fill for that key and are preserved verbatim by the live-merge writer.

### 4.2 Auto-seed on First Initialization

The first time the script sees a `[GCraft]` LCD with empty CustomData (or a `[Goose]` section that has no items yet), the live-merge writer renders every known catalog item as `key=x`. There is no separate "starter count" pass — the user activates management by editing values from `x` to a real count. As the catalog grows (new items appear on the grid, modded items get discovered), additional lines are appended in alphabetical order, each defaulting to `x`. Existing active quota lines are preserved verbatim; only the on-disk text is rewritten when the merged content actually differs from what the LCD already shows.

### 4.3 Assembler Pool Management

The script directly controls every non-`[Ignore]` assembler's queue. SE's `CooperativeMode` is **not used** — it only assists with assembly, leaving disassembly serial on a single block, which makes it unsuitable for a system that needs both directions in parallel. Every managed assembler has `CooperativeMode = false` set explicitly so a manually-flipped block doesn't drift back into shared behavior.

Pool membership is recomputed each rescan: the set of all assemblers in scope, minus those tagged `[Ignore]`. Order within the pool is stable across ticks — assemblers are sorted by `EntityId` so renaming a block doesn't shuffle queue assignments and the round-robin distributor is idempotent.

### 4.4 Quota Engine

Each engine tick (subject to dispatcher budget):

1. **Read totals.** Pull current grid totals for every managed item from the V1 catalog.
2. **Compute deltas.** For each `Item=N` (Minimum) entry where `actual < N`, record a deficit of `N − actual`. For each `Item=NE` (Exact) entry: if `actual < N`, record a deficit of `N − actual` (assemble side); if `actual > N`, record a surplus of `actual − N` (disassemble side). Items at `actual == N` are status `OK` regardless of mode.
3. **Build work lists.** `assembleList` = deficits sorted by dependency priority (items needed as ingredients by other deficits go first). `disassembleList` = surpluses, no special ordering.
4. **Mode-split the pool.** Let `A` = total units in `assembleList`, `D` = total units in `disassembleList`, `P` = pool size. Allocate:
   - If `D == 0`: all `P` assemblers in Assemble mode.
   - If `A == 0`: all `P` assemblers in Disassemble mode.
   - Else: `assembleCount = max(1, round(P × A / (A + D)))`; `disassembleCount = max(1, P − assembleCount)`. Both sides get at least one assembler. If `P == 1`, the single assembler takes whichever side has more pending units (ties → Assemble).
5. **Assign assemblers to sides.** Walk the stable-sorted pool: first `assembleCount` assemblers go to Assemble, remainder go to Disassemble. An assembler whose mode changes has its queue cleared before the new mode is set, so leftover work doesn't run in the wrong direction.
6. **Distribute work by item type, round-robin.** For each list (`assembleList`, `disassembleList`), iterate items in priority order. Each *item type* is assigned to one assembler from its mode-side via round-robin (next pointer advances per type). All units of a given item type stay on the same assembler — keeping batches grouped — unless the type's batch exceeds `autocraftMaxQueueDepth`, in which case overflow spills to the next round-robin assembler. The per-side round-robin pointer persists across ticks so cumulative load stays even.
7. **Reconcile each assembler's queue.** For each assembler, compare its current `GetQueue()` against the items assigned to it:
   - If the queued amount of an assigned item already covers the assignment, leave it.
   - If under-covering, top up via `AddQueueItem`.
   - If queued items are no longer assigned (because of mode flip, type reassignment, or quota satisfied), `RemoveQueueItem`.

The engine is idempotent: running it twice with no inventory change produces the same per-assembler queues.

### 4.5 Blueprint Resolution

`MyDefinitionId.TryParse(string, out MyDefinitionId)` and `IMyAssembler.CanUseBlueprint(MyDefinitionId)` **are** in the PB allowlist, so the resolver runs a strict chain for each catalog key. First match wins and is cached in the in-memory blueprint map; the cache is then persisted through the `[GCraftBlueprints]` section on every live-merge.

1. **Cache / persisted map.** Hit on the previous tick or restored from the LCD's `[GCraftBlueprints]` section.
2. **Curated mismatch map.** A small static dictionary covering the vanilla items whose blueprint subtype is *not* a 1:1 match of the item subtype — `Construction → ConstructionComponent`, `Computer → ComputerComponent`, `Detector → DetectorComponent`, `Explosives → ExplosivesComponent`, `Girder → GirderComponent`, `Medical → MedicalComponent`, `Motor → MotorComponent`, `RadioCommunication → RadioCommunicationComponent`, `Reactor → ReactorComponent`, `Thrust → ThrustComponent`. Each candidate is validated via `CanUseBlueprint` against any assembler in the pool.
3. **Auto-probe.** Build the candidate `MyObjectBuilder_BlueprintDefinition/<Subtype>` and, as a safety net, `<Subtype>Component`. Vanilla items not in the curated map (most ammo, plates, glass, tubes, etc.) and modded items whose blueprint subtype matches the item subtype resolve here without any user action.
4. **Learning (passive observation).** Items still unresolved are flagged `Blocked: NeedsLearn`. Each tick the engine snapshots every managed assembler's `GetQueue()`; when the user queues one of the item manually, the engine records the captured blueprint into the map and the warning clears.

Items whose blueprint cannot be resolved produce a deduped warning via `LogWarningOnce` and are skipped (not counted as queued). The `[GCraft]` LCD shows `Blocked: NeedsLearn` for those rows.

### 4.6 Sourcing Inputs

Components / ingots required by queued items are pulled by V1's existing sorter — every assembler's `InputInventory` accepts the items it needs for its own queue, and the `Stock` container quotas continue to govern bulk staging. No autocraft-specific transfer logic is needed for assembly; the existing sorter handles supply.

For disassembly, the items being broken down are pulled into the `InputInventory` of whichever Disassemble-mode assembler holds that item type's queue. Sources are tried in this order: any non-`[Stock]` cargo first, then `[Stock]`-tagged containers last — user-protected stockpiles aren't drained unless nothing else has the surplus. Round-robin grouping (§4.4 step 6) means a given item type's surplus pulls toward exactly one assembler, so the sorter doesn't fragment a stack across multiple inputs.

## 5. Refinery Management

### 5.1 Input Feeding

Extends V1's consumer-balancing pattern. `ConsumerKind` gains a `Refinery` value. `ProbeConsumerKind()` recognizes refineries and probes their input inventory for ore acceptance using the existing probe-then-bulk pattern. Ore is pulled from any non-`[Stock]` cargo into the refinery's `InputInventory` up to a configurable per-refinery target volume (default: fill to 50% of input capacity).

### 5.2 Per-refinery Role Tagging

```
Refinery [Refine:Iron,Nickel]
Refinery [Refine:Uranium]
Refinery [Refine:All]    (default if no [Refine:...] tag is present)
```

Tag values are matched against the ore subtype names (`Iron`, `Nickel`, `Uranium`, `Stone`, etc.). Modded ores work as long as the user types the subtype name. The script never feeds an ore into a refinery whose `[Refine:...]` set excludes it. If multiple refineries qualify for a given ore, the one with the most input capacity available wins.

### 5.3 Ore Priority

Refineries with empty queues and matching role tags are fed ore in this default priority order (configurable via `orePriority` INI key):

1. Uranium
2. Platinum
3. Gold
4. Silver
5. Magnesium
6. Cobalt
7. Nickel
8. Iron
9. Silicon
10. Stone
11. (any others — alphabetical)

Already-queued refineries are left alone unless overridden by the cascade (5.5).

### 5.4 Ingot Quota Bias

If an `[GCraft]` Limiter (`L`) entry or a Stock container with an ingot quota in deficit (`actual < target`) exists, refinery feeding biases toward ores that produce that ingot. Bias is a tiebreaker, not a hard override — if all role-matching refineries are already busy with higher-priority ore (uranium), the bias does not preempt them. See 5.5 for the harder override.

### 5.5 Demand Cascade (Closed Loop)

Triggered when an autocraft `Minimum` entry is blocked because:

- An ingredient ingot is below its required amount, AND
- Ore for that ingot exists in a non-`[Stock]` cargo container, AND
- A refinery whose `[Refine:...]` tag includes that ore exists.

Action: on the matching refinery, the script issues:

1. `GetQueue()` snapshot
2. `ClearQueue()`
3. `AddQueueItem(<priority ore>, <enough to cover deficit>)`
4. Replay the snapshot via `AddQueueItem` so prior work resumes after the priority slug

Cascade priority is broken on next tick once the ingot deficit is satisfied. To prevent thrash, a single cascade reorder per refinery per tick is enforced; subsequent reorders within the same tick are deferred.

### 5.6 Output

V1 already drains refinery `OutputInventory` via the sorter — ingots flow into `[Ingots]`-tagged or `[Stock]`-tagged cargo as configured. V2 adds nothing here.

## 6. Status Display: `[GCraft]` LCD

The same LCD that holds the dictionary renders status. Layout:

```
=== Goose Autocraft ===
Pool: 6 assemblers (4 Assemble / 2 Disassemble)

ITEM                TARGET   ACTUAL   STATUS
SteelPlate          5000     3210     Crafting (1240 queued)
InteriorPlate       2000     2105     OK
Construction        10000L   12300    Disassembling (2300 queued)
LargeTube           200      0        Blocked: NeedsLearn
```

Status values: `OK`, `Crafting`, `Disassembling`, `Blocked: NeedsLearn` (resolver failed; queue the item manually so observation can capture the blueprint), `Blocked: NoAssembler` (pool is empty), `Disabled` (`enableAutocraft=false`).

ETA / aggregate queued counts are deferred — `MyBlueprintDefinitionBase.BaseProductionTime` is not reliably in the PB allowlist. The header line and per-row "queued" counter use the engine's own per-tick tally instead.

If the LCD is too small, the table truncates by surface clip; multi-surface LCDs render to surface 0 only in v1 (multi-surface routing — e.g. `surface.0 = GCraft`, `surface.1 = Log` — is deferred along with the refinery override panel).

## 7. Tag & Config Summary (Additions Over V1)

### Block tags

| Tag | Block type | Meaning |
|---|---|---|
| `[GCraft]` | LCD / display | Autocraft control & status board |
| `[Refine:X[,Y...]]` | Refinery | Restrict accepted ore types (`[Refine:All]` is the default) |

V1 tags (`[Stock]`, `[Locked]`, `[Ignore]`, `[NoBalance]`, `[P:NN]`, `[Federate]`, `[NoSubgrid]`, `[Manual]`, `[Custom]`) all keep their V1 meaning and apply to production blocks where relevant.

### `[Goose]` INI keys

| Key | Default | Status | Purpose |
|---|---|---|---|
| `enableAutocraft` | `true` | shipped | Master switch for the autocraft engine |
| `autocraftMaxQueueDepth` | `100` | shipped | Per-assembler cap on queued units of a single item type (overflow spills to the next round-robin assembler); clamped 1–100000 |
| `enableRefineryManagement` | `true` | deferred | Master switch for refinery feed + cascade |
| `refineryInputFillPercent` | `50` | deferred | Target % of refinery input volume to keep filled |
| `orePriority` | `Uranium,Platinum,Gold,Silver,Magnesium,Cobalt,Nickel,Iron,Silicon,Stone` | deferred | Ore feed order for idle refineries |

## 8. Dispatcher Integration

Algorithmic detail belongs in the [Technical Architecture Design](Technical-Architecture-Design#cycle-management). Functionally, V2 introduces new steps inserted after V1's `StepBalanceSameRoleContainers`.

**Shipping with the autocraft PR:**

1. `StepDiscoverGCraftLCD` — locate the `[GCraft]`-tagged text panel within scope (first match wins; subsequent duplicates produce a one-shot warning).
2. `StepUpdateAutocraftCfg` — parse the LCD's CustomData on dirty (`[Goose]` quotas + `[GCraftBlueprints]` user overrides).
3. `StepRunAutocraftEngine` — diff targets vs actuals, allocate the assembler pool between Assemble and Disassemble, distribute work round-robin by item type, reconcile each assembler's queue, and observe queues for passive learning.
4. `StepRenderGCraftLCD` — live-merge the LCD CustomData (write-on-diff) and render the status surface.

**Deferred along with refinery management:**

- `StepFeedRefineries` — push ore into refinery inputs by role.
- `StepUpdateRefineryQueues` — apply priority + cascade overrides.

All steps respect the existing `BudgetExceeded()` / `YieldReason` contract; partial work resumes next tick.

## 9. Interactions with V1 Features

| V1 feature | V2 interaction |
|---|---|
| Stock container quotas | Authoritative for ingot/component reserves; autocraft sources from non-`[Stock]` first |
| `[Stock]` quota syntax (`M`/`L`/exact/`All`) | Reused verbatim by `[GCraft]` (no suffix = Minimum, `L` = Limiter; exact and `All` are not used by autocraft) |
| `[Locked]` | Honored — locked containers are never sourced or filled, including by autocraft inputs |
| `[Ignore]` on assemblers | Skipped entirely; never enrolled in the autocraft pool, queue and mode untouched |
| `[Federate]` connectors | Production blocks on federated grids participate fully |
| Same-role `[P:NN]` balancing | Unchanged; runs independently |
| Reactor / gas / weapon balancing | Unchanged; runs independently |

## 10. V2 Scope vs Future

**Shipping (autocraft half):**

- `[GCraft]` LCD: dictionary parsing, auto-seed, live-merge, status render
- `[GCraftBlueprints]` section: persisted resolver map with user-override precedence
- Curated mismatch map + auto-probe blueprint resolution; learning falls back to passive `GetQueue()` observation
- Direct queue control across the full assembler pool (no SE cooperative mode); `MyAssemblerMode.Assembly` / `Disassembly` mode flips
- Round-robin work distribution grouped by item type, per-tick proportional Assemble/Disassemble allocation, stable EntityId ordering for idempotency
- Disassembly via `L`-suffix quotas
- `enableAutocraft` and `autocraftMaxQueueDepth` INI keys (per §7)

**Deferred (refinery half + nice-to-haves):**

- Refinery input feeding with `[Refine:X]` role tags
- Ore priority order (configurable)
- Demand cascade from autocraft → refinery queue
- `[GError]` LCD destination (warnings still flow through the existing `_warnings` channel)
- Build-list / one-off project queueing (`craft 10 Reactor` argument)
- Per-category assembler tagging (e.g. `[Craft:Components]` to dedicate specific assemblers to a category instead of round-robin)
- Per-queue-item ETA aggregation across the full queue
- `[GIngotPlan]` preview LCD (forecasted ingot production rate)
- Multi-surface routing on the `[GCraft]` LCD
- Cross-grid production over wireless / antennas

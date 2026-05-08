# Production Management — Functional Design (V2)

> **Status:** Design — not yet implemented. Companion to [Inventory Sorter ‐ Functional Design](Inventory-Sorter-%E2%80%90-Functional-Design) (V1). Algorithmic detail and dispatcher wiring live in [Technical Architecture Design](Technical-Architecture-Design).

## 1. Overview

V2 introduces two new managed subsystems on top of the V1 sorter:

1. **Autocrafting** — drives assembler queues from a user-maintained build dictionary on a dedicated `[GCraft]` LCD. Supports both crafting (Minimum quota) and disassembly (Limiter quota).
2. **Refinery Management** — feeds ores into refineries, prioritizes the queue, and supports per-refinery role tagging.

The two subsystems are coupled: an autocraft entry that lacks the required ingot can reach back into refinery queues to **prioritize the missing ore**, closing the loop from finished-component demand all the way down to ore processing.

V2 is purely additive — V1 stock containers, balancers, federation, scope, and same-role tier balancing all behave unchanged. Production blocks were already discovered in V1; V2 wires up their input side and queue control.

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

```
SteelPlate=5000
InteriorPlate=2000
Construction=10000L
# MotorComponent=500
LargeTube=200
```

| Form | Mode | Behavior |
|---|---|---|
| `Item=N` | Minimum | Craft until grid total ≥ N. No upper bound. Surplus is allowed. |
| `Item=NL` | Limiter | Cap grid total at N. Disassemble surplus over N. |
| `# Item=N` | Disabled | Line is parsed but ignored. Lets users keep targets noted but unmanaged. |

`Item` resolves against the same name catalog used by V1 sort categories. Unknown identifiers produce a deduped warning on the `[GError]` LCD; the line is skipped.

### 4.2 Auto-seed on First Initialization

The first time the script sees an `[GCraft]` LCD whose CustomData is empty (or contains only the `[Goose]` header with no items), it populates the dictionary with **every component-class item currently present on the managed grid**, each set to its current count, all uncommented in `Minimum` mode. The user then prunes/tunes the list. This mirrors the live-merge philosophy already used for Stock container CustomData (preserves user edits, appends new items as the catalog grows; only writes on diff).

### 4.3 Assembler Pool Management

The script directly controls every non-`[Ignore]` assembler's queue. SE's `CooperativeMode` is **not used** — it only assists with assembly, leaving disassembly serial on a single block, which makes it unsuitable for a system that needs both directions in parallel. Every managed assembler has `CooperativeMode = false` set explicitly so a manually-flipped block doesn't drift back into shared behavior.

Pool membership is recomputed each rescan: the set of all assemblers in scope, minus those tagged `[Ignore]`. Order within the pool is stable across ticks (sorted by block name) so round-robin assignment doesn't churn.

### 4.4 Quota Engine

Each engine tick (subject to dispatcher budget):

1. **Read totals.** Pull current grid totals for every managed item from the V1 catalog.
2. **Compute deltas.** For each `Item=N` (Minimum) entry where `actual < N`, record a deficit of `N − actual`. For each `Item=NL` (Limiter) entry where `actual > N`, record a surplus of `actual − N`.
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

PB API does not expose `MyBlueprintDefinitionBase` for direct construction. Resolution strategy (full detail in implementation spec):

- **Primary:** cache blueprint references seen in any assembler's `GetQueue()` over the lifetime of the script. The cache is keyed by `MyDefinitionId` and shared across the whole pool, so any assembler that has ever processed an item teaches the cache for the rest.
- **Bootstrap:** to seed the cache, the user can manually queue one of each item they want managed. The script captures the blueprint reference on the next tick and the manual queue is then reconciled away by the engine.
- **Future:** investigate whether `MyDefinitionId.TryParse` + a hidden lookup path can resolve blueprints without manual seeding.

Items whose blueprint cannot be resolved produce a deduped `[GError]` warning and are skipped (not counted as queued). The `[GCraft]` LCD shows `Status: NoBlueprint` for those rows.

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
Queued: 12 items  ETA: 4m 18s

ITEM                TARGET   ACTUAL   STATUS
SteelPlate          5000     3210     Crafting on Assembler 1 (1240 queued)
InteriorPlate       2000     2105     OK
Construction        10000L   12300    Disassembling on Assembler 5 (2300 queued)
LargeTube           200      0        Blocked: NoBlueprint

=== Refinery Queue Override ===
[Refinery 2]: priority=Iron Ore (cascade: SteelPlate)
```

If the LCD is too small, the table truncates and a marker row indicates omission. Multi-surface LCDs follow the existing V1 surface-role convention (`surface.0 = GCraft`, `surface.1 = Log`, etc.).

## 7. Tag & Config Summary (Additions Over V1)

### Block tags

| Tag | Block type | Meaning |
|---|---|---|
| `[GCraft]` | LCD / display | Autocraft control & status board |
| `[Refine:X[,Y...]]` | Refinery | Restrict accepted ore types (`[Refine:All]` is the default) |

V1 tags (`[Stock]`, `[Locked]`, `[Ignore]`, `[NoBalance]`, `[P:NN]`, `[Federate]`, `[NoSubgrid]`, `[Manual]`, `[Custom]`) all keep their V1 meaning and apply to production blocks where relevant.

### `[Goose]` INI keys

| Key | Default | Purpose |
|---|---|---|
| `enableAutocraft` | `true` | Master switch for the autocraft engine |
| `enableRefineryManagement` | `true` | Master switch for refinery feed + cascade |
| `refineryInputFillPercent` | `50` | Target % of refinery input volume to keep filled |
| `orePriority` | `Uranium,Platinum,Gold,Silver,Magnesium,Cobalt,Nickel,Iron,Silicon,Stone` | Ore feed order for idle refineries |
| `autocraftMaxQueueDepth` | `100` | Per-assembler cap on queued units of a single item type (overflow spills to the next round-robin assembler) |

## 8. Dispatcher Integration

Algorithmic detail belongs in the [Technical Architecture Design](Technical-Architecture-Design#cycle-management). Functionally, V2 introduces five new steps inserted after V1's `StepBalanceConsumers`:

1. `StepFeedRefineries` — push ore into refinery inputs by role
2. `StepUpdateRefineryQueues` — apply priority + cascade overrides
3. `StepUpdateAutocraftConfig` — parse `[GCraft]` LCD CustomData (only on dirty)
4. `StepRunAutocraftEngine` — diff targets vs actuals, allocate the assembler pool between Assemble and Disassemble, distribute work round-robin by item type, reconcile each assembler's queue
5. `StepRenderGCraftLCD` — rebuild the status display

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

**In V2:**

- `[GCraft]` LCD: dictionary parsing, auto-seed, live-merge, status render
- Direct queue control across the full assembler pool (no SE cooperative mode)
- Round-robin work distribution grouped by item type, per-tick proportional Assemble/Disassemble mode allocation
- Disassembly via `L`-suffix
- Refinery input feeding with `[Refine:X]` role tags
- Ore priority order (configurable)
- Demand cascade from autocraft → refinery queue
- INI keys per §7

**Deferred to V3+:**

- Build-list / one-off project queueing (`craft 10 Reactor` argument)
- Per-category assembler tagging (e.g. `[Craft:Components]` to dedicate specific assemblers to a category instead of round-robin)
- Per-queue-item ETA aggregation across the full queue
- `[GIngotPlan]` preview LCD (forecasted ingot production rate)
- Auto-blueprint discovery without manual seed
- Cross-grid production over wireless / antennas

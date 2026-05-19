## 1. Overview

**Crane** is a companion script to Goose. It runs on its own programmable block, alongside Goose, and owns two production-side subsystems:

1. **Autocrafting** — drives assembler queues from a user-maintained build dictionary on a dedicated `[CCraft]` LCD. Supports both crafting (Minimum quota) and disassembly (Limiter quota).
2. **Refinery Management** — feeds ores into refineries, prioritizes the queue, and supports per-refinery role tagging.

The two subsystems are coupled internally: an autocraft entry that lacks the required ingot can reach back into refinery queues to **prioritize the missing ore**, closing the loop from finished-component demand all the way down to ore processing.

Crane is purely additive relative to Goose. Goose continues to handle inventory sorting, stock quotas, balancers, federation, scope, and same-role tier balancing. Crane does **not** sort, does **not** manage stock containers, and does **not** drain refinery outputs — those remain Goose's responsibility. Crane only writes to assembler queues and refinery inputs/queues.

### 1.1 Two-script Coexistence

| Concern | Goose | Crane |
|---|---|---|
| Inventory sorting | Owns | — |
| Stock container quotas | Owns | Reads (as sourcing hint) |
| Same-role tier balancing | Owns | — |
| Reactor / gas / weapon fill | Owns | — |
| Refinery **output** drain | Owns (via sorter) | — |
| Refinery **input** feed & queue | — | Owns |
| Assembler queues & mode | — | Owns |
| Block-tag taxonomy (`[Stock]`, `[Locked]`, `[Ignore]`, `[P:NN]`, `[Federate]`, etc.) | Defines | Honors |

Each script has its own programmable block, its own configured block group, and its own `CustomData` config section (`[Goose]` for Goose, `[Crane]` for Crane). They do not communicate directly — coordination happens through shared SE inventories and shared on-block tag conventions.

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

`Item` resolves against the same name catalog Goose uses for sort categories. Crane builds its own catalog from the grid's observed inventory items — it does not query Goose. Unknown identifiers produce a deduped warning on the `[CError]` LCD; the line is skipped.

### 4.2 Auto-seed on First Initialization

The first time Crane sees a `[CCraft]` LCD whose CustomData is empty (or contains only the `[Crane]` header with no items), it populates the dictionary with **every component-class item currently present on the managed grid**, each set to its current count, all uncommented in `Minimum` mode. The user then prunes/tunes the list. This mirrors the live-merge philosophy Goose uses for Stock container CustomData (preserves user edits, appends new items as the catalog grows; only writes on diff).

### 4.3 Assembler Pool Management

Crane directly controls every non-`[Ignore]` assembler in its configured group. SE's `CooperativeMode` is **not used** — it only assists with assembly, leaving disassembly serial on a single block, which makes it unsuitable for a system that needs both directions in parallel. Every managed assembler has `CooperativeMode = false` set explicitly so a manually-flipped block doesn't drift back into shared behavior.

Pool membership is recomputed each rescan: the set of all assemblers in Crane's scope, minus those tagged `[Ignore]` or `[Manual]`. Order within the pool is stable across ticks (sorted by block name) so round-robin assignment doesn't churn.

### 4.4 Quota Engine

Each engine tick (subject to dispatcher budget):

1. **Read totals.** Pull current grid totals for every managed item from Crane's catalog.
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

Items whose blueprint cannot be resolved produce a deduped `[CError]` warning and are skipped (not counted as queued). The `[CCraft]` LCD shows `Status: NoBlueprint` for those rows.

### 4.6 Sourcing Inputs (Cross-script Boundary)

Components and ingots required by queued items are **not pulled by Crane**. Crane relies on Goose's sorter to keep each assembler's `InputInventory` supplied — Goose already pushes components into any block that accepts them, and Goose's `[Stock]` container quotas continue to govern bulk staging. From Crane's perspective, supply for assembly is a black box: it queues work, Goose feeds it.

For **disassembly**, Crane is responsible for getting the surplus item into the Disassemble-mode assembler's `InputInventory`. Sources are tried in this order: any non-`[Stock]` cargo first, then `[Stock]`-tagged containers last — user-protected stockpiles aren't drained unless nothing else has the surplus. Round-robin grouping (§4.4 step 6) means a given item type's surplus pulls toward exactly one assembler, so Crane doesn't fragment a stack across multiple inputs.

If Goose is not running on the grid, autocraft assembly will still **queue correctly**, but components won't reach assembler inputs without manual conveyor wiring. Crane logs a one-shot warning on the `[CError]` LCD if no Goose-managed `[Stock]` containers are detected over the first few ticks.

## 5. Refinery Management

### 5.1 Input Feeding

Crane uses a probe-then-bulk pattern (the same approach Goose uses for its consumer balancers): on first sight of a refinery, Crane probes the input inventory for ore acceptance, caches the accepted-ore set, then transfers ore from any non-`[Stock]` cargo into the refinery's `InputInventory` up to a configurable per-refinery target volume (default: fill to 50% of input capacity).

### 5.2 Per-refinery Role Tagging

```
Refinery [Refine:Iron,Nickel]
Refinery [Refine:Uranium]
Refinery [Refine:All]    (default if no [Refine:...] tag is present)
```

Tag values are matched against the ore subtype names (`Iron`, `Nickel`, `Uranium`, `Stone`, etc.). Modded ores work as long as the user types the subtype name. Crane never feeds an ore into a refinery whose `[Refine:...]` set excludes it. If multiple refineries qualify for a given ore, the one with the most input capacity available wins.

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

If a `[CCraft]` Limiter (`L`) entry or a Goose-managed `[Stock]` container with an ingot quota in deficit (`actual < target`) exists, refinery feeding biases toward ores that produce that ingot. Bias is a tiebreaker, not a hard override — if all role-matching refineries are already busy with higher-priority ore (uranium), the bias does not preempt them. See 5.5 for the harder override.

Crane reads `[Stock]` container quotas by parsing their CustomData directly; it does not require any IPC with Goose.

### 5.5 Demand Cascade (Closed Loop)

Triggered when an autocraft `Minimum` entry is blocked because:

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

Refinery `OutputInventory` is **Goose's responsibility** — its sorter drains ingots into `[Ingots]`-tagged or `[Stock]`-tagged cargo as configured. Crane adds nothing here.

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
| `[Stock]` | Sourcing deprioritization — Crane pulls from non-`[Stock]` cargo first, falls back to `[Stock]` only when necessary. `[Stock]` quotas are also read for the ingot-deficit signal feeding §5.4 bias. |
| `[Locked]` | Honored — locked containers are never sourced or filled by Crane. |
| `[Ignore]` | Production block is invisible to Crane (queue, mode, inputs untouched). |
| `[Manual]` | Production block is invisible to Crane. Functionally identical to `[Ignore]` from Crane's perspective; semantic distinction is preserved for the user's benefit. |
| `[Federate]` | Production blocks on federated-connected grids participate in Crane's pool. |
| `[P:NN]` | Not used by Crane (priority is a sorter concept). |

### `[Crane]` INI keys (on Crane's PB)

| Key | Default | Purpose |
|---|---|---|
| `groupName` | `Crane Blocks` | Block group Crane manages (assemblers, refineries, LCDs) |
| `enableAutocraft` | `true` | Master switch for the autocraft engine |
| `enableRefineryManagement` | `true` | Master switch for refinery feed + cascade |
| `refineryInputFillPercent` | `50` | Target % of refinery input volume to keep filled |
| `orePriority` | `Uranium,Platinum,Gold,Silver,Magnesium,Cobalt,Nickel,Iron,Silicon,Stone` | Ore feed order for idle refineries |
| `autocraftMaxQueueDepth` | `100` | Per-assembler cap on queued units of a single item type (overflow spills to the next round-robin assembler) |

## 8. Dispatcher Integration

Crane runs its own dispatcher, modeled on the same cycle-management pattern Goose uses (see Goose's [Technical Architecture Design](Technical-Architecture-Design#cycle-management) for the underlying approach — Crane will have its own architecture page once implemented). Crane's per-tick step list:

1. `StepScanGroup` — discover blocks in the configured group; refresh assembler pool, refinery list, LCD list
2. `StepFeedRefineries` — push ore into refinery inputs by role
3. `StepUpdateRefineryQueues` — apply priority + cascade overrides
4. `StepUpdateAutocraftConfig` — parse `[CCraft]` LCD CustomData (only on dirty)
5. `StepRunAutocraftEngine` — diff targets vs actuals, allocate the assembler pool between Assemble and Disassemble, distribute work round-robin by item type, reconcile each assembler's queue
6. `StepRenderCCraftLCD` — rebuild the status display

All steps respect a `BudgetExceeded()` / `YieldReason` contract; partial work resumes next tick. PB's 50K-instruction limit is the hard ceiling — Crane defaults to probe-then-bulk for inventory work and an early-exit budget check in non-iterator helpers.

## 9. Interactions with Goose

| Goose feature | Crane interaction |
|---|---|
| `[Stock]` container quotas | Authoritative for ingot/component reserves. Crane reads them to detect ingot deficits (refinery bias) and to deprioritize `[Stock]` cargo when sourcing for disassembly. |
| `[Stock]` quota syntax (`M`/`L`/exact/`All`) | Reused verbatim by `[CCraft]` (no suffix = Minimum, `L` = Limiter; exact and `All` are not used by autocraft). |
| `[Locked]` | Honored by Crane — locked containers are never sourced or filled. |
| `[Ignore]` / `[Manual]` on assemblers/refineries | Skipped entirely by Crane; queue, mode, and inputs untouched. |
| `[Federate]` connectors | Production blocks on federated grids participate in Crane's pool. |
| Same-role `[P:NN]` balancing | Not relevant to Crane; continues to run on the Goose side. |
| Reactor / gas / weapon balancing | Not relevant to Crane; continues to run on the Goose side. |
| Refinery **output** drain | Goose's job. Crane writes refinery inputs and queue; Goose pulls ingots out. |
| Assembler input supply (assemble mode) | Goose's job. Crane writes the queue; Goose's sorter pushes components in. |

## 10. Crane Scope vs Future

**In Crane v1:**

- `[CCraft]` LCD: dictionary parsing, auto-seed, live-merge, status render
- Direct queue control across the full assembler pool (no SE cooperative mode)
- Round-robin work distribution grouped by item type, per-tick proportional Assemble/Disassemble mode allocation
- Disassembly via `L`-suffix
- Refinery input feeding with `[Refine:X]` role tags
- Ore priority order (configurable)
- Demand cascade from autocraft → refinery queue
- INI keys per §7

**Deferred to Crane v2+:**

- Build-list / one-off project queueing (`craft 10 Reactor` argument)
- Per-category assembler tagging (e.g. `[Craft:Components]` to dedicate specific assemblers to a category instead of round-robin)
- Per-queue-item ETA aggregation across the full queue
- `[CIngotPlan]` preview LCD (forecasted ingot production rate)
- Auto-blueprint discovery without manual seed
- Cross-grid production over wireless / antennas
- IPC channel with Goose (e.g. shared catalog or live deficit signal) to avoid each script independently parsing `[Stock]` CustomData

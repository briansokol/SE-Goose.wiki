Inventory Sorter - Functional Features
This document details out a wishlist of features for a Space Engineers Inventory Sorting Script
## Similar Functionality
- Automated Inventory Sorting
    - Original https://steamcommunity.com/sharedfiles/filedetails/?id=321588701 
    - Munchies Fork https://steamcommunity.com/sharedfiles/filedetails/?id=2593266146
- Isy's https://steamcommunity.com/sharedfiles/filedetails/?id=1226261795
## Core Features
- **By Default, the script will NOT sort any subgrid conneced via a connector**
    - It should still sort subgrids connected via pistonm, Rotor and Hinge.
    - to allow script to sort accros a connector, the connecting grid's connector AND the host grid connector MUST have `[ALLOW]` in ==Custom Data==
- **Sorting Inventory by Item Category and custom Categories**
    - `Ingots`
        - `Ingots-<ingot>` (sorting for that ingot only)
    - `Ores`
        - `Ores-<ore>` (sorting for that ore only)
    - `Components` (all non Prototech Components)
        - `Component-<item>` (sorting for that item only)
    - `Prototech` 
    - `Tools` (All Tools and bottles)
        - `Bottles` (Bottles only)
    - `Weapons`
    - `Ammo` (All Ammo)
        - `Ammo-Mag` (handheld weapon Ammo minus Rockets)
        - `Ammo-Stat` (Ammo for grid based static and turret weapons)
    - `Consumables` (all consumables that are not ingredients or meals)
    - `Ingredients` (all cooking ingredients including raw AND cooked meats)
    - `Meals` (all producted meal packets)
    - `Misc` (includes plushies, datapads and Credits)
- **Use of Block ==Custom Data== to define sorting, as well as tagging the container names**
- **Ability to string sorting and priorities**
- **Operators**
    - `[Ignore]` or `[Locked]` (Script will not touch contents of the block)
    - `[Manual]` script will ignore that production block and not manage it.
    - `[Stock]` or `[Custom]`
- **Container Priority**
    - Use of `[P:##]`
        - with `[P:01]` being the highest priority and `[P:99]` being the lowest
        - No priority assigned is the lowest priority.  Eseentially `[P:100]`
        - O2/H2 Gens, Reactors, Refineries, Irrigation, Weapons (static and turrets) all have the highest priority.  Essentially `[P:00]`
## Optional Functionaling
- **Autofilling Bottles not at 100% before sorting to `[Tools]` or `[Bottles]`**
- **Implemented in v1 (opt-in via PB CustomData)**: see [Container Balancing](Technical-Architecture-Design#13-container-balancing) on the Architecture page for the full spec.
    - Reactors use an ingots-per-1000L target; gas and weapon classes use a percent-of-inventory-volume target. The script live-merges the keys (default `0`) into `[Goose]` on first parse so they appear with commented hints automatically.
    - Reactor Handling
        - `reactorUraniumIngotsPer1000L=R` fills each reactor with `(floor(volumeL / 1000) + 1) × R` uranium ingots: the first 1000L earns one full bucket of R, each additional 1000L adds another. `0` (default) disables; suggested `10`. The deprecated `reactorUraniumFillPercent` key is ignored and emits a one-shot deprecation warning.
        - Detection is by item-acceptance probing; modded reactors that accept `Ingot/Uranium` are picked up automatically.
    - Weapon Handling
        - `weaponAmmoFillPercent=P` (0–100) fills each weapon's inventory to P% of its volume capacity using any ammo magazine the weapon accepts. `0` (default) disables.
        - All accepted ammo magazine types per weapon are detected and cached automatically; modded turrets work without a vanilla-interface whitelist.
    - O2/H2 Generator and Irrigation System Handling
        - `gasIceFillPercent=P` (0–100) fills each gas generator and irrigation system to P% of its volume capacity with Ice. `0` (default) disables.
        - Both vanilla gas generators and modded irrigation systems are detected by item-acceptance probing.
    - Per-block unit-count override via `[Balance=N]` name tag (e.g. `Big Reactor [Balance=200]`): replaces the class percent with an exact unit count for that block. Works on all three classes and is honored even when the class percent is `0`.
    - Per-block opt-out via the `[NoBalance]` name tag (excludes the balancer only; sorter still touches the block). Use the existing `[Ignore]` tag for total exclusion.
- **Block-group target limiting, Implemented (opt-in via PB CustomData)**: the optional `blockGroup` key names an in-game terminal group that restricts Goose's **managed destinations** to that group's members. It is a target filter, not a scope filter: Goose still scans every in-scope inventory for items and grid-wide totals. Only group members are treated as category/`[Stock]` destinations and as stockable consumers; out-of-group tagged containers become plain sources and are drained into in-group targets, and out-of-group consumers are left alone (neither stocked nor drained). Empty (default) keeps all in-scope blocks eligible; an unresolved name admits no targets and warns. See [Limiting managed targets to a block group](Goose-Setup-and-Configuration#limiting-managed-targets-to-a-block-group).
- **Same-Role Container Balancing, Implemented in v1 (opt-in via PB CustomData)**: see [§13.11 Same-role container balancing](Technical-Architecture-Design#1311-same-role-container-balancing-step-8) on the Architecture page.
    - `enableSameRoleBalancing=true` in `[Goose]` redistributes items across non-Stock containers that share a category tag so each `[P:NN]` priority tier holds an equal share per item type.
    - Higher-priority tiers fully pack first; items already sitting in lower-priority tiers are pulled UP into higher-priority tiers when they have room. Overflow only flows DOWN once the upper tier is full.
    - `[Stock]` containers are NEVER touched; their contents remain governed by the per-item quotas system.
    - Off by default. The script live-merges the key into `[Goose]` on first parse so it appears with a commented hint automatically.
- **OFF by default (v2+)**
    - Refinery Handling
    - Cross Connector sorting
## MOD Integration/Support 
- Integration with ==**GSIM Integration**== https://steamcommunity.com/sharedfiles/filedetails/?id=3613336393 
- Support for ==**Colorful Icons**== https://steamcommunity.com/sharedfiles/filedetails/?id=801185519
## LCD Integration and Script Control
Other inventory management scripts/mods include LCD Control.  At first I didn't really consider that a super important feature as most of us use AutoLCD; however, there are some benifits to using LCDs.  Not just for displaying data, but also for controlling the script (instead of needed to contstantly go back to the programable block).
### LCD Types
Most of the control/options should be handled in ==Custom Data== of the LCD
- Core/Status `[GCore]`
    - Summary Data for the script. Counts for assemblers, refineries, cargo, o2/h2, etc.
    - Other data needed or wanted
- Error/activity Log `[GError]`
    - Simply display the error or full activity log
- Distribution/Priority Management `[GRef]`
    - O2/H2 Generators: *Toggle On/Off, controll ammounts for Large and Small grid.*
    - Irrigation System: *Toggle On/Off, controll ammounts for Large and Small grid.*
    - Static Weapons & Turrets: *Toggle On/Off, controll ammounts for Large and Small grid.*
    - Refineries: Global Ore Priority so script knows what ores to keep in front of the refinery que.
        - *Each Refinery's ==Custom Data== can be used to determine which Ores are allowed int that refinery and what their priority is.*
- Category Management `[GCat]`
    - The idea here is how GOAT uses ==Custom Data== on the Programable Block to manage categories.  I REALLY like this feature of GOAT and it's where the *GSIM Integration* mod comes into play.

## Crane Coordination (Assembler Holds)

When Crane is queueing blueprints on the same grid, it broadcasts an `assemblerHold` on the bridge channel for each assembler it has work on. Goose's balancer respects these holds: the source-collection step at the top of `StepBalanceConsumers` skips any block whose EntityId is currently held, so the balancer will not drain ingots back out of an assembler's input mid-craft.

Holds carry a short TTL (default ≈5s, configurable via Crane's `assemblerHoldTtlTicks`) and self-heal if Crane crashes. When Crane is absent or `enableBridge=false` on either side, the balancer behaves exactly as before — every inventory block in scope is a candidate source.

See the Technical Architecture Design's "Goose ↔ Crane Bridge" section for the full protocol.

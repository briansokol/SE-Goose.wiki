# Setup and Configuration

## Install

1. Place a Programmable Block on the grid you want Goose to manage.
2. Edit the PB and paste in the latest Goose script.
3. Compile. Goose sets its own update frequency on construction; you do not need to start it manually.

The script begins discovering blocks on its first tick.

## What Goose manages

Goose manages every block on the **same construct** as the Programmable Block that meets all of these conditions:

- It has at least one inventory.
- It is not closed.
- It is not the PB itself.
- It is not a ship controller (cockpit, remote control, helm seat, etc.).
- Its name does **not** contain `[Ignore]` or `[Locked]`.

No block group is required: if the block is on the same construct and has an inventory, Goose can see it. You can *optionally* name a block group to restrict where Goose sorts and stocks (see [Limiting managed targets to a block group](#limiting-managed-targets-to-a-block-group) below); that limits **targets**, not what Goose scans.

Subgrids attached via rotors, pistons, and hinges are included by default; Goose walks every mechanical connection from the PB's grid out to leaf grids. Use `[NoSubgrid]` (below) to prune branches you don't want managed.

### Opting blocks out

Add `[Ignore]` or `[Locked]` anywhere in a block's name to remove it from management. The two tags are equivalent; pick whichever reads better in your naming scheme.

```
Cargo Container [Locked]
```

### Opting out an entire subgrid

Add `[NoSubgrid]` to the **base** of a rotor, piston, or hinge to exclude its top grid (and every grid mechanically downstream of it) from management. The cascade is automatic: nothing past the tagged base is ever scanned.

```
Drill Rotor Base [NoSubgrid]
```

`[NoSubgrid]` is distinct from `[Ignore]` / `[Locked]`:

- `[Ignore]` / `[Locked]` excludes a **single block**.
- `[NoSubgrid]` excludes a **whole subtree** of grids past the tagged mechanical base.

Reach for `[NoSubgrid]` when you have a drill arm, parking rotor, or detachable docking pylon whose contents Goose should never touch.

### Federating docked ships

By default Goose only manages its own construct. To extend management onto a docked ship, tag a connector `[Federate]`. Whatever locks to that connector is admitted into scope; when it undocks, it falls back out automatically on the next rescan.

```
Docking Connector A [Federate]
```

Federation requires **mutual consent**: both the connector you control **and** the connector it locks to must carry a `[Federate]` tag. A single-side tag does nothing. This stops a ship from absconding with a station's goods just by docking, and stops a station from reaching into a ship that never opted in. Tag the connectors on both sides you want to federate.

A docked grid that is **not** running Goose (a dumb cargo ship) federates as soon as both connectors are tagged, exactly as above.

Federation is **non-transitive through further connectors**: once Goose admits a docked grid, that grid's own `[Federate]` connectors are ignored, so a third ship docking onto the docked ship is *not* pulled in. Mechanical edges on the docked grid (rotors, pistons, hinges) *are* followed normally; turret subgrids, piston-mounted cargo, and so on are all managed.

Use `[NoSubgrid]` on the docked grid's mechanical bases if you want to prune specific subtrees there as well.

The whole feature can be turned off with the `enableConnectorFederation` INI key (below). When disabled, every `[Federate]` tag is ignored, useful for quick troubleshooting without untagging connectors.

#### When both grids run Goose: priority

If the grid you dock to is **also** running Goose, the two instances negotiate over IGC so they never fight over the shared scope. Each `[Federate]` connector carries a **priority**; lower number wins. A bare `[Federate]` is priority `0` (the highest).

```
Docking Connector A [Federate]        ; priority 0 (highest)
Docking Connector A [Federate P:1]    ; priority 1 (defers to a P:0 peer)
```

Across a docked, mutually-tagged connector pair:

- **Different priorities** — the higher-priority Goose (lower number) takes over the shared scope and manages both grids. The lower-priority Goose enters **standby**: it stops moving items and shuts down its own Goose-Crane bridge until the connectors disconnect, then resumes automatically.
- **Equal priorities** (including two bare `[Federate]` tags, both `P:0`) — neither side federates. Both Geese keep running and each manages only its own grid; nothing reaches across the connector.

To let a docked ship's Goose take over a station (or vice-versa), lower the priority of the connector on the grid that should defer, for example tag the station's docking connector `[Federate P:1]` so a visiting ship tagged `[Federate]` (P:0) wins.

The whole negotiation can be turned off with `enableMultiGooseArbitration` (below).

### Running more than one Goose on a grid

Two Goose programmable blocks on the **same** physical construct (subgrids included) is almost always a mistake, they would fight over the same inventories. When `enableMultiGooseArbitration` is on (the default), the two instances detect each other over IGC and **both halt**, showing an error on the Echo and on any `[GError]` screens:

```
** HALT: another Goose runs on this exact grid. Disable one of them. **
```

Remove, disable, or recompile away one of the PBs and the survivor resumes on its own, no recompile needed.

### Limiting managed targets to a block group

By default every in-scope container, refinery, reactor, gas generator, and weapon is a valid place for Goose to put items. Set the `blockGroup` INI key (below) to the name of an in-game terminal group to restrict Goose to **only those blocks as destinations**.

```ini
[Goose]
blockGroup=Goose Managed
```

This is a **destination filter, not a scope filter**. Goose still scans the whole construct for items to move; it just refuses to sort or stock into anything outside the group. In particular:

- **Sorting containers** — only group members are treated as category/`[Stock]` destinations. A container tagged `Ores` that is *not* in the group is treated as an ordinary source: its ores are drained **into** the in-group `Ores` container. So if two containers are tagged `Ores` and only one is in the group, everything ends up in the group one.
- **Consumers** — only group-member reactors, gas generators, and weapons are stocked. A reactor outside the group is left completely alone: it is neither topped up nor drained.
- **Sources and totals stay grid-wide** — Goose still reads every inventory on the construct to find items and to compute grid-wide totals; the group only changes where things land.

Tags still apply on top of the group: a group member with `[Ignore]` / `[Locked]` is still excluded, and category/`[Stock]` tags on group members work as usual.

If the named group does not exist (typo, or it was deleted), Goose treats **nothing** as a target and logs a one-shot warning rather than silently sorting the whole grid. Fix the name and run `rescan` (or wait for the next automatic rescan) to recover. Leaving `blockGroup` empty (the default) keeps the wider, group-free behavior. Edit the group membership in-game and run `rescan` to pick up the change.

## PB CustomData: `[Goose]` section

All script-level configuration lives in a single `[Goose]` section in the PB's CustomData. Goose re-reads this section whenever it changes; you do not need to recompile.

```ini
[Goose]
rescanIntervalTicks=600
budgetFraction=0.8
targetRunTimeMs=0.5
debugLogging=false
maxActionLogEntries=48
maxWarningEntries=32

blockGroup=

reactorUraniumIngotsPer1000L=0
gasIceFillPercent=0
weaponAmmoFillPercent=0
enableSameRoleBalancing=false

enableRefineryManagement=true
refineryInputFillPercent=50

; Routing overrides: force a specific TypeId into a specific category.
; Override.MyObjectBuilder_Datapad=Misc
```

### Keys

| Key | Default | Notes |
| --- | --- | --- |
| `rescanIntervalTicks` | `600` | Ticks between full block rescans. The `rescan` command forces an immediate rescan. |
| `budgetFraction` | `0.8` | Fraction of the PB instruction budget Goose is allowed to use per tick. Lower values smooth performance on busy grids; higher values let Goose finish each cycle sooner. |
| `targetRunTimeMs` | `0.5` | Target wall-clock run time in ms. Each tick, Goose compares `Runtime.LastRunTimeMs` against this and trims the effective `budgetFraction` (down to a floor of `0.1`) when runs overrun, recovering it (up to `budgetFraction`) once runs are cheap again. `0` or negative disables adaptation and pins the fraction at `budgetFraction`. |
| `debugLogging` | `false` | When `true`, every transfer and balancer action is logged. |
| `maxActionLogEntries` | `48` | Most-recent actions kept for the Echo display. |
| `maxWarningEntries` | `32` | Distinct warnings remembered before old ones roll off. |
| `enableConnectorFederation` | `true` | Master kill-switch for connector federation. When `false`, all `[Federate]`-tagged connectors are ignored. |
| `enableMultiGooseArbitration` | `true` | Master switch for multi-Goose coordination: same-grid duplicate detection and the priority negotiation between two Geese across a docked connector. When `false`, the IGC beacon goes silent and Goose neither halts on a same-grid twin nor defers to a docked peer. |
| `federationChannelTag` | `se.goose.fed.v1` | IGC broadcast tag for the Goose-to-Goose presence beacon. Every Goose that should coordinate must share this value. Change it only if you want to isolate independent fleets. |
| `federationHeartbeatTicks` | `6` | Presence-announce cadence in main-loop ticks (`Update100`, so ~10s at the default). Minimum 6. |
| `blockGroup` | (empty) | Optional terminal-group name. When set, Goose sorts and stocks **only** into that group's blocks; everything else is scanned as a source but never used as a destination. Empty (default) manages all in-scope blocks. See [Limiting managed targets to a block group](#limiting-managed-targets-to-a-block-group). |
| `reactorUraniumIngotsPer1000L` | `0` (off) | Uranium ingots per 1000L of each reactor's inventory volume. Suggested `10`. The first 1000L of volume earns one full bucket of `ratio` ingots; each additional 1000L adds another bucket. Negative clamped to 0. See [Consumer Balancing](Goose-Consumer-Balancing). |
| `gasIceFillPercent` | `0` (off) | See [Consumer Balancing](Goose-Consumer-Balancing). 0–100. |
| `weaponAmmoFillPercent` | `0` (off) | See [Consumer Balancing](Goose-Consumer-Balancing). 0–100. |
| `enableSameRoleBalancing` | `false` | When `true`, redistributes items across non-Stock containers sharing a category tag so each `[P:NN]` priority tier holds an equal share per item type. Higher-priority tiers fill first; overflow lands in lower tiers. See [§13.11](Technical-Architecture-Design#1311-same-role-container-balancing-step-8). |
| `enableRefineryManagement` | `true` | Master switch for Goose refinery feeding. Auto-disabled whenever Crane is detected over the bridge (Crane owns refineries). Per-refinery opt-in is via uncommenting ores in each refinery's CustomData. See [Refinery Feeding](Goose-Refinery-Feeding). |
| `refineryInputFillPercent` | `50` | Percent (0–100) of each managed refinery's input to keep filled with priority ore; `0` disables feeding. See [Refinery Feeding](Goose-Refinery-Feeding). |
| `Override.<TypeId>` | (none) | Force a specific item TypeId into a specific category. Value must be one of the category names listed in [Sorting and Categories](Goose-Sorting-and-Categories). |

Out-of-range fill percents (`gasIceFillPercent`, `weaponAmmoFillPercent`, `refineryInputFillPercent`) are clamped to `0..100` and a warning is logged once. Negative `reactorUraniumIngotsPer1000L` values are clamped to `0` with a one-shot warning. The deprecated `reactorUraniumFillPercent` key fires a one-shot deprecation warning and is otherwise ignored.

### Routing overrides

`Override.<TypeId>=<Category>` lets you force a specific item type into a category that does not match Goose's built-in classifier. The TypeId must be the full SE TypeId, including the `MyObjectBuilder_` prefix.

```ini
Override.MyObjectBuilder_Datapad=Misc
Override.MyObjectBuilder_PhysicalGunObject=Tools
```

Unknown category names are reported as warnings and ignored.

## Commands

Run the PB with one of these arguments (Toolbar action → "Run with argument", or via a Sensor / Button).

| Command | Effect |
| --- | --- |
| `rescan` | Force an immediate full rescan; also re-reads CustomData. Useful after adding or renaming blocks. |
| `pause` | Stop running the per-tick pipeline. Discovery state is preserved; nothing transfers. |
| `resume` | Resume after `pause`. |
| `debug on` / `debug off` | Toggle `debugLogging` without editing CustomData. |
| `reset-scope` | Clear the in-scope grid set and force a full rebuild on the next tick. Useful when scope appears wrong (e.g. a docked ship didn't drop after undocking, or a newly tagged `[Federate]` connector isn't being honored). |

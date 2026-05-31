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

By default Goose only manages your own ship. To extend management onto a docked ship, add `[Federate]` to a connector **on the PB grid**. Whatever ship locks to that connector is admitted into scope; when it undocks, it falls back out automatically on the next rescan.

```
Docking Connector A [Federate]
```

Federation is **single-side opt-in**: only your `[Federate]` tag matters. The remote ship cannot opt itself in, and you cannot accidentally pull it in by docking to *its* connector. Tag a connector you control.

Federation is **non-transitive through further connectors**: once Goose admits a docked ship, that ship's own `[Federate]` connectors are ignored, so a third ship docking onto the docked ship is *not* pulled in. Mechanical edges on the docked ship (rotors, pistons, hinges) *are* followed normally; turret subgrids, piston-mounted cargo, and so on are all managed.

Use `[NoSubgrid]` on the docked ship's mechanical bases if you want to prune specific subtrees there as well.

The whole feature can be turned off with the `enableConnectorFederation` INI key (below). When disabled, every `[Federate]` tag is ignored, useful for quick troubleshooting without untagging connectors.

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
debugLogging=false
maxActionLogEntries=48
maxWarningEntries=32

blockGroup=

reactorUraniumIngotsPer1000L=0
gasIceFillPercent=0
weaponAmmoFillPercent=0
enableSameRoleBalancing=false

; Routing overrides: force a specific TypeId into a specific category.
; Override.MyObjectBuilder_Datapad=Misc
```

### Keys

| Key | Default | Notes |
| --- | --- | --- |
| `rescanIntervalTicks` | `600` | Ticks between full block rescans. The `rescan` command forces an immediate rescan. |
| `budgetFraction` | `0.8` | Fraction of the PB instruction budget Goose is allowed to use per tick. Lower values smooth performance on busy grids; higher values let Goose finish each cycle sooner. |
| `debugLogging` | `false` | When `true`, every transfer and balancer action is logged. |
| `maxActionLogEntries` | `48` | Most-recent actions kept for the Echo display. |
| `maxWarningEntries` | `32` | Distinct warnings remembered before old ones roll off. |
| `enableConnectorFederation` | `true` | Master kill-switch for connector federation. When `false`, all `[Federate]`-tagged connectors are ignored. |
| `blockGroup` | (empty) | Optional terminal-group name. When set, Goose sorts and stocks **only** into that group's blocks; everything else is scanned as a source but never used as a destination. Empty (default) manages all in-scope blocks. See [Limiting managed targets to a block group](#limiting-managed-targets-to-a-block-group). |
| `reactorUraniumIngotsPer1000L` | `0` (off) | Uranium ingots per 1000L of each reactor's inventory volume. Suggested `10`. The first 1000L of volume earns one full bucket of `ratio` ingots; each additional 1000L adds another bucket. Negative clamped to 0. See [Consumer Balancing](Goose-Consumer-Balancing). |
| `gasIceFillPercent` | `0` (off) | See [Consumer Balancing](Goose-Consumer-Balancing). 0–100. |
| `weaponAmmoFillPercent` | `0` (off) | See [Consumer Balancing](Goose-Consumer-Balancing). 0–100. |
| `enableSameRoleBalancing` | `false` | When `true`, redistributes items across non-Stock containers sharing a category tag so each `[P:NN]` priority tier holds an equal share per item type. Higher-priority tiers fill first; overflow lands in lower tiers. See [§13.11](Technical-Architecture-Design#1311-same-role-container-balancing-step-8). |
| `Override.<TypeId>` | (none) | Force a specific item TypeId into a specific category. Value must be one of the category names listed in [Sorting and Categories](Goose-Sorting-and-Categories). |

Out-of-range fill percents (`gasIceFillPercent`, `weaponAmmoFillPercent`) are clamped to `0..100` and a warning is logged once. Negative `reactorUraniumIngotsPer1000L` values are clamped to `0` with a one-shot warning. The deprecated `reactorUraniumFillPercent` key fires a one-shot deprecation warning and is otherwise ignored.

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

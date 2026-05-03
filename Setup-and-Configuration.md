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

There is no block group to configure. If the block is on the same construct and has an inventory, Goose can see it.

Subgrids attached via rotors, pistons, and hinges are included by default — Goose walks every mechanical connection from the PB's grid out to leaf grids. Use `[NoSubgrid]` (below) to prune branches you don't want managed.

### Opting blocks out

Add `[Ignore]` or `[Locked]` anywhere in a block's name to remove it from management. The two tags are equivalent — pick whichever reads better in your naming scheme.

```
Cargo Container [Locked]
```

### Opting out an entire subgrid

Add `[NoSubgrid]` to the **base** of a rotor, piston, or hinge to exclude its top grid — and every grid mechanically downstream of it — from management. The cascade is automatic: nothing past the tagged base is ever scanned.

```
Drill Rotor Base [NoSubgrid]
```

`[NoSubgrid]` is distinct from `[Ignore]` / `[Locked]`:

- `[Ignore]` / `[Locked]` excludes a **single block**.
- `[NoSubgrid]` excludes a **whole subtree** of grids past the tagged mechanical base.

Reach for `[NoSubgrid]` when you have a drill arm, parking rotor, or detachable docking pylon whose contents Goose should never touch.

## PB CustomData — `[Goose]` section

All script-level configuration lives in a single `[Goose]` section in the PB's CustomData. Goose re-reads this section whenever it changes; you do not need to recompile.

```ini
[Goose]
rescanIntervalTicks=600
budgetFraction=0.5
debugLogging=false
maxActionLogEntries=48
maxWarningEntries=32

reactorUraniumFillPercent=0
gasIceFillPercent=0
weaponAmmoFillPercent=0

; Routing overrides — force a specific TypeId into a specific category.
; Override.MyObjectBuilder_Datapad=Misc
```

### Keys

| Key | Default | Notes |
| --- | --- | --- |
| `rescanIntervalTicks` | `600` | Ticks between full block rescans. The `rescan` command forces an immediate rescan. |
| `budgetFraction` | `0.5` | Fraction of the PB instruction budget Goose is allowed to use per tick. Lower values smooth performance on busy grids; higher values let Goose finish each cycle sooner. |
| `debugLogging` | `false` | When `true`, every transfer and balancer action is logged. |
| `maxActionLogEntries` | `48` | Most-recent actions kept for the Echo display. |
| `maxWarningEntries` | `32` | Distinct warnings remembered before old ones roll off. |
| `reactorUraniumFillPercent` | `0` (off) | See [Consumer Balancing](Consumer-Balancing). 0–100. |
| `gasIceFillPercent` | `0` (off) | See [Consumer Balancing](Consumer-Balancing). 0–100. |
| `weaponAmmoFillPercent` | `0` (off) | See [Consumer Balancing](Consumer-Balancing). 0–100. |
| `Override.<TypeId>` | — | Force a specific item TypeId into a specific category. Value must be one of the category names listed in [Sorting and Categories](Sorting-and-Categories). |

Out-of-range fill percents are clamped to `0..100` and a warning is logged once.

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

# Consumer Balancing

Goose can keep three classes of consumer block topped up with the right item:

- **Reactors** — uranium ingots.
- **Gas generators** (O₂/H₂ generators, oxygen farms) — ice ore.
- **Weapons** (turrets and fixed weapons that accept ammo magazines) — any ammo magazine they accept.

The feature is **off by default**. Set the matching fill percent in the PB CustomData to switch it on for a class.

## Class-level fill percent

In the PB's `[Goose]` section:

```ini
[Goose]
reactorUraniumFillPercent=50
gasIceFillPercent=80
weaponAmmoFillPercent=100
```

The number is interpreted as "fill each block of this class to this percent of its inventory volume." `0` disables balancing for that class. Out-of-range values are clamped to `0..100` and a warning is emitted once.

When a class is on, Goose:

1. Pulls the relevant item from anywhere on the grid into each consumer of that class until the consumer's inventory hits the percent target.
2. Pushes excess out (above the target) into the matching sorting bucket — uranium → `[Ingots]`, ice → `[Ores]`, ammo → `[Ammo]`.
3. Disables each consumer's `Use Conveyor System` checkbox so it does not pull on its own. (Modded blocks that don't expose the toggle are silently skipped.)

The three classes are processed in order **Reactor → Gas → Weapon** within a tick, but each class draws from its own item pool — they don't compete with each other.

## Per-block overrides

Two name-tag overrides let you tune individual blocks without touching CustomData:

| Tag | Effect |
| --- | --- |
| `[Balance=N]` | Fill this block to exactly **N units** of the relevant item, instead of the class percent. For weapons, `N` is the **total ammo-magazine count** across all subtypes the weapon accepts. |
| `[NoBalance]` | Exclude this block from balancing entirely. The script will not pull, push, or touch its `UseConveyor` setting. |

Examples:

```
Small Reactor [Balance=200]      ; keep exactly 200 uranium ingots
Gatling Turret [Balance=50]      ; keep exactly 50 magazines, summed across accepted ammo
Display Reactor [NoBalance]      ; don't manage this one
```

`[Balance=N]` overrides the class percent. `[NoBalance]` overrides everything, including `[Balance=N]`.

## Behavior under scarcity

If the grid does not hold enough of an item to satisfy every untagged consumer at the configured percent, Goose **scales the percent target proportionally** for that class so the available supply spreads evenly across them. Tagged blocks (`[Balance=N]`) are filled in full first; scaling only applies to the remaining unallocated supply for untagged blocks.

In practice this means: when uranium runs low, every reactor without a `[Balance=N]` tag gets a smaller-but-equal share rather than a few reactors being full while others sit empty.

## Common patterns

**Ammo-only loadout**: leave reactors and gas at `0`, set `weaponAmmoFillPercent=100`, and use `[Balance=N]` on a few key turrets to reserve specific magazine counts.

**Mixed combat ship**: `reactorUraniumFillPercent=80`, `weaponAmmoFillPercent=100`, leave gas at `0` if the ship has no O₂/H₂ system.

**Static base with farms**: `gasIceFillPercent=50` keeps gas generators bubbling without monopolizing all the ice.

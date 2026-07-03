# Stock Containers

A **stock container** is one that Goose treats as the authoritative supply for specific items. Goose pulls items into a stock container to meet its quota and pushes excess out to the regular sorting buckets.

Mark a container as stock by adding `[Stock]` anywhere in its name:

```
Main Stock [Stock] [P:10]
```

Stock containers are sorted by priority just like regular routing buckets: lower `[P:N]` wins.

## Setting quotas

Open the stock container's CustomData. Goose maintains a `[Goose]` section there with a header explaining the syntax and a line for every item it has seen on the grid. Every item starts **unmanaged**, marked with the value `x`. **Replace the `x` with a number to manage that item.**

A typical fresh stock container looks like this after Goose has done one rescan:

```ini
[Goose]
;Stock quotas. Replace x with a number to manage an item; leave x to ignore it.
;Format: <Type>/<Subtype>=<value>[suffix]. M=min/pull-only, L=limit/push-only, none=exact, All=uncapped pull. E.g. Ingot/Iron=500M

; --- Manage Items Below ---
Component/BulletproofGlass=x
Component/Construction=x
Component/InteriorPlate=x
Component/SteelPlate=x
Ingot/Iron=x
```

Replace the `x` with a value to start managing that item, e.g. `Component/SteelPlate=100`. Leave (or restore) `x` to stop managing it.

### Quota modes

The value's suffix decides how Goose treats the quota:

| Value | Mode | Behavior |
| --- | --- | --- |
| `100` | Exact | Pull missing items in **and** push excess out so the count sits at exactly 100. |
| `500M` | Minimum | Pull missing items in. **Do not push out**, so the count can rise above 500. |
| `1000L` | Limiter | Push excess out so the count never rises above 1000. **Do not pull in.** |
| `All` | All | Pull in **everything** of that item from elsewhere on the grid; no upper bound. |

`M`/`L` are case-insensitive; `All`/`all` both work.

## Quota keys

Keys are `<Type>/<Subtype>`. The short form is what Goose writes into the hint list; the full `MyObjectBuilder_*` form also works.

```ini
Component/SteelPlate=100
MyObjectBuilder_Component/SteelPlate=100   ; same thing
```

## Catalog and hints

Goose remembers every item type it has ever seen on the grid (across save/load) and seeds it as an unmanaged `<Type>/<Subtype>=x` line in every stock container's `[Goose]` section. The list grows over time; bring a new ore type onto the grid once and it will appear as `Ore/<NewSubtype>=x` in every stock container the next rescan.

Goose preserves any line you have edited. The list is rebuilt and re-sorted alphabetically on each catalog version change, but lines you have set to a value are merged back in unchanged. Legacy commented (`;`) lines from older Goose versions are ignored; you can delete them.

## Multiple stock containers

You can have many stock containers, each with its own quota set, even for the same item. Goose treats them in priority order: the lowest-priority stock container is filled first, then the next, and so on.

A common pattern is a small "ready use" stock at low priority and a deeper "reserve" stock at higher priority:

```
Welder Crate [Stock] [P:10]   ; Goose fills this first
Tool Reserve [Stock] [P:50]   ; only fills once the crate is full
```

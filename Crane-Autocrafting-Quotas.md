# Autocrafting Quotas

Crane reads its build dictionary from the CustomData of any LCD in the configured group that is tagged `[CCraft]`. The dictionary is a flat list of `Type/Subtype=Value` lines under a `[Crane]` INI section.

## Where the dictionary lives

The dictionary is on the `[CCraft]` LCD's CustomData, **not** on the PB. The PB's `[Crane]` section is for script-level configuration (see [Setup and Configuration](Crane-Setup-and-Configuration)); the LCD's `[Crane]` section is for item quotas.

When Crane first sees a `[CCraft]` LCD, it seeds the CustomData with a header and one line per item it has observed on the grid:

```ini
[Crane]
; Crane Autocraft — edit values to activate management.
; Replace `x` with a target number to manage that item.
; Suffix `E` = exact mode (assemble below, disassemble above).
; No suffix = minimum (assemble below, surplus allowed).
;
Component/BulletproofGlass=x
Component/Construction=x
Component/InteriorPlate=x
Component/MotorComponent=x
Component/SteelPlate=x
...
```

Every cycle, Crane **live-merges** the dictionary:

- New items observed on the grid are appended as `=x` (managed but inactive).
- Your edits to existing lines are preserved verbatim.
- Lines are sorted alphabetically by key.
- The file is only rewritten on diff.

To start managing an item, change its `=x` to a target value.

## Quota modes

The value's suffix decides how Crane treats the quota:

| Value | Mode | Behavior |
| --- | --- | --- |
| `=N` | Minimum | Assemble until the grid total ≥ N. Surplus is allowed; Crane never disassembles. |
| `=NE` | Exact | Assemble below N. Disassemble above N. |
| `=x` | Ignored | Tracked in the dictionary so it survives the live-merge, but no action taken. The auto-seed default for newly observed items. |

`E` is case-insensitive. The Crane code also accepts `NL` as a silent alias for `NE` (kept for backwards compatibility with an earlier draft of the spec); prefer `NE` in new dictionaries.

### Examples

```ini
[Crane]
Component/SteelPlate=5000      ; keep at least 5000 plates; surplus is fine
Component/Construction=200E    ; keep exactly 200; assemble below, disassemble above
Component/MotorComponent=x     ; tracked but inactive
Ingot/Iron=10000               ; keep at least 10000 ingots
```

## Quota keys

Keys are `<Type>/<Subtype>`. The short `Type` form (the part after `MyObjectBuilder_`) is what Crane writes in the seeded dictionary, but the fully-qualified `MyObjectBuilder_*` form is also accepted on parse.

Crane resolves each key to a real `MyItemType` at parse time. Keys that don't resolve (typos, modded items that aren't loaded) are skipped and emit a one-shot warning on the `[CError]` LCD.

## Assembler pool

Crane's pool is every assembler in the configured group **except** those tagged `[Ignore]`, `[Manual]`, or `[Locked]`. Pool membership is rebuilt on every rescan.

### Dispatch

Each cycle, Crane:

1. Computes the deficit for every active line: `target − (grid total + already-queued)`.
2. Splits work into an **assemble list** (lines below target) and a **disassemble list** (Exact-mode lines above target).
3. Splits the pool between the two modes, then distributes work across assemblers in each slice.

Assemblers in the assemble slice run in `Assembly` mode; those in the disassemble slice run in `Disassembly` mode. Crane sets the mode each cycle so the assembler does not need to be configured manually.

### Disassemble reservation

When there are **2 or more assemblers** in the pool **and** both kinds of work are pending, Crane reserves at least one assembler exclusively for disassembly. The reserved assembler is picked based on which one can disassemble the most queued items (most-capable wins; ties broken by lowest entity ID), with hysteresis — once an assembler is reserved, it keeps that role across ticks if it's still the best candidate.

The reserved assembler is shown on the status LCD as `Reserved (Disassemble): <name>`.

When only one assembler is present, or when only assemble or only disassemble work is pending, no reservation happens and the full pool runs in a single mode.

## Excluding assemblers

Tag an assembler with `[Ignore]`, `[Manual]`, or `[Locked]` to keep Crane from touching it. All three tags have identical effect — pick whichever you use for the same purpose elsewhere on the grid.

Common reasons to exclude:

- An assembler you queue manually for prototech or special components.
- A staging assembler for one-off projects.
- An assembler you've reserved for a different script.

## Interaction with `[Stock]` containers

Crane does not maintain stock containers — that's [Goose's job](Goose-Stock-Containers). When both scripts run on the same grid, the typical pattern is:

- **Goose** routes assembler outputs into `[Stock]` containers (using the same category tags as the rest of your sorting setup).
- **Crane** counts the grid total (everything Crane can see) when measuring against quotas, so items sitting in stock containers count toward the autocraft target.

You don't need any special configuration to make this work; Crane queries the grid totals from its own catalog scan, which sees everything Goose's sort step has placed.

# Status and Errors

Crane writes two live displays to LCDs in its configured group: a **status display** on every `[CCraft]` LCD and a **warning list** on every `[CError]` LCD. The PB's Echo also shows a short pipeline summary.

## The `[CCraft]` status display

Crane overwrites the surface of every `[CCraft]` LCD on every cycle with a table that looks like:

```
=== Crane Autocraft ===
Pool: 4 assembler(s)
Reserved (Disassemble): Assembler 3
ITEM                  TARGET    ACTUAL    STATUS
SteelPlate            5000      4821      Crafting (179 queued, 2 asm)
Construction          E 200     245       Disassembling (45 queued, 1 asm)
InteriorPlate         2000      2000      OK
MotorComponent        x         312       OK
LargeTube             200       0         BlockedNeedsLearn
BulletproofGlass      500       500       OK
```

| Column | Meaning |
| --- | --- |
| `ITEM` | Short form of the quota key (just the subtype, truncated to fit). |
| `TARGET` | The target value. Exact-mode targets are prefixed `E `. |
| `ACTUAL` | Current grid total of the item across everything Crane can see. |
| `STATUS` | Current line status. When work is queued, also shows `(N queued, M asm)` where `N` is queued amount across the pool and `M` is the number of assemblers currently working on this item. |

### Status values

| Status | Meaning |
| --- | --- |
| `OK` | Target met; no queue activity. |
| `Crafting` | Below target; assemblers are queued to make up the deficit. |
| `Disassembling` | Above an Exact target; assemblers are queued in Disassembly mode. |
| `BlockedNeedsLearn` | Blueprint unresolved — manually queue one of this item in any pool assembler to teach Crane. See [Blueprint Learning](Crane-Blueprint-Learning). |
| `BlockedNoCapableAsm` | No assembler in the pool can build this item. May indicate a missing assembler type or a modded item that requires a specific assembler. |
| `BlockedNoAssembler` | The pool is empty — the configured group has no assemblers, or they're all `[Ignore]`/`[Manual]`/`[Locked]`. |
| `Disabled` | `enableAutocraft=false` in CustomData. |

The `Reserved (Disassemble): <name>` line only appears when both kinds of work are pending and the pool has at least 2 assemblers. See [Autocrafting Quotas → Disassemble reservation](Crane-Autocrafting-Quotas#disassemble-reservation).

## The `[CError]` LCD

Crane writes a deduplicated warning list to every `[CError]` LCD in the configured group:

```
=== Crane Errors ===
[Crane] Blueprint for 'Component/LargeTube' not resolved. Manually queue one to seed.
[Crane] Could not resolve item type for 'Component/BadItem' (x3)
[Crane] CustomData parse failed: ...
```

Each distinct warning is shown once. A `(xN)` suffix appears after warnings that have recurred. Warnings persist until they fall off the end (`maxWarningEntries`, default 32).

If you have no `[CError]` LCD in the group, warnings still go to the action log and Echo summary — the LCD is just a convenience for a dedicated dashboard.

## Echo (PB display)

Crane writes a short pipeline summary to the PB's own Echo every tick. It looks similar to Goose's Echo: the current pipeline step, instruction count, last action, and recent warning keys. Use it for low-level debugging when the `[CError]` LCD isn't enough.

## Debug logging

Two ways to enable verbose logging:

```
debug on
debug off
```

…run as a PB argument, or set the persistent value in CustomData:

```ini
[Crane]
debugLogging=true
```

With `debugLogging=true`, every queue mutation Crane makes is recorded to the action log. Expect the log to fill quickly — bump `maxActionLogEntries` if you want a longer history.

## CustomData edits on the `[CCraft]` LCD

Crane is careful not to clobber your edits to the `[CCraft]` LCD's CustomData. The status display is written to the LCD's **surface**, not its CustomData. The CustomData holds:

- The `[Crane]` section — your quota dictionary (live-merged each cycle).
- The `[CCraftBlueprints]` section — the learned blueprint cache (written on diff).

Edits to the `[Crane]` section are preserved verbatim across cycles. The blueprint section is spliced in/out without touching anything else. Any other sections in the LCD's CustomData are left alone.

## Planned features

The following are documented in the [Production Management functional design](Production-Management-%E2%80%90-Functional-Design) but are **not implemented** in the current build:

- **Refinery management** — input feeding, ore-acceptance probing, per-refinery role tags (`[Refine:Iron]`), ore priority queue, ingot-quota bias, and the autocraft↔refinery demand cascade.
- **One-off build commands** — there is no `craft N Item` PB argument; all autocraft is dictionary-driven.
- **Per-category assembler tagging** — no `[Craft:Components]` style tag to dedicate assemblers by category.
- **Per-item ETA aggregation** — the status display does not forecast completion time.
- **Automatic blueprint discovery** — blueprints that don't resolve via the cascade still require manual seeding (queue one of the item).
- **Cross-grid wireless production** — no antenna/IGC support for production blocks on distant grids.
- **IPC channel with Goose** — both scripts read `[Stock]` container CustomData independently; there is no shared channel for live deficit signals.

These items will be addressed in future Crane releases. See the [Production Management design](Production-Management-%E2%80%90-Functional-Design) for the intended behavior.

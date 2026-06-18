# Refinery Feeding

Goose can keep refineries fed with ore by a **per-refinery priority list**. This is a standalone-Goose convenience: if you also run **Crane**, Crane owns refinery feeding and Goose stands down automatically (see [Crane and Goose together](#crane-and-goose-together) below).

Refinery feeding is **opt-in per refinery**. Goose never touches a refinery's input until you uncomment ores in that refinery's CustomData. A refinery whose list is left fully commented is ignored entirely: its conveyor, input, and queue are untouched.

> Refinery **output** (the ingots a refinery produces) is always handled by the normal [sorter](Goose-Sorting-and-Categories), whether or not refinery feeding is enabled. Feeding only concerns the **input** side.

## Enabling feeding on a refinery

Open the refinery's CustomData. After one cycle Goose writes a commented `[Goose]` ore-priority list there, in default rare-to-common order:

```ini
[Goose]
; Refinery ore priority (top = highest). Uncomment ores to feed this refinery.
; Highest available ore fills first; when it is gone grid-wide, the next fills in.
; Commented-out ores are returned to storage. Leave all commented to ignore this refinery.
; Stone
; Platinum
; Uranium
; Gold
; Silver
; Magnesium
; Cobalt
; Silicon
; Nickel
; Iron
```

**Uncomment a line to feed that ore** (remove the leading `; `). Priority is **top-to-bottom**: the highest uncommented ore that exists on the grid fills first. The order of the lines is the priority, so reorder lines to change priority.

```ini
[Goose]
; ...
; Stone
Platinum
Uranium
; Gold
; Silver
; Magnesium
; Cobalt
; Silicon
; Nickel
Iron
```

With the list above, Goose will:

1. Turn off the refinery's **Use Conveyor System** (so Goose owns the input feed).
2. Fill the input toward [`refineryInputFillPercent`](Goose-Setup-and-Configuration#keys) (default 50% of input volume) with **Platinum** first.
3. When no Platinum remains anywhere on the grid, fall through to **Uranium**, then **Iron**.
4. Never add Gold, Silver, or any other ore that is not uncommented.

Ore is pulled from **anywhere on the construct except other refineries** (cargo, connectors, etc.). Goose never steals ore from one refinery to feed another.

> The list is injected **once**, when the refinery first has no `[Goose]` section. After that Goose only reads it, so your edits and reordering are preserved. To regenerate a fresh default list, delete the entire `[Goose]` section and wait for the next cycle.

## Removing an ore

To stop refining an ore, comment its line back out (or delete it). On the next cycle Goose pulls that ore **out** of the refinery's input and returns it to your `[Ores]` storage, then resumes feeding whatever is still on the list.

This requires at least one container tagged `[Ores]` (see [Sorting and Categories](Goose-Sorting-and-Categories)). If none exists, Goose logs a one-shot warning and leaves the ore in place rather than dumping it somewhere arbitrary.

## Crane and Goose together

If **Crane** is running on the grid, Goose **does not manage refineries at all** — no template is written, no ore is fed or evacuated, conveyors are left as-is. Crane owns refinery feeding (with richer rare-to-common bias and per-ingot thresholds; see [Production Management](Production-Management-%E2%80%90-Functional-Design)).

Goose detects Crane over the **Goose-Crane bridge**. This means the bridge must be enabled on both scripts (`enableBridge=true`, matching `bridgeChannelTag`). If you deliberately run the bridge disabled while Crane is present, Goose cannot see Crane; set [`enableRefineryManagement=false`](Goose-Setup-and-Configuration#keys) to keep Goose off the refineries by hand.

## Configuration

Two PB-level keys in the `[Goose]` section control the feature (see [Setup and Configuration](Goose-Setup-and-Configuration#keys)):

| Key | Default | Notes |
| --- | --- | --- |
| `enableRefineryManagement` | `true` | Master switch. Auto-disabled whenever Crane is detected over the bridge. Set `false` to keep Goose off refineries manually. |
| `refineryInputFillPercent` | `50` | Percent (0–100) of each managed refinery's input to keep filled with priority ore. `0` disables feeding (conveyor is still turned off and off-list ore is still evacuated). Out-of-range values are clamped with a one-shot warning. |

## Notes and limits

- Only the **vanilla ore set** is offered (`Stone, Platinum, Uranium, Gold, Silver, Magnesium, Cobalt, Silicon, Nickel, Iron`). Modded ores cannot be fed.
- The fill target is **approximate** — the last accepted stack may push the input modestly past `refineryInputFillPercent`. Excess ore simply queues; it is harmless.
- A refinery you have **also** tagged `[Stock]` already has a `[Goose]` section (its stock quotas), so Goose will not inject an ore list there and the refinery is not feed-managed. Pick one role per refinery.

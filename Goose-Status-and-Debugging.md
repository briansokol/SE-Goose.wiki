# Status and Debugging

Goose writes a short status block to the PB's Echo every tick, and can also drive two optional LCD displays: a per-category fill board on `[GStatus]` panels and a warning list on `[GError]` panels.

## The `[GStatus]` display

Name any LCD (or any block with a text surface, such as a cockpit) so its name contains `[GStatus]`, and Goose overwrites its first surface every cycle with a per-category fill board:

```
=== Goose Status ===
Ores     [######----]  60%
Ingots   [###-------]  32%
Comps    [#---------]  12%
Misc     NO CONTAINER
```

Each row is one item category. The bar and percentage show how full that category's containers are **combined**: Goose sums the current and maximum volume across every container tagged for the category, so `Ores: 60%` means the Ores containers are 60% full overall.

- A category appears when it has at least one tagged container **or** has items present on the grid.
- A category with items but **no** tagged container shows `NO CONTAINER` (and also raises a `[GError]` warning).
- Containers carrying more than one category tag (e.g. `[Ores] [Ingots]`) are counted in full toward **each** category, since their free space can serve either. Percentages across categories therefore need not sum to a grid total.

## The `[GError]` display

Name an LCD so its name contains `[GError]` and Goose writes its deduplicated warning list to that surface:

```
=== Goose Errors ===
[Goose] Ores present but no container tagged. Tag a container [Ores].
[Goose] Block group 'Cargo' not found. Managing nothing until it exists. ...
nametag:parse:Welder Crate [Stock] [bad/tag:foo]:bad/tag:foo (x3)
```

This is the same warning set summarized on the Echo display (see the [Warning catalog](#warning-catalog) below). Each distinct warning is shown once; a `(xN)` suffix appears after warnings that have recurred. When there are no warnings the panel reads `(no errors)`.

Both tags honor the usual scope and opt-out rules: the panel must be in scope, and `[Ignore]` / `[Locked]` exclude it. A single panel may carry both tags. Add or rename a panel and run `rescan` (or wait for the next automatic rescan) to pick it up.

## The Echo display

Goose writes a status block to the PB's Echo every tick. A typical display looks like this:

```
Goose v1 step 3.2 categorize containers
Instr: 4521/50000
LastRunMs: 0.42
Last: cmd: rescan | sort: pulled 12 SteelPlate -> Crate
Warnings(2):
  balancer:bad-ratio:reactorUraniumIngotsPer1000L
  nametag:parse:Welder Crate [Stock] [bad/tag:foo]:bad/tag:foo
```

| Line | What it tells you |
| --- | --- |
| `Goose v1 [PAUSED]? step X.Y label` | Pipeline step the script is currently on. `[PAUSED]` appears between `v1` and `step` when paused. |
| `Instr: cur/max` | Instruction count this tick vs. the PB cap. If `cur` regularly approaches `max`, lower `budgetFraction` in CustomData. |
| `LastRunMs: x.xx` | Wall-clock duration of the last tick, in milliseconds. |
| `Last: …` | Most recent actions (newest left). Capped at `maxActionLogEntries`. |
| `Warnings(N):` | Total distinct warnings since boot, with up to five most-recent keys listed below. |

## Action log

The action log captures every notable thing the script did: sort transfers, balancer pushes, command invocations. It is small by default (48 entries). Increase with:

```ini
[Goose]
maxActionLogEntries=128
```

Routine sort/balancer transfers are only added to the action log when **debug logging** is on.

## Debug logging

Two ways to toggle debug logging:

```
debug on
debug off
```

…run as a PB argument, or set the persistent value in CustomData:

```ini
[Goose]
debugLogging=true
```

With debug on, every transfer is logged, including the per-block `UseConveyor` toggling done by the balancer. Expect the action log to fill quickly; increase `maxActionLogEntries` if you want a longer history.

## Warning catalog

Each warning Goose emits has a stable **key** so the same warning is only counted once even if it recurs every tick. Common warnings:

| Key shape | Meaning |
| --- | --- |
| `[Goose] CustomData parse failed: …` | The PB's `[Goose]` section is not valid INI. Goose continues with the previous values. |
| `balancer:bad-percent:<key>` | A fill-percent value (`gasIceFillPercent` / `weaponAmmoFillPercent`) was outside `0..100`. Goose clamped it; fix the value to dismiss. |
| `balancer:bad-ratio:reactorUraniumIngotsPer1000L` | A negative reactor ingots-per-1000L value was clamped to `0`. Fix the value to dismiss. |
| `balancer:deprecated:reactorUraniumFillPercent` | The old `reactorUraniumFillPercent` key was found in CustomData. It is ignored; replace it with `reactorUraniumIngotsPer1000L` (suggested `10`) to dismiss. |
| `[Goose] Unknown category '<x>' for override <key>` | An `Override.<TypeId>=<bad-name>` value isn't a valid category. |
| `nametag:parse:<block>:<token>` | A bracketed `Type/Subtype:value` token in a stock container's name didn't parse. The token is shown verbatim. |
| `status:no-container:<category>` | The grid holds items of `<category>` but no container is tagged for it. Tag a container `[<category>]` to give those items a home and dismiss the warning. |

The full warning text is written to the action log; only the **key** is shown on the Echo summary.

## Diagnostic checklist

If the script doesn't seem to be doing what you expect:

1. **Is it paused or halted?** The status line reads `[PAUSED]` after a `pause` command (run `resume`). A banner reading `** HALT: another Goose runs on this exact grid... **` means a second Goose is on the same construct, disable one. A `** STANDBY: deferring to a higher-priority docked Goose **` banner means a docked, higher-priority Goose has taken over; this is normal and clears on undock. See [Federating docked ships](Goose-Setup-and-Configuration#federating-docked-ships).
2. **Is the block on the same construct?** Goose ignores other constructs.
3. **Is the block tagged `[Ignore]` or `[Locked]`?** Both opt it out of management.
4. **Is the block on a subgrid past a `[NoSubgrid]`-tagged base?** A rotor / piston / hinge base tagged `[NoSubgrid]` excludes its top grid and every grid downstream of it; check every mechanical base between the PB and the missing block.
5. **Is the block on a docked ship?** Docked grids are out of scope unless **both** connectors are tagged `[Federate]` and actively locked (mutual consent, single-side tags do nothing). If the docked grid also runs Goose, check the priorities: equal priorities never federate, and the lower-priority side defers to the higher one. Federation does not chain; a ship docked to a federated ship is *not* admitted. Check `enableConnectorFederation` and `enableMultiGooseArbitration` in CustomData aren't `false`.
6. **Did you rename a block, or just re-tag a connector?** Run `rescan` to pick up name changes immediately. If scope still looks wrong after a rescan (e.g. an undocked ship is lingering), run `reset-scope` to force a full rebuild.
7. **Are quotas not parsing?** Check Warnings on the Echo and look for `nametag:parse:` or shape errors.
8. **Is the balancer not filling a reactor / weapon / gas?** Make sure the right `*FillPercent` is non-zero and the block isn't `[NoBalance]`.

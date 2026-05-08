# Status and Debugging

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

The action log captures every notable thing the script did — sort transfers, balancer pushes, command invocations. It is small by default (48 entries). Increase with:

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

With debug on, every transfer is logged, including the per-block `UseConveyor` toggling done by the balancer. Expect the action log to fill quickly — increase `maxActionLogEntries` if you want a longer history.

## Warning catalog

Each warning Goose emits has a stable **key** so the same warning is only counted once even if it recurs every tick. Common warnings:

| Key shape | Meaning |
| --- | --- |
| `[Goose] CustomData parse failed: …` | The PB's `[Goose]` section is not valid INI. Goose continues with the previous values. |
| `balancer:bad-percent:<key>` | A fill-percent value (`gasIceFillPercent` / `weaponAmmoFillPercent`) was outside `0..100`. Goose clamped it; fix the value to dismiss. |
| `balancer:bad-ratio:reactorUraniumIngotsPer1000L` | A negative reactor ingots-per-1000L value was clamped to `0`. Fix the value to dismiss. |
| `balancer:deprecated:reactorUraniumFillPercent` | The old `reactorUraniumFillPercent` key was found in CustomData. It is ignored; replace it with `reactorUraniumIngotsPer1000L` (suggested `25`) to dismiss. |
| `[Goose] Unknown category '<x>' for override <key>` | An `Override.<TypeId>=<bad-name>` value isn't a valid category. |
| `nametag:parse:<block>:<token>` | A bracketed `Type/Subtype:value` token in a stock container's name didn't parse. The token is shown verbatim. |

The full warning text is written to the action log; only the **key** is shown on the Echo summary.

## Diagnostic checklist

If the script doesn't seem to be doing what you expect:

1. **Is it paused?** The status line will read `[PAUSED]`. Run `resume`.
2. **Is the block on the same construct?** Goose ignores other constructs.
3. **Is the block tagged `[Ignore]` or `[Locked]`?** Both opt it out of management.
4. **Is the block on a subgrid past a `[NoSubgrid]`-tagged base?** A rotor / piston / hinge base tagged `[NoSubgrid]` excludes its top grid and every grid downstream of it — check every mechanical base between the PB and the missing block.
5. **Is the block on a docked ship?** Docked ships are out of scope unless a connector on the PB grid is tagged `[Federate]` and actively locked to that ship. Federation does not chain — a ship docked to a federated ship is *not* admitted. Check `enableConnectorFederation` in CustomData isn't `false`.
6. **Did you rename a block, or just re-tag a connector?** Run `rescan` to pick up name changes immediately. If scope still looks wrong after a rescan (e.g. an undocked ship is lingering), run `reset-scope` to force a full rebuild.
7. **Are quotas not parsing?** Check Warnings on the Echo and look for `nametag:parse:` or shape errors.
8. **Is the balancer not filling a reactor / weapon / gas?** Make sure the right `*FillPercent` is non-zero and the block isn't `[NoBalance]`.

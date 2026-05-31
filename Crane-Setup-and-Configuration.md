# Setup and Configuration

Crane is a companion script to [Goose](Goose-Setup-and-Configuration). It runs on its own Programmable Block and drives assembler queues from a quota dictionary you maintain on a dedicated LCD. Crane does **not** sort items or manage stock containers; that's Goose's job. The two scripts can run on the same grid without coordinating, or Crane can run alone if you don't need inventory sorting.

## Install

1. Place a Programmable Block on the grid you want Crane to manage. This is typically the same grid Goose runs on, but does not have to be.
2. Edit the PB and paste in the latest Crane script.
3. Compile. Crane sets its own update frequency on construction; you do not need to start it manually.

The script begins discovering blocks on its first tick.

## Scope and discovery

Crane auto-discovers the blocks it manages; no block group is required. (You can *optionally* name a group to restrict which assemblers and refineries Crane drives, see [Limiting managed targets to a block group](#limiting-managed-targets-to-a-block-group) below.) A block is in scope when it sits on a grid Crane considers part of its construct:

- The Crane PB's own grid (`Me.CubeGrid`).
- Any subgrid reachable by traversing rotors, hinges, or pistons. Tag a mechanical block `[NoSubgrid]` to stop traversal across it.
- Any docked grid reachable through a connector on the PB's grid that carries the `[Federate]` tag. Federation is gated by the `enableConnectorFederation` config key (default `true`); set it to `false` to disable connector traversal entirely.

Within scope, Crane picks up:

- Every **assembler**. Tag an assembler with `[Ignore]`, `[Manual]`, or `[Locked]` to exclude it.
- Every text-surface block tagged **`[CCraft]`**: the quota dictionary lives in this LCD's CustomData, and the live status display is written to its surface.
- Every text-surface block tagged **`[CError]`**: Crane writes its deduplicated warning list to these.

Blocks outside scope (a separate grid not federated via `[Federate]`, or a subgrid behind a `[NoSubgrid]` mechanical block) are invisible to Crane.

### Limiting managed targets to a block group

Set the `blockGroup` INI key (below) to the name of an in-game terminal group to restrict the **assemblers and refineries Crane drives** to that group's members. This is a target filter, not a scope filter: Crane still pulls ingots, components, and ore from the whole construct and still counts items grid-wide for quota decisions; it just only queues work on and feeds group-member assemblers and refineries.

`[CCraft]` and `[CError]` LCDs are unaffected by the group, so you can place status and error displays anywhere in scope.

If the named group does not exist, Crane manages **no** assemblers or refineries and logs a one-shot warning; fix the name and run `rescan` to recover. Leaving `blockGroup` empty (the default) drives every in-scope assembler and refinery. Edit group membership in-game and run `rescan` to pick up the change.

### Block tags

| Tag | Effect |
| --- | --- |
| `[CCraft]` | LCD acts as the quota dictionary host and live status display. |
| `[CError]` | LCD displays the deduped warning list. |
| `[Ignore]` / `[Manual]` / `[Locked]` | Excludes a block (assembler, LCD, anything) from Crane's pool. All three tags are equivalent; pick whichever reads best in your naming. |

## PB CustomData: `[Crane]` section

All script-level configuration lives in a single `[Crane]` section in the PB's CustomData. Crane auto-seeds the section on first run with the three most-commonly-tuned keys plus inline comments. The script re-reads this section whenever it changes; you do not need to recompile.

```ini
[Crane]
; Master autocraft kill-switch.
enableAutocraft=true
; When true, [Federate]-tagged connectors on this grid admit the docked remote grid into Crane's management scope.
enableConnectorFederation=true
; Optional terminal-group name; when set, Crane drives only that group's assemblers and refineries.
blockGroup=
; Maximum total queue depth Crane will maintain per (assembler, blueprint) pair.
autocraftMaxQueueDepth=100
```

### Keys

| Key | Default | Notes |
| --- | --- | --- |
| `enableAutocraft` | `true` | Master autocraft kill-switch. When `false`, Crane stops queueing and unqueueing work but still discovers blocks and parses the dictionary. |
| `enableConnectorFederation` | `true` | When `true`, `[Federate]`-tagged connectors on this PB's grid admit the docked remote grid into scope. Set `false` to confine Crane to this grid and its mechanical subgrids only. |
| `blockGroup` | (empty) | Optional terminal-group name. When set, Crane queues work on and feeds **only** that group's assemblers and refineries; materials are still pulled and items still counted grid-wide. Empty (default) drives every in-scope assembler and refinery. See [Limiting managed targets to a block group](#limiting-managed-targets-to-a-block-group). |
| `autocraftMaxQueueDepth` | `100` | Maximum queue depth Crane will add per assembler/blueprint pair. |
| `rescanIntervalTicks` | `600` | Ticks between automatic rescans of managed blocks. With `Update100` frequency, 600 ticks is roughly 10 seconds. The `rescan` command forces an immediate rescan. |
| `budgetFraction` | `0.8` | Fraction of the PB instruction budget Crane may use per tick. Lower values smooth performance on busy grids; higher values let Crane finish each cycle sooner. |
| `debugLogging` | `false` | When `true`, every queue mutation is added to the action log. |
| `maxActionLogEntries` | `48` | Most-recent actions kept for the Echo display. |
| `maxWarningEntries` | `32` | Distinct warnings remembered before old ones roll off. |

Only `enableAutocraft`, `enableConnectorFederation`, `blockGroup`, and `autocraftMaxQueueDepth` are seeded automatically. The other keys are read with the defaults above if absent; add them to the `[Crane]` section to override.

## Commands

Run the PB with one of these arguments (Toolbar action → "Run with argument", or via a Sensor / Button).

| Command | Effect |
| --- | --- |
| `rescan` | Force an immediate rescan; also re-reads CustomData. Useful after adding or renaming blocks. |
| `pause` | Stop running the per-tick pipeline. Discovery state is preserved; assembler queues are left as-is. |
| `resume` | Resume after `pause`. |
| `debug on` / `debug off` | Toggle `debugLogging` without editing CustomData. |
| `reset-scope` | Clear the in-scope grid set and force a full rebuild on the next tick. Useful when scope appears wrong (e.g. after detaching a subgrid). |

## Next steps

- [Autocrafting Quotas](Crane-Autocrafting-Quotas): the dictionary syntax on the `[CCraft]` LCD and how Crane dispatches work across the assembler pool.
- [Blueprint Learning](Crane-Blueprint-Learning): how Crane resolves blueprints and what to do when an item reports `NeedsLearn`.
- [Status and Errors](Crane-Status-and-Errors): what the `[CCraft]` status display and `[CError]` LCD show.

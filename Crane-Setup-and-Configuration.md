# Setup and Configuration

Crane is a companion script to [Goose](Goose-Setup-and-Configuration). It runs on its own Programmable Block and drives assembler queues from a quota dictionary you maintain on a dedicated LCD. Crane does **not** sort items or manage stock containers — that's Goose's job. The two scripts can run on the same grid without coordinating, or Crane can run alone if you don't need inventory sorting.

## Install

1. Place a Programmable Block on the grid you want Crane to manage. This is typically the same grid Goose runs on, but does not have to be.
2. Edit the PB and paste in the latest Crane script.
3. Compile. Crane sets its own update frequency on construction; you do not need to start it manually.

The script begins discovering blocks on its first tick.

## Block group

Crane manages every block in a single named block group. The default group name is **`Crane`**; change it via the `groupName` key in CustomData (below).

The group must contain:

- Every **assembler** you want Crane to manage. Tag assemblers with `[Ignore]`, `[Manual]`, or `[Locked]` to exclude them while leaving them in the group.
- At least one **`[CCraft]` LCD** — the quota dictionary lives in this LCD's CustomData, and the live status display is written to its surface.
- Optionally, one or more **`[CError]` LCDs** — Crane writes its deduplicated warning list to these.

Blocks not in the configured group are invisible to Crane.

### Block tags

| Tag | Effect |
| --- | --- |
| `[CCraft]` | LCD acts as the quota dictionary host and live status display. |
| `[CError]` | LCD displays the deduped warning list. |
| `[Ignore]` / `[Manual]` / `[Locked]` | Excludes a block (assembler, LCD, anything) from Crane's pool. All three tags are equivalent; pick whichever reads best in your naming. |

## PB CustomData — `[Crane]` section

All script-level configuration lives in a single `[Crane]` section in the PB's CustomData. Crane auto-seeds the section on first run with the three most-commonly-tuned keys plus inline comments. The script re-reads this section whenever it changes; you do not need to recompile.

```ini
[Crane]
; Block group Crane will manage. Add assemblers, [CCraft] LCDs, and [CError] LCDs to this group.
groupName=Crane
; Master autocraft kill-switch.
enableAutocraft=true
; Maximum total queue depth Crane will maintain per (assembler, blueprint) pair.
autocraftMaxQueueDepth=100
```

### Keys

| Key | Default | Notes |
| --- | --- | --- |
| `groupName` | `Crane` | Name of the block group Crane scans for managed blocks. |
| `enableAutocraft` | `true` | Master autocraft kill-switch. When `false`, Crane stops queueing and unqueueing work but still discovers blocks and parses the dictionary. |
| `autocraftMaxQueueDepth` | `100` | Maximum queue depth Crane will add per assembler/blueprint pair. |
| `rescanIntervalTicks` | `600` | Ticks between automatic rescans of managed blocks. With `Update100` frequency, 600 ticks is roughly 10 seconds. The `rescan` command forces an immediate rescan. |
| `budgetFraction` | `0.8` | Fraction of the PB instruction budget Crane may use per tick. Lower values smooth performance on busy grids; higher values let Crane finish each cycle sooner. |
| `debugLogging` | `false` | When `true`, every queue mutation is added to the action log. |
| `maxActionLogEntries` | `48` | Most-recent actions kept for the Echo display. |
| `maxWarningEntries` | `32` | Distinct warnings remembered before old ones roll off. |

Only `groupName`, `enableAutocraft`, and `autocraftMaxQueueDepth` are seeded automatically. The other keys are read with the defaults above if absent; add them to the `[Crane]` section to override.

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

- [Autocrafting Quotas](Crane-Autocrafting-Quotas) — the dictionary syntax on the `[CCraft]` LCD and how Crane dispatches work across the assembler pool.
- [Blueprint Learning](Crane-Blueprint-Learning) — how Crane resolves blueprints and what to do when an item reports `NeedsLearn`.
- [Status and Errors](Crane-Status-and-Errors) — what the `[CCraft]` status display and `[CError]` LCD show.

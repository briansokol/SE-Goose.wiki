# Blueprint Learning

To queue an item, Crane needs to know which **blueprint** the assembler should use. The blueprint's subtype usually matches the item's subtype — but not always. The classic example is `Construction`: the item is `MyObjectBuilder_Component/Construction`, but the blueprint is `ConstructionComponent`. Crane resolves these mismatches with a three-tier cascade plus passive learning.

## How resolution works

For each active quota line, Crane tries in order:

1. **Cache.** If Crane has already learned this item's blueprint, the mapping is in the persisted cache (see *Where the cache lives* below). The cached subtype is used directly.
2. **Curated mismatch map.** A small hard-coded table maps known vanilla mismatches (`Construction` → `ConstructionComponent`, etc.). If the entry exists and the assembler can use that blueprint, Crane caches it and uses it.
3. **Direct probe.** Crane builds a blueprint ID from the item's own subtype and asks the assembler `CanUseBlueprint(...)`. If it can, the mapping is cached.
4. **Passive learning fallback.** If none of the above works, the item is added to the `NeedsLearn` set and shown on the status LCD as `BlockedNeedsLearn`. Crane emits a one-shot warning on the `[CError]` LCD.

The cascade runs the first time a line becomes active and any time the cache is missing the entry. Once an item is cached, lookup is O(1).

## Manually teaching `NeedsLearn` items

When an item shows `BlockedNeedsLearn` on the status LCD:

1. Open any assembler that is **in Crane's pool** (in the configured group, not tagged `[Ignore]`/`[Manual]`/`[Locked]`).
2. Manually queue **one** of the item. Use the assembler's normal blueprint browser; you don't need to queue many — even a count of 1 is enough.
3. On its next cycle, Crane scans the assembler's queue, sees a blueprint whose subtype either matches the item's subtype or matches a curated map entry, and stores the mapping.

The next cycle after that, the item's status will flip from `BlockedNeedsLearn` to either `OK` or `Crafting`, and the action log will record `[Crane] Learned blueprint for <key>`.

You can let your manually-queued unit complete or remove it; the mapping persists either way.

## Where the cache lives

Learned blueprints are persisted to the `[CCraftBlueprints]` section on the same `[CCraft]` LCD that hosts the quota dictionary. The section is appended after the `[Crane]` section and looks like:

```ini
[CCraftBlueprints]
Component/Construction=ConstructionComponent
Component/InteriorPlate=InteriorPlate
Component/SteelPlate=SteelPlate
```

Crane writes this section on diff only. Your edits to the `[Crane]` section are preserved across writes — Crane splices the blueprints section in/out without touching anything else.

## Resetting the cache

To force Crane to re-resolve every blueprint:

1. Open the `[CCraft]` LCD's CustomData.
2. Delete the entire `[CCraftBlueprints]` section.
3. Save. On the next cycle Crane re-runs the cascade for every active line.

You don't normally need to do this. Reasons you might:

- A mod changed the blueprint mapping for an item and the cached entry is now stale.
- You suspect the cache picked the wrong blueprint for a custom item.
- You're debugging.

## What "needs learning" actually covers

Most vanilla components resolve via the curated map or direct probe — you'll typically only see `NeedsLearn` for:

- Modded components with non-obvious blueprint subtypes.
- A handful of vanilla items whose blueprint subtype has an unusual suffix that isn't in the curated map.

If you find yourself manually teaching the same vanilla item across many saves, consider opening an issue — the curated map can grow.

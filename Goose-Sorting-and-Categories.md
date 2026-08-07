# Sorting and Categories

Goose sorts loose items by **category**. Each category has a tag; tag a container with one or more category tags and Goose will route matching items into it.

## Categories

| Tag | Holds |
| --- | --- |
| `Ingots` | Refined ingots (`MyObjectBuilder_Ingot`). |
| `Ores` | Raw ores (`MyObjectBuilder_Ore`). |
| `Components` | Construction components (steel plates, motors, etc.). |
| `Prototech` | Prototech components and the prototech subtype family. |
| `Tools` | Welders, grinders, drills. |
| `Bottles` | Oxygen and hydrogen bottles. |
| `Weapons` | Hand weapons: pistols, rifles, launchers, fire-arms, goggles. |
| `Ammo` | Ammo magazines. |
| `Consumables` | All food and drink: meal packs, raw and cooked meat, produce, algae, grain, medkits, powerkits. |
| `Seeds` | Plantable seeds (`MyObjectBuilder_SeedItem`). |
| `Misc` | Datapads and anything Goose doesn't recognize. |

Brackets around a category tag are **optional**. `Ingots Container`, `Ingots-Container`, and `Cargo Container [Ingots]` are all picked up as ingots routes. The bracketed form is recommended because it's explicit and is unambiguous if your block name happens to contain one of the category words for unrelated reasons (for example, a container literally named `Steel Ingots Storage`).

Tag matching is a plain substring scan, so a container may carry multiple category tags however you like to format them:

```
Cargo Container [Ingots] [Ores]
Bulk Crate Ingots Ores
```

Both lines above route the same way.

## Priority

Add `[P:N]` to a container's name to set its priority. **Lower numbers win.** The default priority is `100`; ties are broken by the order in which Goose discovered the blocks.

Unlike category tags, the priority tag must be in brackets; Goose looks for the literal `[P:` prefix.

```
Hangar Crate [Components] [P:50]
Storage Stack [Components] [P:200]
```

In this example, items prefer the hangar crate; the storage stack only fills once the hangar is full or unavailable.

## Other tags

These tags also need their brackets; Goose matches them with the brackets as part of the literal:

- `[Stock]`: see [Stock Containers](Goose-Stock-Containers).
- `[NoBalance]`, `[Balance=N]`: see [Consumer Balancing](Goose-Consumer-Balancing).
- `[Ignore]`, `[Locked]`: see [Setup and Configuration](Goose-Setup-and-Configuration#opting-blocks-out).
- `[NoSubgrid]` (rotor / piston / hinge **base** only): excludes the top grid and everything mechanically downstream. See [Setup and Configuration](Goose-Setup-and-Configuration#opting-out-an-entire-subgrid).
- `[Federate]` / `[Federate P:n]` (connector): admits the currently-locked remote grid into scope when **both** connectors are tagged (mutual consent). `P:n` sets a federation priority (lower wins; bare `[Federate]` = `P:0`) used to negotiate which side manages the shared scope when both grids run Goose. Non-transitive through further connectors. See [Setup and Configuration](Goose-Setup-and-Configuration#federating-docked-ships).
- `[<Type>/<Subtype>:<Value>]`: see [Name-Tag Quota Overrides](Goose-Name-Tag-Quota-Overrides).

## Default classification

When an item arrives in some non-stock inventory, Goose looks at its TypeId / Subtype to pick a category:

- `MyObjectBuilder_Ore` → **Ores**
- `MyObjectBuilder_Ingot` → **Ingots**
- `MyObjectBuilder_AmmoMagazine` → **Ammo**
- `MyObjectBuilder_Component`: prototech subtypes → **Prototech**, else **Components**
- `MyObjectBuilder_PhysicalGunObject`: welder/grinder/drill subtypes → **Tools**, weapon-shaped subtypes → **Weapons**
- `MyObjectBuilder_OxygenContainerObject`, `MyObjectBuilder_GasContainerObject` → **Bottles**
- `MyObjectBuilder_ConsumableItem` → **Consumables**
- `MyObjectBuilder_PhysicalObject`: `Algae` and `Grain` → **Consumables**, else **Misc**
- `MyObjectBuilder_SeedItem` → **Seeds**
- Anything else → **Misc**

Food is a single bucket. Meal packs, raw and cooked meats, fruit, vegetables, and mushrooms are all `MyObjectBuilder_ConsumableItem`; algae and grain aren't edible on their own so the game types them as `MyObjectBuilder_PhysicalObject`, and Goose routes them to **Consumables** anyway.

### Upgrading from 0.32

Two categories were removed and one was added:

- `[Ingredients]` and `[Meals]` are gone. Retag those containers `[Consumables]`; until you do, Goose won't route anything into them.
- Bottles moved out of `[Tools]` into the new `[Bottles]`. Tag a container `[Bottles]`, or `[Tools] [Bottles]` to keep bottles and hand tools together as before.

If Goose puts an item in the wrong place, override it in the PB CustomData:

```ini
[Goose]
Override.MyObjectBuilder_Datapad=Misc
```

See [Setup and Configuration](Goose-Setup-and-Configuration#routing-overrides) for full syntax.

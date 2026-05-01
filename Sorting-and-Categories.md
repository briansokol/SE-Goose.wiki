# Sorting and Categories

Goose sorts loose items by **category**. Each category has a tag; tag a container with one or more category tags and Goose will route matching items into it.

## Categories

| Tag | Holds |
| --- | --- |
| `[Ingots]` | Refined ingots (`MyObjectBuilder_Ingot`). |
| `[Ores]` | Raw ores (`MyObjectBuilder_Ore`). |
| `[Components]` | Construction components (steel plates, motors, etc.). |
| `[Prototech]` | Prototech components and the prototech subtype family. |
| `[Tools]` | Welders, grinders, drills, oxygen/gas bottles. |
| `[Weapons]` | Hand weapons — pistols, rifles, launchers, fire-arms, goggles. |
| `[Ammo]` | Ammo magazines. |
| `[Consumables]` | Edible items that aren't ingredients or meals. |
| `[Ingredients]` | Cooking ingredients (consumable subtype "Ingredient*"). |
| `[Meals]` | Cooked meals (consumable subtype "Meal*"). |
| `[Misc]` | Datapads and anything Goose doesn't recognize. |

A container may carry multiple category tags. The example below accepts both ingots and ores:

```
Cargo Container [Ingots] [Ores]
```

## Priority

Add `[P:N]` to a container's name to set its priority. **Lower numbers win.** The default priority is `100`; ties are broken by the order in which Goose discovered the blocks.

```
Hangar Crate [Components] [P:50]
Storage Stack [Components] [P:200]
```

In this example, items prefer the hangar crate; the storage stack only fills once the hangar is full or unavailable.

## Default classification

When an item arrives in some non-stock inventory, Goose looks at its TypeId / Subtype to pick a category:

- `MyObjectBuilder_Ore` → **Ores**
- `MyObjectBuilder_Ingot` → **Ingots**
- `MyObjectBuilder_AmmoMagazine` → **Ammo**
- `MyObjectBuilder_Component`: prototech subtypes → **Prototech**, else **Components**
- `MyObjectBuilder_PhysicalGunObject`: welder/grinder/drill subtypes → **Tools**, weapon-shaped subtypes → **Weapons**
- `MyObjectBuilder_OxygenContainerObject`, `MyObjectBuilder_GasContainerObject` → **Tools**
- `MyObjectBuilder_ConsumableItem`: ingredient subtype → **Ingredients**, meal subtype → **Meals**, otherwise **Consumables**
- Anything else → **Misc**

If Goose puts an item in the wrong place, override it in the PB CustomData:

```ini
[Goose]
Override.MyObjectBuilder_Datapad=Misc
```

See [Setup and Configuration](Setup-and-Configuration#routing-overrides) for full syntax.

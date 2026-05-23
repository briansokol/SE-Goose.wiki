# Name-Tag Quota Overrides

You can set a stock container's quotas directly in its name, without opening CustomData. This is useful for one-off containers, scratch builds, and temporary deployments.

## Syntax

Wrap each rule in square brackets:

```
[<Type>/<Subtype>:<Value>]
```

The value uses exactly the same parser as a CustomData quota:

| Tag | Mode |
| --- | --- |
| `[Ingot/Iron:500]` | Exact |
| `[Ingot/Iron:500M]` | Minimum |
| `[Ore/Stone:1000L]` | Limiter |
| `[Component/Construction:All]` | All (uncapped pull) |

The container must still carry the `[Stock]` tag — name-tag overrides only apply to stock containers.

## Example

```
Welder Crate [Stock] [Tools] [Component/SteelPlate:200] [Ingot/Iron:500M]
```

This container is a stock-tagged tool route that also keeps exactly 200 steel plates and at least 500 iron ingots.

## Precedence over CustomData

If both the name and CustomData specify a quota for the same item, **the name tag wins**. Goose parses CustomData first, then overlays name-tag rules on top.

This means you can use CustomData for the bulk of your quota set and tweak a single item by editing the block name — handy when iterating in-game.

## What gets ignored

- Tokens that look like a category tag, priority tag, or `[Stock]` are not treated as quotas.
- A token without both `/` and `:` is silently ignored (it belongs to some other tag family).
- A token that has `/` and `:` but does not parse cleanly (bad type, bad value) is logged once as a warning, with the offending token quoted.

If a quota you expect isn't being applied, check the warnings list on the PB Echo (see [Status and Debugging](Goose-Status-and-Debugging)).

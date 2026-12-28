# Unjank

[Unjank](https://github.com/Smithed-MC/unjank) is an optional Fabric mod. Together with [JEI](https://modrinth.com/mod/jei), it shows the Heavy Workbench as its own recipe category, and players can use the `+` button to move the ingredients into the grid.

Your pack can add its own recipes to this category. Without the mod, these files are ignored.

| Requirement | Minimum version |
| ---         | ---             |
| Crafter     | 0.14.0          |
| Unjank      | 0.2.1           |

```{admonition} This only displays the recipe
:class: warning
The craft itself still has to be implemented with the [function tags](function_tag).
```

```{admonition} Errors block every data pack
:class: warning
When Unjank is installed, a single invalid file stops all the data packs of the world from loading. This includes recipes using `smithed.crafter:crafter` while Crafter is missing or older than 0.14.0, so make sure your pack comes with the right version.
```


## Adding a recipe

Create one file per recipe in `data/<namespace>/unjank/recipe/<name>.json` :

```json
{
    "category": "smithed.crafter:crafter",
    "slots": {
        "grid_0_0": {"source": {"type": "unjank:item", "item": {"id": "minecraft:copper_ingot"}}},
        "grid_0_1": {"source": {"type": "unjank:item", "item": {"id": "minecraft:flint"}}},
        "result": {"source": {"type": "unjank:loot", "loot": "example:flint_and_copper"}}
    }
}
```

### Slots :

The names are `grid_<row>_<column>`, both starting at 0 from the top left, and `result` for the output. Leave out the slots that are empty.

|            | Column 0   | Column 1   | Column 2   |
| ---        | ---        | ---        | ---        |
| **Row 0**  | `grid_0_0` | `grid_0_1` | `grid_0_2` |
| **Row 1**  | `grid_1_0` | `grid_1_1` | `grid_1_2` |
| **Row 2**  | `grid_2_0` | `grid_2_1` | `grid_2_2` |

For a shapeless recipe, put the ingredients in any of the grid slots.

### Sources :

| Type           | Shows                                    |
| ---            | ---                                      |
| `unjank:item`  | One item, with optional `components`     |
| `unjank:loot`  | The first item given by a loot table     |
| `unjank:group` | Several sources, shown one after another |

Use `unjank:group` when a slot accepts more than one item :

```json
{
    "source": {
        "type": "unjank:group",
        "items": [
            {"type": "unjank:item", "item": {"id": "minecraft:coal"}},
            {"type": "unjank:item", "item": {"id": "minecraft:charcoal"}}
        ]
    }
}
```

The `+` button looks for items with exactly the same components as the ones listed here. For custom items, use the loot table that gives them.

See the [Unjank README](https://github.com/Smithed-MC/unjank#recipe) for every available field.


## Custom crafting tables

Unjank finds the category of an opened block by reading `unjank.container_id` in the `minecraft:custom_data` component of the block entity. Crafter sets it to `smithed.crafter:crafter` on every barrel that has an armor stand tagged `smithed.crafter`, unless it already has a value.

If your own crafting table has a different category, set the id when you place the barrel :

```{code-block} mcfunction
:force:
setblock ~ ~ ~ barrel[facing=up]{
    components:{"minecraft:custom_data":{unjank:{container_id:"example:my_category"}}}
}
```

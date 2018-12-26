Custom items can be added by putting a JSON file like the one below in the `items` directory of your content pack.
This format is also used for configuring block items.

```json
{
  "id": "crafty:stone_rod",
  "tab": "misc"
}
```

## Properties
- `id` (required*): The identifier of your item (ex. `mypack:stick`)
  - \*Not required for block items.
- `tab`: The creative tab identifier (vanilla tabs aren't namespaced).
- `quirk`: The item type. Values: `none` (default), `food`
  - Not supported for block items.
- `food`: Food settings, loaded if `quirk` = `food`.
  - `hungerRestored` (integer)
  - `saturation` (float)
  - `wolfFood` (boolean)
  - `effect`: The status effect.
  - `effectChance` (float): The chance of the `effect` being applied.
  - `onConsume`: A world event happening on consumption.
  - `alwaysConsumable`: If true, can be consumed even if the hunger is full.
  - `consumeQuickly`: If true, the food is eaten much faster.
- `tooltip`: The item tooltip as a list of text components.
- `glowing`: If true, the item glows like an enchanted item.
- `onUse`: A world event happening on right clicking with this item.
Custom items can be added by putting a JSON file like the one below in the `items` directory of your content pack.
This format is also used for configuring block items.

```json
{
  "tab": "misc",
  "food": {
    "hungerRestored": 2,
    "saturation": 1.0
  }
}
```

## Properties
- `tab`: The creative tab identifier (vanilla tabs aren't namespaced).
- `quirk`: The item type. Currently the only item quirk is `none`.
  - Not supported for block items.
- `food`: Food settings, loaded if `quirk` = `food`.
  - `hungerRestored` (integer)
  - `saturation` (float)
  - `wolfFood` (boolean)
  - `effectChances` (list)
    - an entry:
      - `effect`: A status effect (see [[Data types]])
      - `chance` (float): The chance of the effect being applied
  - `onConsume`: A world event happening on consumption.
  - `alwaysEdible`: If true, can be eaten even if the hunger is full.
  - `eatenFast`: If true, the food is eaten much faster.
- `tooltip`: The item tooltip as a list of text components.
- `glowing`: If true, the item glows like an enchanted item.
- `onUse`: A world event happening on right clicking with this item.
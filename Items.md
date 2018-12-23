Custom items can be added by putting a JSON file like the one below in the items directory of your craftpack.
This format is also used for configuring block items.

```json
{
  "id": "crafty:stone_rod",
  "tab": "misc"
}
```

## Properties
- `id` (required*): The identifier of your item (ex. `mycraftpack:stick`)
  - \*Not required for block items.
- `tab`: The creative tab.
  - Values: `building_blocks`, `decorations`, `redstone`, `transportation`, `misc`, `food`, `tools`, `combat`, `brewing`
- `quirk`: The item type. Values: `none` (default), `food`
  - Not supported for block items.
- `food`: Food settings, loaded if `quirk` = `food`.
  - `hungerRestored` (integer)
  - `saturation` (float)
  - `wolfFood` (boolean)
- `tooltip` (0.2+): The item tooltip as a list of text components.
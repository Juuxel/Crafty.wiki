Custom blocks can be added by putting a JSON file like the one below in the `blocks` directory of your content pack.

```json
{
  "material": {
    "base": "minecraft:sandstone",
    "collidable": "false",
    "sounds": "wood"
  },
  "quirk": "falling",
  "item": {
    "tab": "building_blocks"
  },
  "outlineShape": [{"from": [0, 0, 0], "to": [16, 8, 16]}],
  "drops": [
    {
      "id": "crafty:sand_bricks",
      "amount": 5
    },
    {
      "id": "minecraft:redstone",
      "amount": 2,
      "tag": {
        "display": {
          "Name": "{\"text\":\"Sandy Redstone\"}",
          "Lore": ["{\"text\":\"Dropped from weird sandstone\"}"]
        }
      }
    }]
}
```

## Properties
- `material` (required): The material
  - `base`: The identifier of a block used as the base
  - `collidable`: If `false`, you can walk through the block. Either `true` or `false`.
  - `sounds`: The sound group of the block.
    - Vanilla values: `wood`, `gravel`, `grass`, `stone`, `metal`, `glass`, `wool`, `sand`, `snow`, `ladder`, `anvil`, `slime`, `wet_grass`, `coral`, `bamboo`, `bamboo_sapling`, `scaffolding`
  - `hardness`, `resistance`: Floats
  - `lightLevel`: The light level. Values: integers 0-15
  - `redstonePower`: The redstone level given by the block. Values: integers 0-15
  - `renderLayer` (added in 0.3.2): The render layer. Values:
    - `solid`: the default, a solid block
    - `cutout`: used for transparent blocks
    - `translucent`: used for translucent blocks
- `item`: Settings for the block item.
  - (Before 0.4.0) If missing, there will be no inventory item for the block.
  - (After 0.4.0) To remove a block item, set `"item": null` in your block JSON.
  - See [Items](https://github.com/Juuxel/Crafty/wiki/Items)
- `quirk`: The "block type". Values: `none`, `waterloggable`, `falling`
  - If Towelette is present, the quirk `towelette:fluidloggable` is added.
  - (Before 0.3.0) If Watered Down is present, the quirk `watereddown:fluidloggable` is added.
- `drops`: A list of block drops. Loot tables in datapacks override this.
  - See [Item stacks](https://github.com/Juuxel/Crafty/wiki/Item-stacks)
- `outlineShape`: A list of model elements defining the outline shape of the block.
- `collisionShape`: A list of model elements defining the collision shape of the block. If this is not present, the outline shape will be used instead.
- `onActivate`, `onPlaced`, `onBreak`: World events.
- `falling`: Can be optionally used to set additional settings for `falling` blocks.
  - `hurtsEntities` (true/false, default: false): Hurts entities when falling.
  - `breakingState` (a block state, see [[Data types]])
  - `breakingChance` (double, default: 0.2): The chance to convert this block to `breakingState` and run `onBreaking` when this block falls. Will not convert if `breakingState` is not set.
  - `onLanding`, `onBreaking`: World events.
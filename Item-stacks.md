Item stacks are defined as JSON objects:

```json
{
  "id": "minecraft:redstone",
  "amount": 5,
  "tag": {
    "display": {
      "Name": "{\"text\":\"Sandy Redstone\"}",
      "Lore": ["{\"text\":\"Dropped from weird sandstone\"}"]
    }
  }
}
```

## Properties
- `id` (required): the item ID
- `amount`: the amount of items (default: 1)
  - Can also be a range: `{"from": 1, "to": 10}`
- `tag`: the NBT tag
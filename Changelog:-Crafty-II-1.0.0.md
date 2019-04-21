## APRIL FOOLS! 😛

**Crafty II** is a full overhaul of Crafty. Instead of boring JSONs or hacky JSON5s, it uses the perfect format – *s-expressions*, placed in `.sexp` files in the familiar locations.

**Before**  
```json
{
  "material": {
    "base": "minecraft:dirt"
  },
  "item": {
    "tab": "building_blocks"
  },
  "outlineShape": [{
    "from": [ 6, 0, 6 ],
    "to": [ 10, 16, 10 ]
  }]
}
```

**After**  
```
(dict
  (material (dict
    (base minecraft:dirt)))
  (item (dict
    (tab building_blocks)))
  (outlineShape (list (dict
    (from (list 6 0 6))
    (to (list 10 16 10))))))
```

Crafty II uses [jsexp](https://github.com/julianmendez/jsexp/) for parsing s-exps.
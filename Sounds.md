## Sound events

Sound events can be defined in any JSON file in the `sound_events` directory of a content pack.

```json
{
  "events": [
    "boom"
  ]
}
```

**Properties**
- `events` (required): a list of sound events
  - The events get registered in the namespace of your content pack.

## Sound groups

Block sound groups are read from JSON files in the `sound_groups` directory of content packs.

```json
{
  "breakSound": "entity.chicken.ambient",
  "stepSound": "entity.cat.ambient",
  "placeSound": "crafty:various_animals",
  "hitSound": "entity.cow.ambient",
  "fallSound": "entity.sheep.ambient"
}
```

**Properties**  
All properties are required.

- `breakSound`, `stepSound`, `placeSound`, `hitSound`, `fallSound`: Sound events.
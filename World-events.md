```json
{
  "sound": "entity.cow.ambient",
  "actionBarMessage": {"text": "moo"}
}
```

World events are used for placing, breaking and right clicking blocks, as well as using items.

**Properties**  
All properties are optional.

- `sound`: A sound event that gets played.
- `spawnItems`: A list of item stacks that get spawned.
- `statusEffects`: A list of status effect given to the player.
- `particles`: A list of particles that get spawned.
- `chatMessages`: A list of text components that gets sent to the player.
- `actionBarMessage`: A text component that gets shown on the action bar.
- `destroy`: If true, the block gets destroyed. Only for block activations.
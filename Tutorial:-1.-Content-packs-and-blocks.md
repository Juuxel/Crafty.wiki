## Content packs
In Crafty, all content is added with **content packs**. They are a bit like resourcepacks, and they are placed in the `crafty` folder of your Minecraft folder, next to `mods` and `resourcepacks`. Let's call our first content pack `crafty_example`.

**Folders:**  
- crafty
  - **crafty_example**

> Note: Crafty doesn't currently support ZIP files as content packs, so you have to unzip any zipped content packs.

## Adding your first block

Blocks are placed in the `blocks` folder inside a content pack. Our first block will be named `simple_block`.

- crafty
  - crafty_example
    - **blocks**

You must create a file named *`simple_block.json`* in `blocks`.

---

**`crafty_example/blocks/simple_block.json`**

```json
{
  "material": {
    "base": "minecraft:dirt"
  },
  "item": {
    "tab": "building_blocks"
  }
}
```

- `material` describes the material of your block: strength, sounds and so on.
  - `base` is what the initial settings will be copied from. In our case, dirt from vanilla.
- `item` describes the item of your block
  - `tab` is the creative tab that your block can be found in.

---

- crafty
  - crafty_example
    - blocks
      - **simple_block.json**

If you launch the game now, you should see a block in the building blocks tab with a pink-black checkerboard pattern on it.

## Adding models and textures

In Minecraft, each block has a block model and an item model. There's also a *`blockstates`* file, telling the game where your block model is. These files must be created in a resource pack.

> You can find more info on resource packs in the Minecraft Wiki: [Resource pack](https://minecraft.gamepedia.com/Resource_pack).

### The `blockstates` file

The `blockstates` file will be placed in the *`assets/crafty_example/blockstates`* folder. In our case, it'll be called *`simple_block.json`*, as that is our block's name.

---

**`assets/crafty_example/blockstates/simple_block.json`**

```json
{
  "variants": {
    "": { "model": "crafty_example:block/simple_block" }
  }
}
```

---


Content packs are how content is added using Crafty. They are directories that are placed in the `crafty` subdirectory of the game directory (zips don't work!).

See a sample content pack [here](https://github.com/Juuxel/Crafty/tree/master/samples).

## Notes
- You can't add recipes through content packs. Use datapacks instead.
  - You can have global datapacks with [Cotton](https://minecraft.curseforge.com/projects/cotton) by placing them into `datapacks`.
- You can't add models, textures, sounds or language files through content packs. Use resource packs instead.
  - If your content pack's name is `mypack`, for example, you should place the assets in `<resource pack>/assets/mypack/`.

## Format
- `mypack`: the content pack directory (replace `mypack` with anything)
  - `blocks`: the block directory
  - `items`: the item directory
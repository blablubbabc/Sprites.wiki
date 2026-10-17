During startup, the plugin loads spritesheets from the `spritesheets` plugin folder, generates a [Minecraft font](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts) for each of them, and registers them so you can use them via [commands](https://github.com/blablubbabc/Sprites/wiki#commands), the spawner item, or in [animations](https://github.com/blablubbabc/Sprites/wiki/Animations).

Each spritesheet consists of a `.png` texture file and a `.yml` config file with the same name next to it.

## Data Format

- `rows`: The number of rows.
- `columns`: The number of columns.  
  Based on `rows` and `columns`, Minecraft divides the texture evenly into cells. See [About Minecraft Fonts](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#about-minecraft-fonts).
- `count`: The number of sprites. This can be less than `rows * columns` if not all cells of the texture file are used.
- `height`: The height of each sprite. If this does not match the cell height in the texture file, the sprite will be scaled accordingly in-game. See [About Minecraft Fonts](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#about-minecraft-fonts).
- `width`: The width of each sprite. The sprites do not necessarily have to be square.
- `monospaced`: If `true` (default), during resource pack generation, the Sprites plugin automatically adds a nearly transparent pixel to the last column of each cell in the texture file in order to ensure that all sprites render with the same width. See [Glyph Width](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-width).
- `advances`



## Default Spritesheets

- `sprites:example/explosion-1-d_64` and `sprites:example/explosion-1-d_128`  
  Source: https://ansimuz.itch.io/explosion-animations-pack
- Various [debug spritesheets](https://github.com/blablubbabc/Sprites/wiki/Debugging#debug-spritesheets)
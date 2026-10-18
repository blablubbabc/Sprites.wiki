During startup, the plugin loads spritesheets from the `spritesheets` plugin folder, generates a [Minecraft font](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts) for each of them, and registers them so you can use them via [commands](https://github.com/blablubbabc/Sprites/wiki#commands), the spawner item, or in [animations](https://github.com/blablubbabc/Sprites/wiki/Animations).

Each spritesheet consists of a `.png` texture file and a `.yml` config file with the same name next to it.

Each spritesheet is identified by a namespaced key, which is also the key used for its generated Minecraft font. The key is derived from the spritesheet's path inside the `spritesheets` folder, e.g. `spritesheets/example/explosion-1-d_128.yml` becomes `sprites:example/explosion-1-d_128`.

## Data Format

- `rows`: The number of rows.
- `columns`: The number of columns.  
  Based on `rows` and `columns`, Minecraft divides the texture evenly into cells. See [About Minecraft Fonts](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#about-minecraft-fonts).
- `count`: The number of sprites. This can be less than `rows * columns` if not all cells of the texture file are used.
- `height`: The rendered height of each sprite. If this does not match the cell height in the texture file, the sprite will be scaled by `height / cell_height` in-game. See [Glyph Scaling](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-scaling).
- `width`: The rendered width of each sprite, i.e. the texture cell width scaled by the same factor as `height`. The sprites do not necessarily have to be square.  
  Optional: If omitted, this is the same as `height`.
- `monospaced`: If `true` (default), during resource pack generation, the Sprites plugin automatically adds a nearly transparent pixel to the last column of each cell in the texture file in order to ensure that all sprites render with the same width. See [Glyph Width](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-width).
- `advances`: A list with the advance of each sprite (`count` values), in font pixels.  
  Only relevant for spritesheets with `monospaced: false`: For monospaced spritesheets, the advance is always equal to `width`.  
  The advance is the rendered width of the sprite in a text: It determines how much the subsequent content is shifted.  
  This must be equal to the width that Minecraft derives from the sprite's pixels in the texture file (see [Glyph Width](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-width)), scaled like the sprite by `height / cell_height`. It does not include the `1px` gap that Minecraft inserts behind each glyph. I.e.: `advance = round(actual_width * height / cell_height)`  
  The Sprites plugin uses the advances to measure texts of sprites, e.g. for the [culling](https://github.com/blablubbabc/Sprites/wiki/Sprite-Display#culling) of sprite displays.  
  Optional: If omitted, the plugin determines the advances from the texture file whenever it loads the spritesheet. Specifying the advances avoids this overhead.

## Example

```yaml
rows: 1
columns: 12
count: 12
height: 128
```

## Default Spritesheets

- `sprites:example/explosion-1-d_64` and `sprites:example/explosion-1-d_128`  
  Source: https://ansimuz.itch.io/explosion-animations-pack
- Various [debug spritesheets](https://github.com/blablubbabc/Sprites/wiki/Debugging#debug-spritesheets)
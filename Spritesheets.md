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
- `monospaced`: If `true` (default), the Sprites plugin automatically adds a nearly transparent pixel to the last column of each cell in the texture file in order to ensure that all sprites render with the same width. See [Monospaced Spritesheets](#monospaced-spritesheets)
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

## Advanced Topics

### Monospaced Spritesheets

For spritesheets with `monospaced: true` (default), during resource pack generation, the Sprites plugin automatically adds a nearly transparent pixel to the last column of each cell in the texture file in order to ensure that all sprites render with the same width. See [Glyph Width](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-width).

#### Configuration

- `resource-pack.texture-processing-threads` (default: `-1`): The maximum number of additional threads that help with processing the spritesheet textures during resource pack generation. `0`: None. `-1`: Half of the available processors.

### Smaller vs Larger Sprites

The Minecraft client has to render each glyph as one quad. The more text is being rendered, the more quads the GPU has to render.

If you want to render a larger image by placing small sprites side by side, it can make sense to instead combine these small sprites into fewer larger sprites up-front and then render those instead.

The disadvantage: You either lose the flexibility of how you can dynamically combine the smaller sprites into larger images, or you add both variants (small sprites and combined larger sprites) to the resource pack, increasing its size and the client's VRAM usage.

### Packing Spritesheets

If you have a large number of images, it can make sense to combine them into a smaller number of spritesheets. Each spritesheet becomes its own font in the resource pack. Fewer spritesheets mean:
- Less VRAM on the client. See the [Example](#example)
- Fewer font switches in texts: Each font switch in a text comes with bandwidth overhead on text updates. Sprites that are often shown together should therefore be in the same spritesheet.

#### Limits of a Single Spritesheet

- See [Spritesheet Fonts](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#spritesheet-fonts): Limited number of characters, and especially a limited number of `1-byte` encoded characters.
- All sprites of a spritesheet share the same cell size, and therefore the same rendered `width` and `height`.

#### Images of Different Sizes

Images of the same size, such as the frames of an animation or the tiles of a tile sheet, can simply go into the cells of a monospaced spritesheet: All sprites advance by the same full width of their cell.

Images of different sizes would usually need one spritesheet per size. Instead, you can group them by size:
1. Choose a few cell sizes, e.g. widths and heights of `8`, `16`, `32`, `64`, `128` and `256` pixels.
2. Place each image at the bottom left corner of the smallest cell that fits it. The rest of the cell stays transparent.
3. Use a non-monospaced spritesheet (`monospaced: false`), so that each sprite advances by the width of its own image instead of the width of its cell.  
   Minecraft derives this width from the last column with a pixel that is not fully transparent. If the last column of an image is fully transparent, add a nearly transparent pixel with an alpha of `1` to it.
4. Specify the `advances` of the sprites in the spritesheet configuration (see [Data Format](#data-format)). Otherwise, the plugin has to determine them from the texture whenever it loads the spritesheet.

The transparent parts of each cell compress well in the resource pack, but still use VRAM on the client. Choose cell sizes that minimize this overhead, i.e. that match the frequently used image sizes, while still limiting the number of spritesheets.

#### Example

You have 64 images that are all 32 pixels high, with widths from 1 to 64 pixels (one image of each width). Together, the images have `32 x (1 + 2 + ... + 64) = 32 x 2080 = 66,560` pixels.

The client stores the sprites of each font in one or more textures of `256 x 256` pixels RGBA (`256 KiB` of VRAM each). Minecraft leaves a gap of `1` pixel between the sprites in the font textures, so a font texture fits `floor(257 / (cell_width + 1)) x floor(257 / (cell_height + 1))` sprites of the same size, e.g. `3 x 7 = 21` sprites of `64 x 32` pixels.

| Spritesheets | Fonts | Texture Pixels | Font Textures (VRAM) |
| --- | --- | --- | --- |
| A: One spritesheet per width | `64` | `66,560` (1x) | `64` (`16 MiB`) |
| B: Widths up to 32 in cells of `32 x 32`, the others in cells of `64 x 32` | `2` | `32 x 32 x 32 + 32 x 64 x 32 = 98,304` (1.5x) | `1 + 2 = 3` (`0.75 MiB`) |
| C: One spritesheet with cells of `64 x 32` | `1` | `64 x 64 x 32 = 131,072` (2x) | `ceil(64 / 21) = 4` (`1 MiB`) |

Even though the packed spritesheets contain up to twice as many pixels due to their transparent padding, they need only a fraction of the video memory: In A, each font texture holds a single sprite of at most `64 x 32` pixels, and remains mostly empty.

#### When Separate Spritesheets Can Be Better

- The images already share a few sizes: Packing them barely reduces the number of fonts, but still adds padding.
- Large images:
  - A font texture of `256 x 256` pixels can only hold a single sprite larger than `127` pixels in both directions, regardless of whether its cell is `128` or `256` pixels large. Packing makes no difference.
  - Padding can push an image across the font texture packing limit: A single font texture can hold four `100 x 100` sprites, but only one in cells of `128 x 128` pixels. Similarly, font textures hold `3` sprites of up to `84` pixels side by side, but only `2` of `85` to `127` pixels.

Give large frequently used images their own exactly fitting spritesheet.

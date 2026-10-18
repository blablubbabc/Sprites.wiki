This page describes how sprites are rendered in-game.

After having generated [Spritesheet Fonts](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts), the Sprites plugin uses Minecraft [text display](https://minecraft.wiki/w/Display#Text_Displays) entities to render the sprites in-game.

Note: The sprites can also be shown in other places in which text can be rendered, such as in chat or on signs. But large sprites will overlay text content in the rows above.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/76a34197-b79d-4c6b-b072-0568981d579b" />

## Sprite Positioning

### Font Pixels vs World Coordinates

Sometimes, for precise positioning of sprites, it can be useful to convert between font pixels and world coordinates. The conversion factor depends on where the sprite is rendered:
- Text display: `1/40 * scale`
- Sign: `1/64 * 2/3 = 1/96`
- Hanging sign: `1/64 * 0.9`

I.e. for a text display at scale `1`, `40` font pixels equal the width of one block.

Note: If the font/[spritesheet](https://github.com/blablubbabc/Sprites/wiki/Spritesheets#data-format) `height` is not equal to the cell height in the texture file, Minecraft scales the texture pixels accordingly (see [Glyph Scaling](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-scaling)). I.e. one "font pixel" does not necessarily equal one pixel inside the texture file.

Example: Texture cell height `8px`, font/spritesheet height of `10px`: One texture pixel becomes in `1.25` font pixels in-game.

### Vertical Positioning

As outlined in [Spritesheet Fonts](https://github.com/blablubbabc/Sprites/wiki/), we apply an `ascent` of `height - 2` to make the sprite's bottom match the text display's bottom location (y coordinate).

Multi-line text has additional vertical spacing between lines:
- Text display lines: Line height of `10px`.
- Chat lines: Line height of `9px`.
- Sign lines:  Line height of `10px`.
- Hanging sign lines: Line height of `9px`.

Example: On a text display with multiple lines, sprites with a height of `8px` have a gap of `2px` between them, regardless of the applied `ascent` since the ascent is applied to the glyphs of both lines.

To perfectly align sprites vertically next to each other, you can either use two text display entities and position them according with an offset that matches the height of your sprite, or you only use sprites with a height multiple of `10px`.

Sign example: `8px` vs `10px` glyphs

<img height="300" alt="image" src="https://github.com/user-attachments/assets/6df6f6af-b020-40c0-82f3-4724d0861a9e" />

### Horizontal Positioning

Minecraft determines the glyph width from the last right-most column of pixels that contains an alpha value above `0` and then adds `1px` of additional spacing, even if there is no next character in the text. See [Glyph Width](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#glyph-width).

You can use the [Backspace Character](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#backspace-character-) and the [Space Font](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#space-font) to control the horizontal placement of a sprite within a line of text.

See [Line Width and Alignment](#line-width-and-alignment) for details on how Minecraft calculates the line width and how it places multi-line text based on the alignment.

Text displays always center their text.

However, the text centering seems to be off for text displays, i.e. the rendered glyph is not actually perfectly centered at the text display location.
- TODO Maybe a bug: Report to Mojang? Automatically compensate for this in the Sprites plugin? But: Would double the required network bandwidth.
- Example: The text rendered by text display at the origin with a single glyph of `8px` + the `1px` additional spacing is translated by `1 - (8+1)/2`, which results in a visual rendering of the 8 glyph pixels in the pixel range `-3.5 .. +4.5`, i.e. shifted `0.5px` to the right.
- Adding our [Backspace Character](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#backspace-character-) after the sprite to negate the `1px` advance even results in a `1px` shift: Translation of `1 - 8/2` results in a visual range `-3 .. +5`.  
- One workaround is to add an additional `1px` of spacing in addition to Minecraft's default spacing: `1 - (8+2)/2` results in the expected visual range of `-4 .. 4`.

## Line Width and Alignment

Text displays always center their text block, which is as wide as the widest line, at their location. The `alignment` (`center`, `left`, or `right`) determines how the individual lines are placed inside this text block. This is only relevant for multi-line text: For a single line, the text block is always as wide as this single line.

Sprite displays always left align their text: This ensures that all lines start at the same position, making it easier to keep rows of tiles aligned, even if some rows differ in width.

Minecraft measures each line by the sum of the advances of its characters (rounded up): Glyphs advance by their actual width + `1px`, and `space` characters by their advance, which can be negative. Where the glyphs are actually drawn is not taken into account.

Text displays then position their text as follows:
1. The text block is as wide as its widest line, but at least `0px`, and translated by `1 - width/2`.
2. The `alignment` of the text display places each line inside this block:
   - `center` (default): At `(width - line_width) / 2`.
   - `left` (our default): At `0`.
   - `right`: At `width - line_width`.

Negative spaces can result in glyphs being drawn outside the text block, and in text that is not centered:
- Two overlapping sprites (`16px` sprite, `-16px` space, `8px` sprite): The line width is `8px`, but the drawn sprites span `16px`. The text is centered as if it was `8px` wide, so the larger sprite extends `8px` further to the right than to the left.
- A negative space before the first sprite moves the sprite to the left of the text block.
- A trailing negative space (`16px` sprite, `-16px` space) results in a line width of `0px`: The sprite is not centered, but starts `1px` right of the text display location (see [Horizontal Positioning](#horizontal-positioning)).

API: `SpriteText` tracks both the width (the sum of the advances, which determines the placement of the text) and the horizontal extent of the drawn sprites. The horizontal extent is for example used to size the [Culling Box](#culling) of sprite displays to cover the drawn sprites.

## Culling

<img height="300" alt="image" src="https://github.com/user-attachments/assets/5f5141d9-558a-4f87-b534-46e3f1d804ce" />

To optimize the client-side rendering performance, the Sprites plugin tries to automatically calculate a culling box for spawned sprite text displays: Clients skip rendering display entities when their culling box is outside their view. The culling box must cover the whole text, taking into account the font (glyph sizes, ascents, etc.), the text display's `billboard` mode, text alignment, and how the text is rendered relative to the display entity's location.

The culling box covers the sprites where they are actually drawn, which can differ from the width that Minecraft uses to position the text (see [Line Width and Alignment](#line-width-and-alignment)).

You can use the [culling debug view](https://github.com/blablubbabc/Sprites/wiki/Debugging#culling-debug-view) to inspect the calculated culling box for sprite text displays.

The culling box is an axis-aligned box, defined by a `width` and `height`: It spans horizontally `width/2` from the entity position, and vertically from the entity's `y` to `y + height`. The Minecraft client enlarges it by `0.5` blocks in all directions, but we do not rely on this detail.

If the `width` or `height` is `0`, no culling optimization applies: Clients then process the display entity every frame while it is within their view range.

We also give sprite displays with an empty text a minimal culling box, so that clients can skip processing them while they are outside their view.

The culling box cannot always be defined. Examples:
- If the text can rotate around the horizontal axis (`billboard` mode `horizontal` or `center`), since the culling box is defined to always start at the height of the entity, no culling box can be defined that always contains the rendered text.
- API `SpriteText`: If the size of the text is unknown, e.g. for text of other fonts that was added without a known advance.
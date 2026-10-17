The Sprites plugin uses Minecraft [text display](https://minecraft.wiki/w/Display#Text_Displays) entities to render sprites in-game. This page describes how those text displays are set up and how they render their text.

Note: The sprites can also be shown in other places in which text can be rendered, such as in chat or on signs. But large sprites will overlay text content in the rows above.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/76a34197-b79d-4c6b-b072-0568981d579b" />

## Sprite Positioning

### Font Pixels vs World Coordinates

Sometimes, for precise positioning of sprites, it can be useful to convert between font pixels and world coordinates. The conversion factor depends on where the glyph is rendered:
- Text display: `1/40 * scale`
- Sign: `1/64 * 2/3 = 1/96`
- Hanging sign: `1/64 * 0.9`

I.e. for a text display at scale `1`, `40` font pixels equal the width of one block.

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

Text in Minecraft is not necessarily monospaced. I.e. the character `I` takes less horizontal space than the character `H`.

Although each glyph has an equally sized cell in the font texture, Minecraft determines the actual width of a glyph based on the last right-most column of pixels that contains any alpha value above `0` and then adds `1px` of additional spacing, even if there is no next character in the text.

For fonts this is usually intended (unless the font is supposed to be monospaced). But for our sprites and sprite animations this causes tree problems:
1. In order to place sprites right next to each other, we have to move the cursor back by this `1px` gap. For this purpose, each generated spritesheet font includes a backspace `~` character with an advance of `-1px` that can be inserted between sprites to negate this horizontal gap between them.
2. Text displays center their text. If you play a sprite animation and the sprites have transparent pixels, Minecraft may determine different widths for the different animation frames and the animation will appear to horizontally wiggle around.  
   To fix this, either always add some slightly non-transparent pixel in the right column of all your sprites, or let the Sprites plugin automatically do this for you during the resource pack generation: Controlled by the `monospaced` property inside the spritesheet configuration (default: `true`).
3. The text centering seems to be off for text displays, i.e. the rendered glyph is not actually perfectly centered at the text display location.  
   TODO Maybe a bug: Report to Mojang. Automatically compensate for this in the Sprites plugin (but: doubles the required network bandwidth)?  
   Example: The text rendered by text display at the origin with a single glyph of `8px` + the `1px` additional spacing is translated by `1 - (8+1)/2`, which results in a visual rendering of the 8 glyph pixels in the pixel range `-3.5 .. +4.5`, i.e. shifted `0.5px` to the right.  
   Adding our [Backspace Character](https://github.com/blablubbabc/Sprites/wiki/Spritesheet-Fonts#backspace-character-) after the sprite to negate the `1px` advance even results in a `1px` shift: Translation of `1 - 8/2` results in a visual range `-3 .. +5`.  
   One workaround is to add an additional `1px` of spacing in addition to Minecraft's default spacing: `1 - (8+2)/2` results in the expected visual range of `-4 .. 4`.

## Text Alignment

Text displays always center their text block, which is as wide as the widest line, at their location. The `alignment` (`center`, `left`, or `right`) determines how the individual lines are placed inside this text block. This is only relevant for multi-line text: For a single line, the text block is always as wide as this single line.

Sprite displays always left align their text: This ensures that all lines start at the same position, making it easier to keep rows of tiles aligned, even if some rows differ in width.

## Culling

<img height="300" alt="image" src="https://github.com/user-attachments/assets/5f5141d9-558a-4f87-b534-46e3f1d804ce" />

To optimize the client-side rendering performance, the Sprites plugin tries to automatically calculate a culling box for spawned sprite text displays: Clients skip rendering display entities when their culling box is outside their view. The culling box must cover the whole text, taking into account the font (glyph sizes, ascents, etc.), the text display's `billboard` mode, text alignment, and how the text is rendered relative to the display entity's location.

You can use the [culling debug view](https://github.com/blablubbabc/Sprites/wiki/Debugging#culling-debug-view) to inspect the calculated culling box for sprite text displays.

The culling box is an axis-aligned box, defined by a `width` and `height`: It spans horizontally `width/2` from the entity position, and vertically from the entity's `y` to `y + height`. The Minecraft client enlarges it by `0.5` blocks in all directions, but we do not rely on this detail.

If the `width` or `height` is `0`, no culling optimization applies: Clients then process the display entity every frame while it is within their view range.



The culling box cannot always be defined. Examples:
- If the text can rotate around the horizontal axis (`billboard` mode `horizontal` or `center`), since the culling box is defined to always start at the height of the entity, no culling box can be defined that always contains the rendered text.
- API `SpriteText`: If the size of the text is unknown, e.g. for text of other fonts that was added without a known advance.
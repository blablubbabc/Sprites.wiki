## Approach

We want to display and animate images in Minecraft.

Using one scaled text display per pixel allows for arbitrary dynamic images to be rendered, but results in lag when we spawn too many text display entities or render to many text glyphs at once.

Instead, at least for predefined images, we can represent the frames of a sprite animation as glyphs of a custom font (requires a custom resource pack) and then play sprite animations of up to 256x256 pixels per frame quite efficiently using a single text display entity and changing its text over time.

Note: The generated sprites can also be shown in other places in which text can be rendered, such as in chat or on signs. But large sprites will overlay text content in the rows above.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/76a34197-b79d-4c6b-b072-0568981d579b" />

## About Minecraft Fonts

This information is based on MC 1.21.4.

See the [Minecraft Wiki](https://minecraft.wiki/w/Font#Providers). For us relevant:
- `bitmap` provider for the sprite images.
  - `file`: The `.png` font texture file, i.e. the spritesheet image file.
  - `chars`: The characters associated with each glyph / sprite, grouped into strings of characters corresponding to the rows of images in the texture file.
  - The font texture is divided evenly according to the number of strings in the list, and the length of the longest string in that list.
  - Glpyhs can be up to 256x256 pixel large.
  - White glyphs can be colored in-game via text colors.
  - Pixels can be transparent.
  - `height`: The sprite's height.
  - `ascent`: Minecraft's default font is `8px` high and has an ascent of `7px`, i.e. a descender of `1px` below the baseline.  
    Additionally, text displays have a `1px` gap between their y position and the bottom of the `1px` descender.  
    In order to simplify the spawning of sprites in the world, we apply an ascent of `height - 2` to make the sprites bottom always equal to the text display's y location.
- `space` provider for additional positioning control, e.g. to shift a glyph forward or backward by a few pixels to make it align with other glyphs.
- A character uses only the first glyph provider that has a definition for it. I.e. if the same character is defined in both the `bitmap` and the `space` provider, the latter will have no effect. Consequently, if we want to use `space` for certain things inside the same font in which the sprite bitmaps are defined, we have to reserve a dedicated character range for it.

### Sprite Positioning

#### Font Pixels vs World Coordinates

Sometimes, for precise positioning of sprites, it can be useful to convert between font pixels and world coordinates. The conversion factor depends on where the glyph is rendered:
- Text display: `1/40 * scale`
- Sign: `1/64 * 2/3 = 1/96`
- Hanging sign: `1/64 * 0.9`

I.e. for a text display at scale `1`, `40` font pixels equal the width of one block.

#### Vertical Positioning

As outlined above, we apply an `ascent` of `height - 2` to make the sprite's bottom match the text display's bottom location (y coordinate).

Multi-line text has additional vertical spacing between lines:
- Text display lines: Line height of `10px`.
- Chat lines: Line height of `9px`.
- Sign lines:  Line height of `10px`.
- Hanging sign lines: Line height of `9px`.

Example: On a text display with multiple lines, sprites with a height of `8px` have a gap of `2px` between them, regardless of the applied `ascent` since the ascent is applied to the glyphs of both lines.

To perfectly align sprites vertically next to each other, you can either use two text display entities and position them according with an offset that matches the height of your sprite, or you only use sprites with a height multiple of `10px`.

Sign example: `8px` vs `10px` glyphs

<img height="300" alt="image" src="https://github.com/user-attachments/assets/6df6f6af-b020-40c0-82f3-4724d0861a9e" />

#### Horizontal Positioning

Text in Minecraft is not necessarily monospaced. I.e. the character `I` takes less horizontal space than the character `H`.

Although each glyph has an equally sized cell in the font texture, Minecraft determines the actual width of a glyph based on the last right-most column of pixels that contains any alpha value above `0` and then adds `1px` of additional spacing, even if there is no next character in the text.

For fonts this is usually intended (unless the font is supposed to be monospaced). But for our sprites and sprite animations this causes two problems:
1. In order to place sprites right next to each other, we have to move the cursor back by this `1px` gap. For this purpose, each generated spritesheet font includes a backspace `~` character with an advance of `-1px` that can be inserted between sprites to negate this horizontal gap between them.
2. Text displays center their text. If you play a sprite animation and the sprites have transparent pixels, Minecraft may determine different widths for the different animation frames and the animation will appear to horizontally wiggle around.  
   To fix this, either always add some slightly non-transparent pixel in the right column of all your sprites, or let the Sprites plugin automatically do this for you during the resource pack generation: Controlled by the `monospaced` property inside the spritesheet configuration (default: `true`).

Note: The text centering in Minecraft is a bit inconsistent and seems to be off by `1px` for text displays.

Example: A text display at the origin with a single glyph of `8px` + the `1px` additional advance is translated by `1 - 9/2`, which results in a visual rendering of the 8 glyph pixels in the pixel range `-3.5 .. +4.5`, i.e. shifted `1px` to the right. TODO Maybe a bug: Report to Mojang. Automatically compensate for this in the Sprites plugin?

### Glyph Rendering Performance

The Minecraft client has to render each glyph as one quad. The more text is being rendered, the more quads the GPU has to render.

If you want to render a larger image by placing small sprites side by side, it can make sense to instead combine these small sprites into fewer larger sprites up-front and then render those instead.

The disadvantage: You either lose flexibility of how you can combine the smaller sprites, or you add both variants (small sprites and combined larger sprites) to the resource pack, increasing its size and the client's VRAM usage.

## Spritesheet Fonts

Each spritesheet has its own font, so all spritesheets can use the same characters.

Texts are sent to the clients in [Java's "modified UTF-8"](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/io/DataInput.html#modified-utf-8) encoding, i.e. the characters in the range `U+0000` to `U+FFFF` use UTF-8's 1-byte, 2-byte and 3-byte formats. In order to minimize the network bandwidth required to send sprite text updates, we assign characters from the ranges with the shortest encoding first: 93 characters of one byte, 1113 characters of two bytes, and then the 6400 characters of the private use area with three bytes.

| Sprites | Characters | Bytes |
| --- | --- | --- |
| - |  Omitted: `U+0000` to `U+001F`: Control characters. | 1 |
| - |  Omitted: `U+0020`: Space (has special line wrapping handling) | 1 |
| 0 to 92 (93) | `U+0021` (`!`) to `U+007D` (`}`) (93): Printable ASCII .| 1 |
| - |  Omitted: `U+007E` (`~`): Reserved for the backspace character (see below). | 1 |
| - |  Omitted: `U+007F`: Control character. | 1 |

| - |  Omitted: U+0080 to U+009F: Control characters. | 2 |
| - |  Omitted: U+00A0 to U+00BF: Reserved for the SpaceFont (see below). | 2 |

| 93 to 1205 (1113) |  Omitted: U+0080 to U+009F (control characters).<br>`U+00C0` to `U+02FF` (576)<br>`U+0370` to `U+0482` (275)<br>`U+048A` to `U+058F` (262) | 2 |
| 93 to 1205 (1113) |  Omitted: U+0080 to U+009F (control characters).<br>`U+00C0` to `U+02FF` (576)<br>`U+0370` to `U+0482` (275)<br>`U+048A` to `U+058F` (262) | 2 |
| 93 to 1205 (1113) |  Omitted: U+0080 to U+009F (control characters).<br>`U+00C0` to `U+02FF` (576)<br>`U+0370` to `U+0482` (275)<br>`U+048A` to `U+058F` (262) | 2 |
| 1206 to 7605 (6400) | The private use area: `U+E000` to `U+F8FF` (6400) | 3 |

* The backspace is `~` (1 byte). The space characters use U+00A1 to U+00BA, without `§` and the soft hyphen (2 bytes).
* Skipped: control characters, the space (text displays wrap lines at spaces), `§` (legacy formatting codes), combining marks, scripts that are written from right to left (clients with such languages reorder and shape them), the surrogates and characters above U+FFFF (6 bytes in modified UTF-8).
* So a spritesheet has at most 7606 sprites. Sprites that are used often should have low indices.


### Backspace Character `~`



## Space Font

Similar to the [Backspace Character](#backspace-character-), it can sometimes be useful to shift the rendered sprites horizontally in a string of text by more than a single pixel. For this purpose, the Sprites plugin includes a small range of invisible characters that advance the text by powers of two, in both directions.

This uses the reserved 2-byte character range from `U+00A0` to `U+00BF` (32), with a few exclusions, giving us a total of `29` available characters, of which we currently use `24`:
| Characters | Advances | Description |
| --- | --- | --- |
| `U+00A0` |  | Omitted: Non-breaking space (special line wrapping behavior). |
| `U+00A1` to `U+00A6` (6) | `1, 2, 4, ..., 32` | |
| `U+00A7` ('§') |  | Omitted: Minecraft formatting character. |
| `U+00A8` to `U+00AC` (5) | `64, 128, ..., 1024` | |
| `U+00AD` |  | Omitted: Soft hyphen (special line wrapping behavior). |
| `U+00AE` | `2048` | |
| `U+00AF` to `U+00BA` (12) | `-1, -2, -4, ..., -2048` | |
| `U+00BB` to `U+00BF` (5) | | Unused. Reserved for future use. |

These characters are available both:
- As a standalone font `sprites:internal/space`
- Embedded in each generated spritesheet font: Only uses a few characters, so this is not much overhead, and allows shifting sprites without having to switch the font, which has its own overhead.


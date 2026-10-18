## Approach

We want to display and animate images in Minecraft.

Using one scaled text display per pixel allows for arbitrary dynamic images to be rendered, but results in lag when we spawn too many text display entities or render to many text glyphs at once.

Instead, at least for predefined images, we can represent the frames of a sprite animation as glyphs of a custom font (requires a custom resource pack) and then play sprite animations of up to 256x256 pixels per frame quite efficiently using a single text display entity and changing its text over time.

Note: The sprites can also be shown in other places in which text can be rendered, such as in chat or on signs. But large sprites will overlay text content in the rows above.

<img height="300" alt="image" src="https://github.com/user-attachments/assets/76a34197-b79d-4c6b-b072-0568981d579b" />

## About Minecraft Fonts

This information is based on MC 1.21.4.

See the [Minecraft Wiki](https://minecraft.wiki/w/Font#Providers). For us relevant:
- `bitmap` provider for the sprite images.
  - `file`: The `.png` font texture file, i.e. the spritesheet image file.
  - `chars`: The characters associated with each glyph / sprite, grouped into strings of characters corresponding to the rows of images in the texture file.
  - The font texture is divided evenly according to the number of strings in the list, and the length of the longest string in that list.
  - Glyphs can be up to 256x256 pixel large.
  - The glyph pixel colors are multiplied with the text color: White glyphs take on the text color, but other pixels are tinted accordingly as well.
  - Pixels can be transparent.
  - `height`: The sprite's rendered height. If this does not equal the cell height in the texture file, the rendered glyph is scaled in both directions: See [Glyph Scaling](#glyph-scaling).
  - `ascent`: Minecraft's default font is `8px` high and has an ascent of `7px`, i.e. a descender of `1px` below the baseline.  
    Additionally, text displays have a `1px` gap between their y position and the bottom of the `1px` descender.  
    In order to simplify the spawning of sprites in the world, we apply an ascent of `height - 2` to make the sprites bottom always equal to the text display's y location.
- `space` provider for additional positioning control, e.g. to shift a glyph forward or backward by a few pixels to make it align with other glyphs.
- A character uses only the first glyph provider that has a definition for it. I.e. if the same character is defined in both the `bitmap` and the `space` provider, the latter will have no effect. Consequently, if we want to use `space` for certain things inside the same font in which the sprite bitmaps are defined, we have to reserve a dedicated character range for it.

## Glyph Width

Text in Minecraft is not necessarily monospaced. I.e. the narrow character `I` takes less horizontal space than the wide character `H`.

Although each glyph has an equally sized cell in the font texture, Minecraft determines the actual width of a glyph (its "advance") based on the last right-most column of pixels that contains an alpha value above `0` and then adds `1px` of additional spacing, even if there is no next character in the text.

For fonts this is usually intended (unless the font is supposed to be monospaced). But for our sprites and sprite animations this causes three problems:
1. In order to place sprites right next to each other, we have to move the cursor back by this `1px` gap. For this purpose, each generated spritesheet font includes a backspace `~` character with an advance of `-1px` that can be inserted between sprites to negate this horizontal gap between them.
2. Text displays center their text. If you play a sprite animation and the sprites have transparent pixels, Minecraft may determine different widths for the different animation frames and the animation will appear to horizontally wiggle around.  
   To fix this, either always add some slightly non-transparent pixel in the right column of all your sprites, or let the Sprites plugin automatically do this for you during the resource pack generation: Controlled by the `monospaced` property inside the spritesheet configuration (see [Spritesheets: Data Format](https://github.com/blablubbabc/Sprites/wiki/Spritesheets#data-format)).
3. The text centering seems to be off for text displays, i.e. the rendered glyph is not actually perfectly centered at the text display location. See [Horizontal Positioning](https://github.com/blablubbabc/Sprites/wiki/Sprite-Display#horizontal-positioning)

## Glyph Scaling

The `height` of a `bitmap` provider is the rendered height of its glyphs, in in-game font pixels. If it does not match the cell height of the font texture, Minecraft scales the glyphs by `height / cell_height` on both axes.

This also scales the width, i.e. the advance, that Minecraft derives from the pixels of each glyph: `advance = round(actual_width * height / cell_height) + 1`.

Example use case: The lines of multi-line text displays are `10` pixels apart (see [Sprite-Display: Vertical Positioning](https://github.com/blablubbabc/Sprites/wiki/Sprite-Display#vertical-positioning)). One way to make `8px` high sprite images line up seamlessly is to render them with a height of `10` font pixels. Scaling the text display entity instead would scale the line spacing as well.

## Glyph Rendering Performance

The Minecraft client has to render each glyph as one quad. The more text is being rendered, the more quads the GPU has to render.

If you want to render a larger image by placing small sprites side by side, it can make sense to instead combine these small sprites into fewer larger sprites up-front and then render those instead.

The disadvantage: You either lose flexibility of how you can combine the smaller sprites, or you add both variants (small sprites and combined larger sprites) to the resource pack, increasing its size and the client's VRAM usage.

## Spritesheet Fonts

Each spritesheet has its own font, so all spritesheets can use the same characters.

Texts are sent to the clients in [Java's "modified UTF-8"](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/io/DataInput.html#modified-utf-8) encoding, i.e. the characters in the range `U+0000` to `U+FFFF` use UTF-8's 1-byte, 2-byte and 3-byte formats. In order to minimize the network bandwidth required to send sprite text updates, we assign characters from the ranges with the shortest encoding first: `93` characters of one byte, `1113` characters of two bytes, and then the `6400` characters of the private use area with three bytes.

| Characters | Bytes | Sprites | Description |
| --- | --- | --- | --- |
| `U+0000` | 2 (modified UTF-8) | | Omitted: Control character. |
| `U+0001` to `U+001F` | 1 | | Omitted: Control characters. |
| `U+0020` | 1 | | Omitted: Space (may affect line wrapping). |
| `U+0021` to `U+007D` (93) | 1 | 0 to 92 | Printable ASCII from `!` to `}`. |
| `U+007E` (`~`) | 1 | | Omitted: Reserved for the backspace character (see below). |
| `U+007F` | 1 | | Omitted: Control character. |
| `U+0080` to `U+009F` | 2 | | Omitted: Control characters. |
| `U+00A0` to `U+00BF` | 2 | | Omitted: Reserved for the SpaceFont (see below). |
| `U+00C0` to `U+02FF` (576) | 2 | 93 to 668 | |
| `U+0300` to `U+036F` | 2 | | Omitted: Combining diacritical marks. |
| `U+0370` to `U+0482` (275) | 2 | 669 to 943  | |
| `U+0483` to `U+0489` | 2 | | Omitted: Combining marks of Cyrillic. |
| `U+048A` to `U+058F` (262) | 2 | 944 to 1205 | |
| `U+0590` to `U+07FF` | 2 | | Omitted: Right-to-left scripts (may affect rendering). |
| `U+0800` to `U+D7FF` | 3 | | Omitted: Other 3-byte characters. Not used currently. |
| `U+D800` to `U+DFFF` | 3 | |  Omitted: Surrogates (not valid on their own). |
| `U+E000` to `U+F8FF` (6400) | 3 | 1206 to 7605 | The private use area. |
| `U+F900` to `U+FFFF` | 3 | - | Omitted: May contain usable ranges, but unused for now. |
| Above `U+FFFF` | 6 (modified UTF-8) | | Omitted: Supplementary characters encoded as surrogate pairs. |

So in total, a spritesheet can currently have at most `7606` sprites. Sprites that are used often should have low indices.

## Backspace Character `~`

As mentioned in [Horizontal Positioning](#horizontal-positioning), Minecraft adds 1 pixel of spacing to the end of each glyph. To be able to place sprites right next to each other in a text, one has to move the cursor back by this one pixel before the next sprite.

Since this is quite a common operation when trying to render a large sequence of sprites as one row of text, each spritesheet font automatically assigns the 1-byte encoded `~` character an advance of `-1px`, which results in a more compact text encoding compared to having to switch the font every other character.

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


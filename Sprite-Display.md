The Sprites plugin uses Minecraft [text display](https://minecraft.wiki/w/Display#Text_Displays) entities to render sprites. This page documents some of the aspects of how those text displays are set up.

## Text Alignment

Text displays always center their text block, which is as wide as the widest line, at their location. The `alignment` (`center`, `left`, or `right`) determines how the individual lines are placed inside this text block. This is only relevant for multi-line text: For a single line, the text block is always as wide as this single line.

Sprite displays always left align their text: This ensures that all lines start at the same position, making it easier to keep rows of tiles aligned, even if some rows differ in width.

## Culling

<img height="300" alt="image" src="https://github.com/user-attachments/assets/5f5141d9-558a-4f87-b534-46e3f1d804ce" />

To optimize the client-side rendering performance, the Sprites plugin tries to automatically calculate a culling box for spawned sprite text displays: Clients skip rendering display entities when their culling box is outside their view. The culling box must cover the whole text, taking into account the font (glyph sizes, ascents, etc.), the text display's `billboard` mode, text alignment, and how the text is rendered relative to the display entity's location.

You can use the [culling debug view](https://github.com/blablubbabc/Sprites/wiki/Debugging#culling-debug-view) to inspect the calculated culling box for sprite text displays.

The culling box is an axis-aligned box, defined by a `width` and `height`: It spans horizontally `width/2` from the entity position, and vertically from the entity's `y` to `y + height`. If set to `0`, no culling optimization applies.

The culling box cannot always be defined. Example: If the text can rotate around the horizontal axis (`billboard` mode `horizontal` or `center`), since the culling box is defined to always start at the height of the entity, no culling box can be defined that always contains the rendered text.
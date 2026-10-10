The plugin includes a few features that might be helpful when debugging sprite rendering issues in-game.

**Permission:** These features require the permission `sprites.debug` (default: op).

## Debug Spritesheets

<img height="300" alt="image" src="https://github.com/user-attachments/assets/408b0240-a15e-4565-a8fb-b1c1dd033598" />

The plugin includes spritesheets for checking the size and placement of sprites:
- `debug/box-8`
- `debug/box-9`
- `debug/box-10`
- `debug/box-16`

Each contains one square box of the given height, with a white border and a gray checkerboard of 1 pixel squares.

Each box is also available with different ascent variants (the vertical position of the glyph): `debug/box-<height>/ascent-<ascent>`, with ascents from `<height> - 3` to `<height>`. Normal spritesheets use an ascent of `<height> - 2`, which places sprites exactly on the location of their display.

Example: `/sprites spawn debug/box-10/ascent-7`

Other debug spritesheets:
- `debug/box-40`: One block wide when rendered in a text display
- `debug/box-96`: One block wide when rendered on a sign.

These spritesheets are automatically generated in the plugin folder when missing.

## Deletion Item

`/sprites giveDeleteItem` gives you a stick that deletes a targeted text display in front of you whenever you left or right click.

Using the command or the item requires the permission `sprites.debug` (default: `op`).

## Glyph Debug View

<img height="300" alt="image" src="https://github.com/user-attachments/assets/e20c36a1-0f5c-438b-9ee5-b040f586640a" />

`/sprites debug glyphs` toggles a debug view that shows you an outline for each rendered glyph.

This view is implemented via custom text shaders in an additional resource pack that is dynamically added and removed when you toggle this debug mode. This requires the integrated resource pack server (see `resource-pack.server` in the config).

While active, this can conflict with the text shaders (`rendertype_text_see_through` and `rendertype_text`) of other resource packs.

## Culling Debug View

<img height="300" alt="image" src="https://github.com/user-attachments/assets/5f5141d9-558a-4f87-b534-46e3f1d804ce" />

`/sprites debug culling` toggles a debug view of the culling box of the sprite display that you look at.

To optimize the client-side rendering performance, the Sprites plugin tries to automatically calculate a culling box for spawned sprite text displays: Clients skip rendering display entities when their culling box is outside their view. Consequently, the culling box must cover the whole text, taking into account the font (glyph sizes, ascents, etc.) and the text display's `billboard` mode.

This debug mode checks for a targeted sprite text display based on the estimated text box and then visualizes it and its culling box:
- Yellow lines: The text block, calculated based on the sprite font and the orientation towards the player.
- Green lines: The culling box.
- Red lines: The culling box does not contain the text, so the sprite might disappear too early.

The action bar shows the sizes of the culling box and the text.

The culling box is an axis-aligned box, defined by a `width` and `height`: It spans horizontally `width/2` from the entity position, and vertically from the entity's `y` to `y + height`. If set to `0`, no culling optimization applies.

The culling box cannot always be defined. Example: If the text can rotate around the horizontal axis (`billboard` mode `horizontal` or `center`), since the culling box is defined to always start at the height of the entity, no culling box can be defined that always contains the rendered text.

This debug view is only available for sprite text displays, not for arbitrary text displays, because it relies on knowledge and assumptions about the text font that is generally not available on the server side for arbitrary text displays.

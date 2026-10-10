The plugin includes a few features that might be helpful when debugging sprite rendering issues in-game.

**Permission:** These features require the permission `sprites.debug` (default: op).

## Glyph Debug View

`/sprites debug glyphs` toggles a debug view that shows you an outline for each rendered glyph.

This view is implemented via custom text shaders in an additional resource pack that is dynamically added and removed when you toggle this debug mode. This requires the integrated resource pack server (see `resource-pack.server` in the config).

While active, this can conflict with the text shaders (`rendertype_text_see_through` and `rendertype_text`) of other resource packs.

## Culling Debug View

`/sprites debug culling` toggles a debug view of the culling box of the sprite display that you look at.

Clients skip rendering a display while its culling box is outside their view, so the box needs to cover the whole text.

- Green lines: The culling box.
- Red lines: The culling box does not contain the text, so the sprite might disappear too early.
- Yellow lines: The text block.

The action bar shows the sizes of the culling box and the text. Displays without culling box are never culled (affects client-side render performance).

## Debug Spritesheets

The plugin includes spritesheets for checking the size and placement of sprites: `debug-box-8`, `debug-box-9`, `debug-box-10` and `debug-box-16`. Each contains one square box of the given height, with a white border and a gray checkerboard of 1 pixel squares.

Each box is also available with different ascents (the vertical position of the glyph): `debug-box-<height>/ascent-<ascent>`, with ascents from `<height> - 3` to `<height>`. Regular spritesheets use an ascent of `<height> - 2`, which places sprites exactly on the location of their display.

Example: `/sprites spawn debug-box-10/ascent-7`

Other debug spritesheets:
- `debug-box-40`: One block wide when rendered in a text display
- `debug-box-96`: One block wide when rendered on a sign.


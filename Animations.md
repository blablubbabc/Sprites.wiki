During startup, the plugin loads animation clips from the `animations` plugin folder and registers them so you can use them via [commands](https://github.com/blablubbabc/Sprites/wiki#commands) or the spawner item.

Each animation clip is a `.yml` file.

Each animation clip is identified by a namespaced key, which is derived from its path inside the `animations` folder, e.g. `animations/example/explosion.yml` becomes `sprites:example/explosion`.

An animation clip plays a sequence of frames, each showing one sprite for a certain duration.

## Data Format

- `spritesheet`: Optional: The default spritesheet of the frames, in the format `<namespace>:<spritesheet>`, e.g. `sprites:example/explosion-1-d_128`.
- `duration`: Optional: The total duration of the animation, in seconds (default: `1.0`). Divided evenly among the frames. If specified, the frames cannot specify their own durations.
- `looping`: Optional: Whether the animation restarts after its last frame (default: `false`).
- Default sprite display render settings that apply to all frames (see the available frame render settings below).
- `frames`: Optional: The list of frames, see below. If omitted, the animation plays all sprites of `spritesheet` in order.

### Frames

A frame is either just a sprite index of the default `spritesheet` (`0` for the first sprite), or a section with the following settings:
- `sprite`: The sprite: Either an index of the default `spritesheet`, or a sprite of any spritesheet in the format `<namespace>:<spritesheet>:<index>`.
- `duration`: Optional: The duration of the frame, in seconds. Only valid if the animation does not specify its total `duration`. Frames without a duration use their evenly assigned portion of the total duration.

Optional render settings of the sprite display:
- `billboard`: How the sprite rotates towards the viewer: `fixed`, `vertical` (default), `horizontal` or `center`.
- `brightness`: The light level of the sprite, with `block` and `sky` light from `0` to `15`. Default: Uses the light at the sprite's location.
- `color`: A color that the sprite's pixels are multiplied with, as ARGB integer, e.g. `0xFFFF0000` for red. Default: Renders the sprite's original colors.
- `background_color`: The background color of the text display, as ARGB integer. Default: Uses Minecraft's default text display background.
- `transformation`: The transformation of the text display, with all of `translation` (`[x, y, z]`), `left_rotation` (quaternion `[x, y, z, w]`), `scale` (`[x, y, z]`) and `right_rotation` (quaternion `[x, y, z, w]`).

When an animation starts, all sprite display render settings are reset to their built-in default values. Settings that a frame does not specify use the default value defined at the top level of the animation file. Settings that are neither defined for the frame nor at the top level of the animation keep the value of the previous frame, so it is enough to specify a setting on the frame where it changes.

### Example

```yaml
spritesheet: "sprites:example/explosion-1-d_128"
looping: true
billboard: fixed
transformation:
  translation: [0.0, 0.5, 0.0]
  left_rotation: [0.0, 0.0, 0.0, 1.0]
  scale: [2.0, 2.0, 2.0]
  right_rotation: [0.0, 0.0, 0.0, 1.0]
frames:
- 0
- sprite: 1
  duration: 0.1
- sprite: 2
  color: 0xFFFF8080
- sprite: "sprites:example/explosion-1-d_64:3"
```

## Default Animations

- `sprites:example/explosion-1-d_128`
---
title: 3D animations
sidebar_label: 3D animations
sidebar_position: 4.5
description: "3D in AniMathIO 2.5.0: the math-3d plugin, glTF models, manim ThreeDScene import and the render bridge."
---

# 3D animations

AniMathIO 2.5.0 brought 3D to the timeline. There is no native 3D renderer inside AniMathIO: a 3D
scene is a **raster-source plugin** clip that renders its own pixels — z-buffered triangles drawn
by software inside the plugin sandbox. Because the frame is a pure function of the parameters and
the time, CPU preview, GPU preview and export all show the same pixels, and the project stores only
the clip and its parameters, never the frames.

There are three ways to get 3D content, plus a companion tool for full renders:

- The bundled **math-3d** plugin draws solids, parametric surfaces, axes and vectors with a
  keyframeable orbit camera.
- Example **glTF plugins** show a 3D model file (`.glb`) on the timeline.
- The manim importer maps a **`ThreeDScene`** script onto math-3d clips.
- The **animathio-bridge** MCP server renders Blender and manim outside the editor and imports the
  frames as ordinary media.

## The math-3d plugin

`org.animathio.math-3d` ships with every installer as the ninth bundled plugin. By default one clip
holds one object: `sphere`, `cube`, `torus`, `cylinder`, `cone`, `parametric` or none, plus optional
3D axes with arrow tips and ticks — with opt-in tick number labels since 2.9.0 (`axis_labels`) —
and up to 16 vectors drawn as arrows from the origin. Several
objects can also share one clip's depth buffer through the `objects` list (new in 2.6.0,
below). Surfaces are lit and shaded (manim's default light position, two-sided, 2x2
supersampling by default), and the colouring can alternate `color`/`color2` per grid cell like
manim's checkerboard surfaces.

Coordinates follow manim's conventions: **z is up**, and the visible frame is 8 world units tall at
`zoom = 1`. The camera is an orbit camera with `phi` (polar angle, 0 looks straight down), `theta`
(azimuth), `zoom` and `spin` (degrees per second added to `theta`, the equivalent of manim's
ambient camera rotation), plus `focal_distance` for the perspective. All number, colour and bool
parameters are keyframeable in the inspector — so a keyframe on `zoom` or `vector_scale` animates,
and `spin` orbits on its own.

Each object can also rotate on its own axes (new in 2.11.0): `rotate_x`, `rotate_y` and `rotate_z`
take degrees, and an object rotates about its own centre — X, then Y, then Z — before it is placed at
its centre position. The axes and vectors keep the clip's unrotated frame, and lighting follows the
rotated geometry. In single-object mode the inspector shows them as **Rotate X/Y/Z**, and since 2.12.0 they
are also in the clip's **Quick edit** section, next to object, size and colour and ahead of the camera
angles. There the clip transform's 2D rotation reads **Clip rotation** (it turns the whole rendered clip),
so the three kinds stay apart: Clip rotation turns the frame, Rotate X/Y/Z turn the object, and camera
`phi`/`theta` orbit the scene. Degree fields show a `°` suffix.

For `object = parametric` you write the surface as three expressions in `u`, `v` and `t` (seconds):

```text
x_expr = u
y_expr = v
z_expr = 0.75 sin(2 sqrt(u^2 + v^2))
u_range = -2pi, 2pi
v_range = -2pi, 2pi
```

Expressions accept `+ - * / ^`, parentheses, implicit multiplication (`2u`, `0.5 sin(u)`), the
constants `pi` and `e`, and the functions `sin cos tan asin acos atan exp ln log sqrt abs floor`.
Names must be separated (`u*v`, not `uv`); ranges and vector components are expressions too. A
syntax error or a wrong component count turns the clip into an error clip that names the parameter.
The `quality` setting trades speed for antialiasing (`draft`, `standard`, `high`), and cost scales
with the canvas and the surface `resolution`.

The full parameter table and the sandbox internals are in the
[math-3d section of the plugin docs](https://github.com/AniMathIO/AniMathIO/blob/main/docs/plugins.md#first-party-3d-pluginsmath-3d).

### Several objects in one clip (new in 2.6.0)

The `objects` parameter holds a JSON list of objects instead of one. Each entry takes the
per-object parameters (`object`, `size`, `height`, `tube_radius`, `center_x`, `center_y`,
`center_z`, `rotate_x`, `rotate_y`, `rotate_z`, `color`, `color2`, `checkerboard`, `opacity`,
`resolution`, `mesh`, and for `parametric` the three expressions and their ranges) with the same
defaults as the flat
parameters, so an entry only restates what it changes. Numbers accept expressions of `t`
(seconds), so `"center_z": "2 sin(t)"` moves without keyframes. A clip holds at most 16 objects
and 64 KiB of `objects` JSON. The clip keeps its one camera, its axes and its vectors, and all
listed entries are depth-tested together, so nearer surfaces hide farther ones however the list
orders them — put objects that must occlude each other in one clip.

A sphere inside a torus in one clip:

```json
[
  { "object": "sphere", "size": 0.8, "color": [250, 120, 80, 255] },
  { "object": "torus", "size": 1.5, "tube_radius": 0.5, "center_z": "0.5 sin(t)" }
]
```

While the list holds an entry, the inspector hides the single-object fields; clearing the list
brings them back. Per-object fields have no keyframes of their own. Animate them through `t`
expressions, or write one of the controls `k1` to `k4` (new in 2.14.0) where the moving number goes
and keyframe that control: `"center_x": "k1"` slides one object. The same works in the parametric
expressions, ranges and vectors.

Translucent objects (`opacity` below 1, or a colour with alpha) are drawn after the opaque ones, from
back to front, so everything behind them shows through (since 2.14.0).

## Your first 3D scene

In the editor:

1. Open the Library's **Elements** tab and find the **math-3d** card under the plugin cards.
2. Click it (or press Enter) to add a default sphere at the playhead, or drag the card onto the
   timeline at the drop point.
3. Select the clip and edit it in the **Inspector**: set `object`, sizes, colours, camera angles.
   Only the fields the chosen object uses are shown — for example `x_expr`/`y_expr`/`z_expr` appear
   for `parametric` only.
4. Keyframe what should move: every number, colour and bool field has a keyframe diamond in the
   inspector, so you can animate `zoom`, `vector_scale` or the camera angles. A non-zero `spin`
   orbits the camera without any keyframes.

The same scene as a manim script, which the importer turns into the same kind of clip:

```python
from manim import *

class Ripple(ThreeDScene):
    def construct(self):
        self.set_camera_orientation(phi=70 * DEGREES, theta=-60 * DEGREES)
        surface = Surface(
            lambda u, v: (u, v, 0.75 * sin(2 * sqrt(u * u + v * v))),
            u_range=[-2 * PI, 2 * PI],
            v_range=[-2 * PI, 2 * PI],
        )
        self.play(Create(surface))
        self.begin_ambient_camera_rotation(rate=0.1)
        self.wait(4)
```

```bash
animathio-cli import-manim ripple.py -o ripple.amio
animathio-cli export ripple.amio --output ripple.mp4
```

The surface becomes `x_expr = u`, `y_expr = v`, `z_expr = 0.75 sin(2 sqrt(u ^ 2 + v ^ 2))` with
`u_range = -2pi, 2pi`, and `rate=0.1` becomes `spin` in degrees per second. MCP clients use the
`import.manim` tool instead of the CLI; there is no dedicated math-3d subcommand — scripted clips
are added through the generic clip commands ([CLI](./cli), [MCP](./mcp)).

## glTF models

Plugin ABI 1.5.0 adds the opt-in **`asset-read`** capability: a raster source that declares it may
read the project assets its parameters point at, scoped to the clip's own call and bounded
(64 MiB per asset, 16 reads and 128 MiB per call, with a fuel cost per byte). Models are read from
the project's assets, so they survive save/load like any other media.

Two example plugins in the repository use it — **they are not shipped with the installers**; you
build them from the [plugin examples](https://github.com/AniMathIO/AniMathIO/tree/main/plugins/examples)
([how to build an `.amplugin`](https://github.com/AniMathIO/AniMathIO/blob/main/docs/plugins.md#building-an-amplugin))
and install them like community plugins:

- **`import-gltf`** is an importer: drop a `.glb` (or a `.gltf` with its external buffers and
  images, which it packs into one self-contained `.glb`) and it registers the file as a project
  asset and adds one glTF viewer clip. A `.glb` cannot be added as plain media — import it through
  the importer.
- **`gltf-viewer`** draws the model: a depth-buffered, flat-shaded software rasterizer with 2x2
  supersampling, each primitive in its material's `baseColorFactor`, with a `yaw`/`pitch`/`spin`/
  `zoom` orbit camera and keyframeable angles.

The viewer is intentionally minimal: textures, vertex colours, skins, morph targets, animations,
sparse accessors and non-triangle primitives are skipped, alpha is treated as opaque, and models
are capped at 1,000,000 triangles. A model is re-parsed on every uncached frame, so large models
scrub slowly. Details: [reading project assets](https://github.com/AniMathIO/AniMathIO/blob/main/docs/plugins.md#reading-project-assets).

## Importing manim 3D scenes

A manim `ThreeDScene` imports like any scene — `self.add`, `self.play(Create(...))` and `self.wait`
set the timing, and every clip follows the same camera timeline. Since 2.7.0 the 3D mobjects that are
on screen together become **one math-3d clip with an `objects` list**, so they rasterize into one
shared depth buffer and occlude each other correctly — a sphere inside a torus shows through the hole
instead of blending in track order. A scene with a single 3D mobject, and every 2D scene, imports
exactly as before. What maps:

- `ThreeDAxes(x_range=[a, b, s], ...)` turns the axes and their ranges on.
- `Sphere`, `Cube` and `Torus` map to the matching objects with their sizes (`Torus`'s
  `minor_radius` defaults to a quarter of the major radius, as in manim).
- `Cylinder` and `Cone` map to the native `cylinder` and `cone` objects when aligned with the z axis;
  tilted directions become capped parametric shapes. A `Cone` sits with its apex at the construction
  origin, as in manim. `Prism(dimensions=[dx, dy, dz])` becomes a `cube` when the three dimensions
  match, otherwise a closed parametric box. `Dot3D(point, radius)` becomes a sphere at the point,
  `Line3D(start, end)` a tube between the two points, and `Arrow3D` imports as two entries — shaft and
  cone tip — counting as two slots toward the 16-object limit (new in 2.8.0).
- `Surface` becomes a parametric clip: the lambda body is translated mechanically (`**` becomes
  `^`, NumPy and `math` prefixes are stripped, `PI` becomes `pi`). A construct the expression
  language cannot express warns and skips that mobject.
- `move_to`/`shift` (including depth with `OUT`/`IN`) set the object centre; an *animated* shift
  keyframes the centre. `GrowFromCenter` approximates to an opacity fade.
- `set_camera_orientation(phi=..., theta=..., zoom=...)`, `begin_ambient_camera_rotation(rate=...)`
  and `stop_ambient_camera_rotation` are recorded as timed camera events at the point of the script
  where they are called, starting from manim's `ThreeDCamera` default (`phi = 0`, `theta = -90`).

The camera is **timed** (fixed in 2.5.1): camera calls no longer collapse to one scene-wide
snapshot, but become camera keyframes on every 3D clip. A `set_camera_orientation` call is an
instant change that applies from that moment on (stepped keyframes on `phi`, `theta` and `zoom`),
and `begin_ambient_camera_rotation` / `stop_ambient_camera_rotation` switch a smooth orbit on and
off at that moment (the `theta` keyframes interpolate linearly, so the camera keeps turning for as
long as the rotation is on). Each clip gets the camera state for its own time window, and rotation
is measured in scene time, so a clip that starts halfway through the scene joins the camera exactly
where the scene is at that point — two clips of one scene always orbit in phase. Long orbits are
split at `math-3d`'s ±720° `theta` limit and wrap seamlessly (an extreme spin rate warns once and
then clamps).

### Grouping (new in 2.7.0)

The importer partitions the mapped 3D mobjects (`ThreeDAxes`, `Sphere`, `Cube`, `Torus`, `Surface`,
`Cylinder`, `Cone`, `Prism`, `Dot3D`, `Line3D`, `Arrow3D` — new in 2.8.0)
into **connected groups of time overlap**: mobjects that are on screen at the same time share one
clip and its z-buffer, and ranges that touch without sharing a frame (`[0, 1)` and `[1, 2)`) stay
apart. A single candidate keeps the old flat per-mobject clip. A group past the 16-object list
limit splits into same-camera clips with one warning, and occlusion is then only correct within each
clip. Inside an entry, linear fades and appear/remove windows are exact, because the plugin clamps
every per-object number (including `opacity`) to its schema range on every frame. The first axes
mobject of a group configures the clip-level axes and ranges, so axes finally occlude correctly
behind solids; a fading or partial-span axes mobject (and a second axes set) keeps its own clip. A
mobject whose animation no entry expression can reach — an eased (`rate_func=smooth`) or stacked
fade, or an animated `move_to`/`shift` centre — keeps the old one-clip-per-mobject output and gets
one warning naming the mobject and the reason, but only when another groupable 3D mobject is on
screen at the same time: mobjects that share with nobody keep their own clips silently, exactly as a
scene with a single 3D mobject imports unchanged.

What does not map comes back as one clear warning naming the mobject or option: `ParametricFunction`,
camera roll (`gamma`), `focal_distance`, focus position and `move_camera`;
stroke arguments, colour method calls such as `set_color`, and `.rotate(...)` on 3D shapes are not
mapped. Since 2.14.0, shapes are filled the way Manim draws them, with its checkerboard colours,
`fill_color`, `fill_opacity` and `resolution`; the details are in the [plugin reference](./plugins).
Run the import and read the warnings list — it tells you exactly what to
add back by hand.

The start screen's **Import Manim**, `animathio-cli import-manim` ([CLI](./cli)) and the MCP
`import.manim` tool ([MCP](./mcp)) all use the same importer.

## Blender and manim renders: the bridge

`animathio-bridge` is a companion MCP server for AI agents that renders **outside** the editor:
it runs `blender -b` and `manim render --transparent`, then imports the PNG frames (or a movie
with alpha) into the open project through the control socket, so the agent can write a script,
render it, look at a frame and check the composed result without leaving the conversation.

The editor's sandbox never starts external programs, so the bridge is a separate program: it is
**not part of the installers or the Flatpak** and needs Blender and/or Manim Community Edition on
your machine. It runs the scripts it is given with your user's permissions — that is its purpose —
so point it only at scripts you trust, as you would run `blender` or `manim` yourself. Build and
register it from the repository; the tools, options, limits and security notes are in the
[bridge docs](https://github.com/AniMathIO/AniMathIO/blob/main/docs/bridge.md).

## Limits

The current list lives in
[issue #291](https://github.com/AniMathIO/AniMathIO/issues/291) under **3D (new in 2.5.0)**. In short:

- Imported manim 3D scenes: `ParametricFunction` and `move_camera` are not mapped yet
  (each comes back as a clear warning), and camera roll, `focal_distance`, stroke arguments and
  `.rotate(...)` on 3D shapes are skipped.
  The camera itself is timed since 2.5.1 (see above); `Cylinder`, `Cone`, `Prism`, `Dot3D`, `Line3D`
  and `Arrow3D` map since 2.8.0 (see above).
- An imported `Arrow3D` always uses a two-entry `objects` list (shaft + cone tip, since 2.8.0), so
  animated `center_*` keyframes do not apply to it and `.animate.shift`/`move_to` on an `Arrow3D`
  emits a warning.
- Separate clips still composite by track order, so an object on a higher track draws on top even
  when it is behind in 3D — put objects that must occlude each other in one clip, where the
  `objects` list depth-tests them together (new in 2.6.0); separate clips still share
  no depth with each other (#446).
- Where two translucent surfaces cut through each other, the colours near the cut can be off by one
  layer. Axis tick number labels are opt-in (`axis_labels`, new in 2.9.0) and off by default.
- Imported manim 3D scenes group on-screen 3D mobjects into one shared-depth clip (new in 2.7.0,
  see above); a split group still shares no depth across its clips, so occlusion across two clips of
  one group stays painter's-order (warned at import), and eased or stacked fades, animated centres
  and fading or partial-span axes keep their own clips with a warning.
- The glTF viewer is flat-shaded, skips textures, vertex colours, skins, morph targets and
  animations, treats alpha as opaque and caps models at 1,000,000 triangles; neither glTF example
  ships with the installers.
- The bridge is a separate program that needs Blender and/or Manim CE installed; Blender renders
  PNG frames only.

3D shipped with 2.5.0 — see the [release post](/blog/release-v2.5.0) for the rest of the release.

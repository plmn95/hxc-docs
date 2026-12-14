---
title: "Signal Chain"
description: "Understand module order, blending, and how the running chain composite becomes the final output."
---

Build a patch by combining images in `Chain`. Modules run from left to
right: generators draw new images, while `INSERT` and `FEEDBACK` process
what came before them. Each module's result becomes the input available to
the next one. `Output` shows the result at the end of the chain.

Module states are `LIVE`, `BYP`, and `MUTE`. `BYP` makes the module do
nothing: what it receives passes on unchanged, and a module that draws its
own picture draws nothing. `MUTE` empties everything leaving the module:
its AUX sends carry nothing, and while it sends to `CHAIN` the chain is
cleared at that point, so subsequent modules receive an empty image.

Each module's `SENDS` section has a `CHAIN` row for its contribution to
the running chain. Where present, the module's `Blend` and `Mix`, `Opacity`,
or `Dry/Wet` controls sit in that row. Its `SENDING` Rocker decides whether
the chain goes on after the module: lit, the module sends to the chain; dark,
the chain ends at the module, so modules after it start from an empty image.
The module itself still runs, and its AUX sends carry exactly what they did
before. Use it to end one section of the chain at a module that feeds an AUX
bus, and start the next section from nothing. The chain strip marks such a
module `AUX ONLY` and draws the link after it dark. With no AUX send either,
it reads `NO OUTPUT` and is skipped. The row stays in `SENDS`, because its
`Blend` and `Mix` also shape what the AUX sends carry; see
[What AUX sends get](../aux-sends-and-buses/#what-aux-sends-get).

To let the chain pass a module unchanged, use the module's `Bypass`. To
end only the chain after it, turn `SENDING` off. To empty everything
leaving the module, use the module's own `MUTE`. `SENDING` can't be
modulated.

These `CHAIN` controls are from a development build and still need
verification in the released app.

The `Blend` Selector sets how a module's image combines with what came
before it. `FEEDBACK` also has `Loop Blend`, which sets how incoming frames
combine with its stored image; see
[FEEDBACK](../../reference/modules/feedback/).

## Select several modules

Click a module to select it. `Ctrl+click` (`Cmd+click` on macOS) adds a
module to the selection or takes it out. `Shift+click` selects every module
between the one you clicked before and this one, and `Ctrl+Shift+click`
(`Cmd+Shift+click`) adds that range to what is already selected. The
module shown in `Module` stays selected; `Escape` over `Chain`, or a click
on empty space, keeps only that one.

With several modules selected, right-click one of them for actions on all
of them: `Duplicate`, `Copy`, `Paste`, `Group Selected`, and `Remove`. The
`Delete`, `Ctrl+D`, `Ctrl+C`, and `Ctrl+V` shortcuts work the same way. Each
action is one step to undo.

- Duplicates go as one block after the last selected module. When all the
  selected modules are in one group, the duplicates join that group.
- Pasting adds the copied modules after the last selected module, in the
  order they had, with their names. Copying one module and pasting it onto
  one selected module still changes that module instead.
- If any type would go past the number a patch can hold, nothing is pasted
  or duplicated and a message names the type.
- Modulation routings are not copied, and pasted modules join no group. A
  `FEEDBACK` copied together with the module it injects into points at the
  new copy.
- Dragging any selected module moves them all. Modules with others between
  them end up next to each other at the drop point.

Clicking a module inside the selection selects only that module. Switching
patches, or adding or removing a module, keeps only the module shown in
`Module` selected.

## Blend modes

The `Blend` menu groups modes by how they change the image. `Common`
provides shortcuts to `Replace`, `Add`, `Screen`, `Multiply`, `Overlay`, and
`Difference`. Hover a mode for its description. The same modes appear on AUX
sends, in `FEEDBACK`'s `Loop Blend`, and in Mixer Mode, where Replace is
called `Crossfade`.

In the table, "the module" is the layer being blended in and "underneath"
is what it lands on: the chain so far, the loop's own history for `Loop
Blend`, or Deck A in Mixer Mode.

| Group | Mode | What it does |
|---|---|---|
| `Normal` | `Replace` | Shows the module instead of what is underneath, wherever the module draws. |
| `Lighten` | `Add` | Adds the module's light, brightening. |
| | `Screen` | Lightens; black in the module changes nothing. |
| | `Lighten` | Keeps whichever is brighter, color by color. |
| | `Color Dodge` | Brightens underneath into a glow wherever the module is bright. |
| `Darken` | `Multiply` | Darkens; white in the module changes nothing. |
| | `Darken` | Keeps whichever is darker, color by color. |
| | `Color Burn` | Darkens and deepens color wherever the module is dark. |
| `Contrast` | `Overlay` | Raises the contrast underneath, tinted by the module. |
| | `Soft Light` | Changes contrast more gradually than `Overlay`. |
| | `Hard Light` | Bright areas of the module lighten what is underneath; dark areas darken it. |
| | `Hard Mix` | Pushes every color to full or nothing, leaving eight flat colors. |
| `Difference` | `Difference` | Shows how far apart the two are; matching areas go black. |
| | `Exclusion` | A softer, lower-contrast Difference. |
| | `Subtract` | Takes the module's light away. |
| | `Divide` | Divides underneath by the module, a harsh brightening where the module is dark. |
| | `Phoenix` | An inverted Difference; matching areas go white. |
| `Glitch` | `XOR` | Lights up where exactly one of the two is brighter than half. |
| | `Wrap` | Adds the two and wraps light past white back around to black. |
| `Color` | `Hue` | Gives underneath the module's hues. |
| | `Saturation` | Gives underneath the module's color intensity. |
| | `Color` | Colors underneath with the module's colors, keeping its brightness. |
| | `Luminosity` | Gives underneath the module's brightness, keeping its colors. |

In a `FEEDBACK` loop, `Loop Blend` set to `Divide` turns whatever is still
circulating white while the incoming frame is dark, so the trail holds
instead of fading. `Decay` 0 or a brighter input clears it.

## Empty areas

The chain starts empty. A module that draws only part of the frame, such as
`SCOPE`, `SHAPE`, `TEXT` or `SPRITE`, leaves the rest see-through, and it
stays see-through for every module below until something draws there. The
`Output` window, recordings and snapshots show empty areas as black; NDI,
Spout and Syphon send them as transparency.

`Add`, `Screen`, `Lighten`, `Difference`, `Exclusion`, `XOR`, `Wrap`, and
`Replace` can draw into empty areas. Most remaining modes leave empty areas
empty. `Hard Light`, `Hard Mix`, and `Luminosity` are exceptions: where the
module is bright, they can still light an empty area.

Effects built for a whole picture see the chain over black: an `INSERT`'s
Insert FX, `SCOPE`'s Insert FX, `FEEDBACK`'s `Pre` and `Post` Insert FX, and
ISF filters. They draw exactly as on a black background, and wherever they
draw nothing the area stays empty. An effect that lights an empty area, such
as a `Glow` halo or `Invert` turning black to white, makes that area visible.

Effects that move or blur the picture take its empty areas with them:
[Transform](../../reference/fx/distort/transform/),
[3D Tilt](../../reference/fx/distort/3d-tilt/),
[Kaleidoscope](../../reference/fx/distort/kaleidoscope/),
[Wave Warp](../../reference/fx/distort/wave-warp/),
[Barrel](../../reference/fx/crt/barrel/),
[Deflection Error](../../reference/fx/crt/deflection-error/),
[Pixelate](../../reference/fx/filter/pixelate/),
[Block Crunch](../../reference/fx/glitch/block-crunch/) and every effect in
[Blur](../../reference/fx/blur/). A see-through picture that Transform moves
leaves its old place empty, and its dark parts still cover what is behind
them at the new place. A blur softens the edge of the empty areas along with
the picture. `FEEDBACK`'s `Pre` Insert FX and ISF filters keep the empty
areas where they were, and so do effects whose result depends on the picture
itself or on earlier frames, such as `Datamosh`, `Morph` and `Rutt-Etra`.

A
generator's own Insert FX run on that module's picture before it enters the
chain, so they see its see-through areas. [Transform](../../reference/fx/distort/transform/)'s
`Edges` set to Empty makes the area around a moved or shrunk picture empty
too.

Related: [Insert FX Chains](../insert-fx-chains/),
[AUX Sends and Buses](../aux-sends-and-buses/).

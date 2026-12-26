Both toggles are in the bottom bar of the full menu. While a hologram is out, **H** switches Replace and **J** switches Carve.

## Replace

With Replace on, the shape overwrites whatever is in its way. With it off, the shape only goes into air and replaceable blocks like grass, water and snow layers, so a fern can give way to the shape and a stone block stays put.

## Carve

Carve clears existing blocks from the space the shape encloses:

- inside a thin or thick ellipse
- above a "fill under" equation
- below a "fill over" equation
- inside a hollow ellipsoid
- inside the tube of a hollow torus
- inside a [[hollow 3D Bézier curve|Hollow 3D curves]], which makes a tunnel when its ends are open
- above a 3D equation filled below its surface, or below one filled above it

Filled ellipses, ellipsoids and toruses don't carve. Neither do lines, solid Bézier curves, Bézier surfaces or a 3D equation drawn as a surface, because they enclose nothing.

The hologram shows the blocks that will be cleared in red. Carve clears them even with Replace off.

In [[Axiom]], the selection and tool masks also apply to the blocks the shape would clear.

## Holes

A [[painted|Painting]] pattern's holes are left alone by both toggles. Nothing is placed in a hole and nothing there is cleared, so a block already in that spot stays.

[Undo](Placing-and-undo#undo-and-redo) restores carved blocks. Exported schematics don't include carving.

## In version 1

There are no keys for the toggles. Set them in the menu before you press Place.

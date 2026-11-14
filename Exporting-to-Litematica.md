Press **Export** in the full menu, or choose it in the radial menu, to write the shape to `schematics/curvegen_<kind>_<date>.litematic` in your game folder. Exporting doesn't need any permissions.

Load the file from Litematica's Load Schematics menu.

## Which way the shape faces

With a hologram out, the schematic holds the shape as it stands in the world, with any rotating or tipping you've done.

With no hologram, the full menu exports the shape as its picture shows it:

- **Upright 2D shapes** run east for width, up for height and south for depth.
- **Flat 2D shapes** run east and north, with layers stacking up. Their file name ends in `_floor`.
- **3D shapes** aren't turned or tipped.

Rotate the placement in Litematica if it faces the wrong way.

## What's left out

The schematic contains only the shape, in its [[painted|Painting]] blocks. A pattern's holes are empty in it, like the space around the shape. Litematica won't clear the blocks that [Carve](Replace-and-carve#carve) would.

## In version 1

Export is only in the menu, and it always writes the shape the way the lists above describe.

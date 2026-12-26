In version 3, a shape doesn't have to be one block for each piece type. Painting takes its blocks from a pattern, a mix or a gradient, block by block, and still picks slabs, stairs and the other pieces in the same material. Painting never moves a piece: the shape is worked out first, and painting only chooses which block goes in each place.

Paint can change whether fences, panes and walls attach to the shape's full blocks. That follows what most of the paint's full blocks do, so switching to a pattern of mostly glass, for example, can work the shape out again with its fences joining differently.

![A wavy road placed from above: white edge lines, a grey surface and a dashed yellow centre line](images/road-placed.png)

## The Paint screen

Press **G** and then **Paint…** under the picture. With paint on, the button names the source. If there's too little room under the picture, use the palette icon at the top or the Paint button at the bottom of **Blocks**. If you have a hologram out, it takes your changes when you close the menu.

![The Blocks tab with Smoothness at 50% and the Paint button under the picture](images/blocks-tab-paint-button.png)

The settings are on the left, and the shape's picture on the right shows the paint as they stand. Drag a 3D shape's picture to turn it. **Done** goes back to the full menu.

![A flat Bézier curve painted with Two-lane road on the Paint screen](images/paint-screen.png)

**Source** chooses what the shape is painted from:

| Source | What it does |
|---|---|
| Off | Each piece type takes the Blocks tab's block, as before version 3 |
| Pattern | Lays a pattern over the shape, block by block. [[Patterns]] covers where they come from. |
| Mix | Scatters a set of blocks over the shape in set shares, one at a time or in patches |
| Gradient | Runs a gradient saved in Chroma Studio across the shape. It needs Chroma Studio 1.2 or newer. |

[[Mixes and gradients]] covers the last two. With **Source** set to **Off**, the pattern's settings stay on screen, greyed out. You can still choose a pattern to turn painting on.

Paint settings stay when you switch shapes or start a new one, and they're kept when you restart the game. The **Paint** section in [[Axiom]] uses the same settings.

The radial menu's **Paint** wedge changes the most used settings without leaving the world. [Editing in the world](Editing-in-the-world#paint) lists them.

## How each block is chosen

For each block, painting takes the block the pattern, mix or gradient gives that spot, and then:

1. A full block uses that block as it is.
2. Any other piece uses the same material's piece. Stone bricks give stone brick slabs, stone brick stairs and a stone brick wall.
3. When the material has no such piece, such as a trapdoor made of stone bricks, the piece takes the block of its type with the closest colour.
4. If nothing else fits, it takes the Blocks tab's block.

The shape's connections also affect the choice of blocks.

- Fences, panes and walls attach to some full blocks and not to others. A full block that would make them join differently from the rest of the shape is swapped for the Blocks tab's full block, or for the closest colour that joins the same way.
- Fences come only from those that join the Blocks tab's fence, so wooden fences and nether brick fences never mix.
- Painting only uses blocks the Blocks tab could offer, so it never places sand, gravel or other blocks that fall.

[[Cushions]] set to **Match blocks** take their colour from the painted block that holds them.

### One material per colour

With **One material per colour** on, each colour uses one material for its full blocks, slabs and stairs. A block whose material has no slab or stairs, when the shape needs them, gives way everywhere to the closest material that has them, its full blocks included. That keeps a colour from turning into two materials side by side.

It's off for patterns and mixes and on for gradients, until you change it.

## Pattern settings

These rows belong to Source: Pattern.

| Control | What it does |
|---|---|
| The pattern's name | Opens the [pattern library](Patterns#the-pattern-library) to choose one. The square beside it shows its colours. |
| Pattern on | For a 2D shape more than one block deep. **Face** lays the pattern on the side the picture shows. **Edge** runs it along the curve and through the depth. |
| Mapping | For a 3D shape. **Wrap** lays the pattern round the shape. **From above**, **From the front** and **From the side** lay it flat and carry it straight through. A 3D equation has nothing to wrap round, so it starts from above. |
| Fit | **Repeat** tiles the pattern both ways. **Repeat along** repeats it along the shape and stretches it once across. **Stretch** covers the shape once. A 2D line or outline, such as a Bézier curve or a thin ellipse, starts on Repeat along, and a filled 2D shape or any 3D shape on Repeat. |
| Size | Blocks per pattern cell, each way, from 1 to 8. Stretch has no size. |
| Turn | Degrees anticlockwise. Scroll for steps of 15, or type any whole degree. |
| Mirror | Flips the pattern along the shape |
| Along, Across | Slide the pattern along or across the shape, in blocks |
| Empty spots | What the pattern's empty spots become. See [Holes](#holes). |

With Repeat or Repeat along, a pattern runs round a loop without a seam: the size, and the turn if you set one, are nudged a little so a whole number of repeats meets itself. Wrapped round a 3D shape, a turned stripe becomes a spiral. With Stretch, the seam stays where the shape starts.

For example, **Repeat along** runs the Two-lane road pattern round an ellipse, with the white lines on the edges. With **Repeat**, a larger size and a turn of 45°, the lines run across the road instead.

![Two-lane road running round the ellipse with Repeat along](images/fit-along.png)

![The same pattern with Repeat, Size 2, Turn 45, Mirror on, Along 3 and Across 2](images/fit-size-turn-mirror-slide.png)

## Holes

A pattern can have empty spots: air in a pattern captured from the world, or clear parts of a picture. **Empty spots** chooses what they become:

- **Fill** gives them the Blocks tab's block.
- **Open** leaves them as holes, for a lattice, a screen or a dome you can see through.

A hole places nothing and clears nothing, even with Replace and Carve on, so whatever was there stays. The blocks beside a hole settle as the game would settle them: a stair turns its corner, and a fence or wall joins the way it would on its own. Nothing else about the shape changes.

The control is greyed out for a pattern with no empty spots. The bundled **Lattice** pattern has them.

![An upright ellipse painted with the Lattice pattern and placed, with empty holes](images/lattice-placed.png)

![A hollow ellipsoid painted with Lattice, with the far side visible through the holes](images/lattice-dome-placed.png)

The hologram, the block count, placing, undo and export all leave the holes out.

## The status line

The box under the settings says how many blocks were substituted. In the example below, 24 of the 88 pieces had to use another material. Hover over the box to see which pieces changed and why. The tooltip lists the reasons that apply to your shape.

- **Closest colour, as the material has no such piece**
- **The Blocks tab's block, as nothing else fits**
- **The Blocks tab's block, so fences, panes and walls join the same way**
- how many blocks the pattern's empty spots left open

![The Brick road pattern on an ellipse, with 16 trapdoors and 8 panes matched by colour](images/status-line.png)

A pattern made from a picture has only colours, so its line says how many blocks were matched to them instead.

## Where painting falls short

- **Thin pieces in an odd colour.** Trapdoors, panes, chains and the other thin pieces come in few colours. When none is close, they take whichever is nearest, which can look out of place. The status line's tooltip names them. To fix it, switch off that piece type in the Blocks tab. The shape is then built without it.
- **Blocks a gradient can't place.** A gradient can hold blocks painting doesn't place, such as a chain or concrete powder. They take the block with the closest colour. The gradient chooser marks them.
- **Colour matching.** With Chroma Studio installed, painting matches colours to blocks the way Chroma Studio does by default, whatever you've changed in its own settings. That includes the colours of a pattern made from a picture.

## Everything else uses the paint

The hologram, the [Count tab](#the-count-tab), [[placing, undo and redo|Placing and undo]], [[presets|Presets]] and [[Litematica export|Exporting to Litematica]] all use the painted blocks.

### The Count tab

With paint on, the full menu's **Count** tab lists each block under its piece type, with its icon and how many, the most used first. Holes aren't counted. [[Cushions]] have their own count for each dye colour.

![The Count tab for an ellipse painted with Brick road, with full blocks, slabs, stairs, trapdoors and shelves](images/count-tab-painted.png)

## Saved between games

The mod keeps the Blocks tab's choices in `.minecraft/config/curvegen/blocks.json`. These include the switches beside each piece type, [Smoothness](Editing-in-the-world#smoothness) and the [[cushion settings|Cushions]]. The paint settings, including the pattern, are in `paint.json` in the same folder.

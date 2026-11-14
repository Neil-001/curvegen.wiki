In version 3, a shape doesn't have to be one block for each piece type. Painting takes its blocks from a pattern, a mix or a gradient, block by block, and still picks slabs, stairs and the other pieces in the same material. Painting never moves a piece: the shape is worked out first, and painting only chooses which block goes in each place.

The one thing paint can change is whether fences, panes and walls attach to the shape's full blocks. That follows what most of the paint's full blocks do, so switching to a pattern of mostly glass, for example, can work the shape out again with its fences joining differently.

![A wavy road placed from above: white edge lines, a grey surface and a dashed yellow centre line](images/road-placed.png)

## The Paint screen

Open the full menu on **G**, go to the **Blocks** tab and press the button at the bottom right of the block list. It names the source in use, such as **Paint: Off…**. With a hologram out, the hologram takes the paint when you close the menu.

![The Blocks tab, whose last row holds Match… and Paint: Off…](images/blocks-tab-paint-button.png)

The settings are on the left, and the shape's picture on the right shows the paint as they stand. Drag a 3D shape's picture to turn it. **Done** goes back to the full menu.

![The Paint screen painting a Bézier curve with the Two-lane road pattern](images/paint-screen.png)

**Source** chooses what the shape is painted from:

| Source | What it does |
|---|---|
| Off | Each piece type takes the Blocks tab's block, as before version 3 |
| Pattern | Lays a pattern over the shape, block by block. [[Patterns]] covers where they come from. |
| Mix | Scatters a set of blocks over the shape in set shares, one at a time or in patches |
| Gradient | Runs a gradient saved in Chroma Studio across the shape. It needs Chroma Studio 1.2 or newer. |

[[Mixes and gradients]] covers the last two. With Source: Off, the pattern's settings stay on screen, greyed out.

Paint settings are yours rather than the shape's. They stay when you switch shapes or start a new one, and they're kept when you restart the game.

The radial menu's **Paint** wedge changes the most used settings without leaving the world. [Editing in the world](Editing-in-the-world#paint) lists them.

## How each block is chosen

For each block, painting takes the block the pattern, mix or gradient gives that spot, and then:

1. A full block uses that block as it is.
2. Any other piece uses the same material's piece. Stone bricks give stone brick slabs, stone brick stairs and a stone brick wall.
3. When the material has no such piece, such as a trapdoor made of stone bricks, the piece takes the block of its type with the closest colour.
4. If nothing else fits, it takes the Blocks tab's block.

A few rules keep the shape as it was worked out:

- Fences, panes and walls attach to some full blocks and not to others. A full block that would make them join differently from the rest of the shape is swapped for the Blocks tab's full block, or for the closest colour that joins the same way.
- Fences come only from those that join the Blocks tab's fence, so wooden fences and nether brick fences never mix.
- Painting only uses blocks the Blocks tab could offer, so it never places sand, gravel or other blocks that fall.

### One material per colour

With **One material per colour** on, each colour uses one material for its full blocks, slabs and stairs. A block whose material has no slab or stairs, when the shape needs them, gives way everywhere to the closest material that has them, its full blocks included. That keeps a colour from turning into two materials side by side.

It's off for patterns and mixes and on for gradients, until you change it.

## Pattern settings

These rows belong to Source: Pattern.

| Control | What it does |
|---|---|
| The pattern's name | Opens the [[pattern library|Patterns]] to choose one. The square beside it shows its colours. |
| Pattern on | For a 2D shape more than one block deep. **Face** lays the pattern on the side the picture shows. **Edge** runs it along the curve and through the depth. |
| Mapping | For a 3D shape. **Wrap** lays the pattern round the shape. **From above**, **From the front** and **From the side** lay it flat and carry it straight through. A 3D equation has nothing to wrap round, so it starts from above. |
| Fit | **Repeat** tiles the pattern both ways. **Repeat along** repeats it along the shape and stretches it once across. **Stretch** covers the shape once. A 2D line or outline, such as a Bézier curve or a thin ellipse, starts on Repeat along, and a filled 2D shape or any 3D shape on Repeat. |
| Size | Blocks per pattern cell, each way, from 1 to 8. Stretch has no size. |
| Turn | Degrees anticlockwise. Scroll for steps of 15, or type any whole degree. |
| Mirror | Flips the pattern along the shape |
| Along, Across | Slide the pattern along or across the shape, in blocks |
| Empty spots | What the pattern's empty spots become. See [Holes](#holes). |

With Repeat or Repeat along, a pattern runs round a loop without a seam: the size, and the turn if you set one, are nudged a little so a whole number of repeats meets itself. Wrapped round a 3D shape, a turned stripe becomes a spiral. With Stretch, the seam stays where the shape starts.

![Six Paint screens of the Two-lane road on an ellipse: Repeat, Repeat along, Size 2, Turn 45, Mirror on, and Along 3 Across 2](images/fit-size-turn-mirror-slide.png)

## Holes

A pattern can have empty spots: air in a pattern captured from the world, or clear parts of a picture. **Empty spots** chooses what they become:

- **Fill** gives them the Blocks tab's block.
- **Open** leaves them as holes, for a lattice, a screen or a dome you can see through.

A hole places nothing and clears nothing, even with Replace and Carve on, so whatever was there stays. The blocks beside a hole settle as the game would settle them: a stair turns its corner, and a fence or wall joins the way it would on its own. Nothing else about the shape changes.

The control is greyed out for a pattern with no empty spots. The bundled **Lattice** pattern has them.

![An upright ellipse painted with the Lattice pattern and placed, with empty holes](images/lattice-placed.png)

![The Lattice on a hollow ball, placed with Replace and Carve on. The holes placed and cleared nothing.](images/lattice-dome-placed.png)

The hologram, the block count, placing, undo and export all leave the holes out.

## The status line

Under the settings, a line says how painting went, such as "24 of 88 blocks use the closest colour". Hover it to see which piece types they were and why:

- **Closest colour, as the material has no such piece**
- **The Blocks tab's block, as nothing else fits**
- **The Blocks tab's block, so fences, panes and walls join the same way**
- how many blocks the pattern's empty spots left open

![The status line's tooltip: 16 trapdoors and 8 panes use the closest colour](images/status-line.png)

A pattern made from a picture has only colours, so its line says how many blocks were matched to them instead.

## Where painting falls short

- **Thin pieces in an odd colour.** Trapdoors, panes, chains and the other thin pieces come in few colours. When none is close, they take whichever is nearest, which can look out of place. The status line's tooltip names them. To fix it, switch that piece type's **Use** off in the Blocks tab. The shape is then built without it.
- **Blocks a gradient can't place.** A gradient can hold blocks painting doesn't place, such as a chain or concrete powder. They take the block with the closest colour. The gradient chooser marks them.
- **Colour matching.** With Chroma Studio installed, painting matches colours to blocks the way Chroma Studio does by default, whatever you've changed in its own settings. That includes the colours of a pattern made from a picture.

## Everything else uses the paint

The hologram, the [Count tab](#the-count-tab), [[placing, undo and redo|Placing and undo]], [[presets|Presets]] and [[Litematica export|Exporting to Litematica]] all use the painted blocks.

### The Count tab

With paint on, the full menu's **Count** tab lists each block under its piece type, with its icon and how many, the most used first. Holes aren't counted.

![The Count tab for a painted ellipse: 28 bricks, 7 polished granite and 5 terracotta under Full blocks, then slabs, stairs and trapdoors](images/count-tab-painted.png)

## Saved between games

The Blocks tab's block for each piece type, its **Use** toggles and the paint settings, pattern included, are kept when you restart the game. They're in `.minecraft/config/curvegen/blocks.json` and `paint.json`.

Besides patterns, the [[Paint screen|Painting]] can paint a shape from a mix or a gradient. Set **Source** to Mix or Gradient.

## Mix

A mix scatters a set of blocks over the shape, each in its share. It suits weathered walls, rough paths and anything that shouldn't repeat.

Press the mix's name to open **Choose blocks to mix**. It lists:

- **Patterns**: every pattern in your [[library|Patterns]]. A pattern gives its blocks, each as often as it appears in the pattern. Its empty spots are left out.
- **Chroma Studio palettes**: the palettes you've saved in Chroma Studio. This needs Chroma Studio 1.2 or newer, and without it the heading says so.

Each row shows its blocks scattered in their shares. Hover one to list them with how often each appears.

| Control | What it does |
|---|---|
| Layout | **Scatter** picks each block on its own. **Patches** puts the same block together in lumps. |
| Patch size | About how many blocks across each patch is, from 2 to 16. Scatter has no patches to size. |
| Shuffle | Lays the same blocks out another way. The layout is saved with the shape, so the hologram, placing and export agree. |

![The Mossy mix placed on two flat ellipses: Scatter on the left, Patches on the right](images/mix-scatter-and-patches.png)

A mix places each block by where it is in the shape, so it has no Turn, Size, Mirror, slides or Mapping. On the Paint screen its own rows take their place, with a 3D shape's Mapping greyed out. In the radial menu's Paint wedge, the pattern's wedges stay, greyed out. Its blocks are chosen the way a pattern's are, with the same material's slabs and stairs, as [[Painting|Painting#how-each-block-is-chosen]] says. **One material per colour** starts off.

## Gradient

A gradient needs Chroma Studio 1.2 or newer. Make and save the gradient in Chroma Studio's Gradient tab, then choose it here. It runs across the whole shape once, in the steps it was saved with.

![The Paint screen with Source: Gradient, before a gradient is chosen](images/gradient-rows.png)

| Control | What it does |
|---|---|
| Choose a gradient… | Lists the gradients saved in Chroma Studio. Hover one to see its steps and blocks. |
| Direction | Which way it runs, from its first step to its last: **Bottom to top**, **Along the shape**, **Across the shape** or **Outwards from the middle**. A 3D equation has no length or width to run along, so it offers only Bottom to top and Outwards from the middle. |
| Reverse | Runs it the other way |
| Edges | **Sharp** steps meet in straight lines. **Ragged** scatters neighbouring steps into each other. |
| Open Chroma Studio… | Opens Chroma Studio's Gradient tab with this gradient, to change it or save a new one. Closing it returns to the game. |

Painting keeps its own copy of the gradient you chose. After changing a gradient in Chroma Studio, save it there, then choose it again in **Choose a gradient…** to paint with the new version.

**One material per colour** starts on for a gradient, so each step keeps to one material.

![A gradient placed on two tori from bottom to top: Sharp edges on the left, Ragged on the right](images/gradient-sharp-and-ragged.png)

### Blocks that can't be placed

A gradient in Chroma Studio can hold blocks that painting doesn't place, such as a chain or concrete powder. The gradient chooser marks them "(can't be placed)", and they take the block with the closest colour. Steps you picked by hand in Chroma Studio are marked "(chosen by hand)".

![The gradient chooser's tooltip for a gradient with an iron chain and white concrete powder, both marked as can't be placed](images/gradient-chooser.png)

### Without Chroma Studio

**Source** skips Gradient, and its tooltip says "Gradient needs Chroma Studio 1.2 or newer." A [[preset|Presets]] saved with a gradient loads unpainted, with the message "Loaded unpainted: needs Chroma Studio 1.2".

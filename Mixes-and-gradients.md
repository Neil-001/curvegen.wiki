Besides patterns, the [[Paint screen|Painting]] can paint a shape from a mix or a gradient. Set **Source** to Mix or Gradient.

## Mix

A mix scatters a set of blocks over the shape, each in its share. It suits weathered walls, rough paths and anything that shouldn't repeat.

Press the mix's name to open **Choose blocks to mix**. It lists:

- **Patterns**: every pattern in your [[library|Patterns]]. A pattern gives its blocks, each as often as it appears in the pattern. Its empty spots are left out.
- **Chroma Studio palettes**: the palettes you've saved in Chroma Studio. This needs Chroma Studio 1.2 or newer, and without it the heading says so.

Type in **Search patterns and palettes** to narrow the list. Hover a row to see how often each block appears. Select a row and press **Use**, or double-click it.

![Choose blocks to mix with Mossy mix selected and Chroma Studio palettes below the patterns](images/mix-chooser.png)

| Control | What it does |
|---|---|
| Layout | **Scatter** picks each block on its own. **Patches** puts the same block together in lumps. |
| Patch size | About how many blocks across each patch is, from 2 to 16. Scatter has no patches to size. |
| Shuffle | Lays the same blocks out another way. The layout is saved with the shape, so the hologram, placing and export agree. |

![The Mossy mix placed on two flat ellipses: Scatter on the left, Patches on the right](images/mix-scatter-and-patches.png)

A mix picks blocks by their position in the shape. It has no Turn, Size, Mirror, slides or Mapping. The radial menu greys out those wedges. A mix [chooses slabs, stairs and other pieces](Painting#how-each-block-is-chosen) the same way as a pattern. **One material per colour** starts off.

## Gradient

A gradient needs [[Chroma Studio]] 1.2 or newer. Save the gradient in Chroma Studio's Gradient tab. On the Paint screen, set **Source** to **Gradient** and press **Choose a gradient** or the name of the current one. Select a gradient and press **Use**, or double-click it. It runs across the shape once, in the steps it was saved with.

![The Paint screen with the Ocean gradient on a torus](images/gradient-rows.png)

| Control | What it does |
|---|---|
| The gradient's name | Lists the gradients saved in Chroma Studio. Hover one to see its steps and blocks. |
| Direction | Which way it runs, from its first step to its last: **Bottom to top**, **Along the shape**, **Across the shape** or **Outwards from the middle**. A 3D equation has no length or width to run along, so it offers only Bottom to top and Outwards from the middle. |
| Reverse | Runs it the other way |
| Edges | **Sharp** steps meet in straight lines. **Ragged** scatters neighbouring steps into each other. |
| Open Chroma Studio… | Opens Chroma Studio's Gradient tab with this gradient, to change it or save a new one. Closing it returns to the game. |

Painting keeps its own copy of the gradient you chose. After changing a gradient in Chroma Studio, save it there, then choose it again on the Paint screen to paint with the new version.

**One material per colour** starts on for a gradient, so each step keeps to one material.

![Two toruses with Ocean running from bottom to top, Sharp on the left and Ragged on the right](images/gradient-sharp-and-ragged.png)

### Blocks that can't be placed

A gradient in Chroma Studio can hold blocks that painting doesn't place, such as a chain or concrete powder. The gradient chooser marks them "(can't be placed)", and they take the block with the closest colour. Steps you picked by hand in Chroma Studio are marked "(chosen by hand)".

![The Iron to quartz gradient with an iron chain and grey concrete powder marked as blocks that can't be placed](images/gradient-chooser.png)

### Without Chroma Studio

**Source** skips Gradient, and its tooltip says "Gradient needs Chroma Studio 1.2 or newer." A [[preset|Presets]] saved with a gradient loads unpainted, with the message "Loaded unpainted: needs Chroma Studio 1.2".

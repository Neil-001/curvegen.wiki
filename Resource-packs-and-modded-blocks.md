## Resource packs

The mod reads block colours from the textures of your active resource packs. It recalculates them whenever you change packs or press F3+T.

For a 2D shape, colours come from the face you'll see: the side face for upright builds and the top face for flat ones. So logs show their rings in a floor, and grass blocks look green from above.

A 3D shape is seen from every side, so it uses the side face unless you say otherwise. **Match colours to** under its picture in the full menu switches between Side and Top, and **Colours from** does the same in the radial menu's **Shape options**.

## Colour matching

Painting picks the closest colour when a material has no piece of the type it needs, and **Match a colour…** picks the closest block for every piece type. With [[Chroma Studio]] 1.2 or newer installed, both match colours the way Chroma Studio does by default. Without it, they compare the colours from your resource packs as above.

With [[cushions|Cushions]] set to **Match blocks**, each one takes the dye colour nearest to the block holding it. **Match a colour…** and **Match active block** in [[Axiom]] both reset the cushion colour to **Match blocks**.

## Modded blocks

Modded blocks show up automatically when they're built on the vanilla block types:

- Slabs, stairs, trapdoors, shelves, fences, panes, walls, chains and end rods appear when their mod uses Minecraft's own classes for them, which most mods do.
- Full blocks need the collision shape of a whole block. Blocks that fall, blocks with no item and blocks reserved for operators stay out of the picker.
- Their colours come from their textures, like vanilla blocks.
- Painting finds a block's slab, stairs, wall and the rest from Minecraft's own block families. For blocks those leave out, such as most mods' blocks, it goes by their names: `foo_bricks` has `foo_brick_stairs`, `foo_planks` has `foo_stairs`, and `foo_glass` has `foo_glass_pane`. A mod that names its blocks another way gets the closest colour for those pieces instead.

Blocks that imitate these shapes with their own code, like some decorative mods' custom stairs, won't appear.

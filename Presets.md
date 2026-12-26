Each shape tab in the full menu has **Save preset** and **Load preset** at the bottom of its panel. With a hologram out, **Presets** in the radial menu opens the same list for that shape.

A preset stores its shape's settings: an ellipse's size and fill, an equation and its ranges, or a Bézier's points. It can also store your block choices and your [[paint|Painting]]. It doesn't store where the shape is, which way it faces or a 2D shape's depth.

The full menu lists presets for the current kind of shape. A torus preset doesn't show up under Ellipsoid. In [[Axiom]], **Presets** lists all the kinds together.

## Saving

Saving asks for a name, filled in from the shape's settings, like "Ellipse 31×19, thin". Saving under an existing name replaces that preset.

Turn on **Save blocks** to also save the block for each piece type, whether it's used, and the paint settings. In 3.2.0 this also saves [Smoothness](Editing-in-the-world#smoothness), whether the shape uses [[cushions|Cushions]], their colour and their placement setting. The preset keeps its own copy of the pattern, mix or gradient, so it still loads the same after you delete the pattern from your library.

## Loading

Type in **Search presets** to narrow the list. Hover a preset to preview it or click to keep its picture up. Drag a 3D preset's picture to turn it. Double-click the preset or select it and press **Load**.

![An ellipse preset saved with the Brick road pattern, with Load blocks on](images/presets.png)

**Load blocks** decides whether loading also takes the preset's block settings and paint. With it off, you keep your own. It's greyed out for a preset saved without blocks.

A preset's pattern that isn't in your library shows in the library marked "(not saved)". A preset saved with blocks before version 3 loads unpainted, as it looked then. So does one painted with a gradient when Chroma Studio 1.2 or newer isn't installed, with the message "Loaded unpainted: needs Chroma Studio 1.2".

Use the buttons beside a preset to pin, rename or delete it. Pinned presets stay at the top. Delete asks for confirmation first.

The mod comes with a few example equations as presets. You can rename or delete them like any other.

## Where they're stored

Each preset is one file in `.minecraft/config/curvegen/presets/`. Copy the folder, or single files from it, to move presets to another instance.

Presets from versions 1 and 2 load in version 3 unchanged.

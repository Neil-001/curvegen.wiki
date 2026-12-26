A pattern is a small grid of blocks, up to 128 each way, that [[Painting]] lays over a shape. The mod comes with a few, you can capture your own from blocks you've built, and with Chroma Studio you can make one from a picture.

## The bundled patterns

| Pattern | What it is |
|---|---|
| Stripes | Polished blackstone bricks and smooth quartz in turn, one block each |
| Checker | Black and white concrete in a checkerboard |
| Brick road | Bricks, with a few polished granite and terracotta among them |
| Mossy mix | Stone bricks with mossy stone bricks, cracked stone bricks and mossy cobblestone among them |
| Two-lane road | White edge lines, a grey surface and a dashed yellow centre line. It suits a flat Bézier line about 9 blocks wide, with Fit set to Repeat along. |
| Lattice | Spruce bars one block wide round openings two blocks across. The openings become holes with **Empty spots** set to Open. |

They're in the library like any other pattern, so you can rename or delete them.

## The pattern library

On the Paint screen, press the pattern's name to open **Choose a pattern**. With a hologram out, **Choose** in the radial menu's Paint wedge opens it too.

![The pattern library with Red frame selected and its repeats shown on an ellipse](images/pattern-library.png)

- Type in **Search patterns** to narrow the list.
- Hover a pattern to see your shape painted with it on the right, before you choose it.
- Click a pattern to keep its preview up. Press **Use** or **Enter** to choose it, or double-click the pattern. This also sets Source to Pattern.
- Select a pattern to pin, rename or delete it. **Pin** keeps it at the top of the list. Delete asks first and can't be undone. A pattern you delete stays on the shape until you choose another one.

A preset can carry a pattern that isn't in your library. It then shows first, marked "(not saved)".

Each pattern is one file in `.minecraft/config/curvegen/patterns/`. Copy the folder, or single files from it, to move patterns to another instance.

## Capturing a pattern from the world

Build the pattern out of blocks first. For example, the red frame below is 9 blocks wide and 7 high, with a white centre.

1. Press **Capture new…** at the bottom of the library. The menus close. With no hologram out, you can also choose **Capture** in the radial menu.
2. A line at the top of the screen says what to do. Right-click one corner of the box to capture, up to 64 blocks away.
3. Right-click the opposite corner. Until you do, the box is outlined from the first corner to the block you're looking at, with its size beside the crosshair.
4. Name the pattern and save it. If the name is taken, the button says **Replace**, and saving replaces that pattern.

![Marking the second corner of a 9 × 7 box round a red and white pattern](images/capture-box.png)

**Backspace** backs out a step at a time: from the second corner to the first, then out of capturing. Cancelling the name goes back to the second corner.

Once saved, the pattern is chosen, and you're back where you started. The confirmation gives the name you saved it under.

What ends up in the pattern:

- The pattern lies as you see the box when you click the second corner. What's up on your screen is up in the pattern.
- A box more than one block deep is flattened along the way you look. Each spot keeps the first block you'd see from where you stand, and the blocks behind it are left out.
- A spot with only air all the way through becomes an empty spot, which can be a hole.
- Slabs, stairs, walls and other shaped blocks become their material's full block. Their shape and the way they face aren't kept.
- A block painting can't place, such as a torch or a chest, still counts as a block, so it never becomes a hole. It takes the Blocks tab's block instead.
- A pattern can be at most 128 blocks each way. A box that would make a bigger one turns red, and the second click is refused.

## Making a pattern from a picture

This needs Chroma Studio 1.2 or newer.

1. Open the pattern library.
2. Drag a picture file onto it from your file manager: PNG, JPEG, GIF or BMP.
3. Name the pattern and choose its **Width in blocks**, up to 128. The height follows the picture's shape, also up to 128, and the line below shows the size.
4. Press **Save**. The pattern goes into the library and is chosen at once.

![The Planet picture in the Pattern from an image dialog, set to 56 blocks wide and 32 high](images/pattern-from-an-image.png)

Each block takes the colour of its part of the picture. Painting matches each colour to the closest block, the way Chroma Studio matches colours by default, and uses the same material's slabs and stairs where it can. Clear parts of the picture become empty spots.

The Paint screen's status line then says how many blocks were matched to the pattern's colours. Its tooltip lists them by piece type.

![The Planet pattern stretched over an ellipse, with the colour matches for all 1,448 blocks listed by piece type](images/image-pattern-status.png)

Things to know:

- A photo from a phone is often stored sideways, with a note telling viewers to turn it. The mod doesn't read that note, so the pattern comes in turned. Rotate the picture in an image editor and save it again first.
- Drop one picture at a time.
- A picture that's clear all over makes no pattern.

Without Chroma Studio, the box for dropping a picture is greyed out. Dropping a picture there tells you which version of Chroma Studio you need.

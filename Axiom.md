With [Axiom](https://modrinth.com/mod/axiom) installed, **Curve Generator** appears in the editor's **Tools** window. These instructions are for Curve Generator 3.2.0 and Axiom 6.2.1 on Fabric for Minecraft 26.4.

## Placing a shape

1. In Creative, press **Right Shift** to open Axiom's editor and choose **Curve Generator** in **Tools**.
2. Choose a shape at the top of **Tool Options**. For the ellipse below, set **W** to 11, **H** to 7 and **D** to 1. Press **Enter** to confirm a number or **Esc** to cancel.
3. Right-click the top of a block. The shape appears above it. Right-click another block to move it there.
4. Check how many blocks the shape will place and clear, then press **Apply**. With no field selected, **Enter** does the same.

![An 11 by 7 ellipse one block deep, with the move and resize handles and 24 blocks to place](images/axiom-ellipse.png)

Use Axiom's **Undo** and **Redo** (**Ctrl+Z** and **Ctrl+Y**) for shapes placed this way. **Clear preview** discards a shape before you place it. After **Apply**, right-click to start another shape facing the same way.

These are Axiom's default keys. If you've changed them, look up **Use Tool** and **Confirm** under **Keybinds...**.

Finish or cancel any hologram or pattern capture before using the tool. The server must let you use Axiom's editor and tools. **Apply** and **Stamp** also need Axiom's build permission and the same [[operator permissions|Placing and undo]] as placing a hologram.

## Moving and resizing

Hold the right mouse button on an arrow to move the shape along one axis, or on a square to resize it. The blocks update when you let go.

- **Rotate** turns the shape a quarter turn about the vertical axis.
- **Tip** switches a 2D shape between upright and flat. It tips a 3D shape a quarter turn the way you're looking.
- **W**, **H** and **D** are the shape's own width, height and depth, even after a turn. For a 2D shape, depth is the number of layers.
- **Shape options** has the shape's other settings, such as thickness, fill or the equation.

### Bézier points

With **Edit points** on, hold the right mouse button on a point and drag it. Turn it off to get the arrows and squares back.

![A Bézier arch painted with Mossy mix, with its four control points in blue](images/axiom-points.png)

On a curve, right-click a point to select it, then press **Duplicate point** or **Remove point**. A 2D curve can have 2 to 10 points and a 3D one 2 to 32. On a surface, change **Rows** and **Columns** in **Shape options**.

## Fitting a selection

Select blocks in Axiom and press **Fit to selection**. This sizes and positions the shape to fit the smallest box round all the selected blocks. If you select just two opposite corners, the box still runs all the way from one to the other.

A 2D shape can be up to 400 blocks wide, 400 high and 64 deep. A 3D shape can be up to 256 blocks each way. If the shape can't take the box's exact size, try turning it first. For an equation, try turning off **Same scale**.

The selection also limits which blocks can change. By default, only selected blocks change, even if the box takes in others. While **Tool Masks** is open, Axiom combines the selection with its destination filters. **Tool Options** says how many blocks were masked out.

[[Replace and carve]] work as they do on a hologram. Carve can still clear the blocks shown in red with Replace off. Keep the shape within the build limits and in loaded chunks. If the world or mask changes under the preview, right-click again or fit the selection again.

## Blocks, paint and presets

Under **Paint**, set **Source** to **Off**. Pick a block in Axiom and press **Match active block**. Pick oak stairs, for example, and the shape uses oak stairs for stairs and matches the other pieces by colour. This changes the full menu's **Blocks** tab too.

Open **Paint** to choose a [[pattern|Patterns]], [[mix or gradient|Mixes and gradients]]. **Presets** lists the saved shapes of each kind. Turn off **Load blocks and paint** to keep the blocks and paint you're using.

**Edit shape…** opens the full menu. Use it to change individual blocks, [adjust Smoothness](Editing-in-the-world#smoothness), capture a pattern or [[save a preset|Presets]]. Press **Back to Axiom** to return to the shape where it was.

## Copying a shape

**Copy shape** puts the whole painted shape on Axiom's clipboard. Press **Ctrl+V** to paste it. You need a preview with at least one change and permission to import blocks in Axiom. Pasting needs Axiom's build permission.

The copy leaves out the stamps and anything Carve would clear. It includes the parts of the shape that Replace, the selection or a mask kept out of the preview.

## Placing several shapes together

To make a row of arches, position the first arch and press **Stamp**. Move the arch to the next spot and stamp it again. At the last spot, press **Apply**. This places the stamps and the current arch in one undo step.

Where shapes overlap, the last change wins. A hole in a pattern, a block the mask skipped or a block that already matches the world leaves the earlier stamp alone.

- **Remove last** takes away the last stamp. **Clear all** discards the stamps and the current shape.
- Apply or clear the stamps before opening **Edit shape…**. Changing tools, closing the editor or pressing **Delete** with a preview out discards the preview and all the stamps.
- You can keep up to 256 stamps covering 262,144 positions in all. Overlaps, skipped blocks and blocks to clear count towards this limit. While you have stamps, the current shape has a separate limit of 262,144 positions.
- If the blocks or masks under a stamp have changed, put them back or remove the affected stamps before applying.

## Cushions

Cushions are entities. The Axiom tool can only place and copy blocks. If the shape has [[cushions|Cushions]], press **Edit shape…**, switch them off in the **Blocks** tab and press **Back to Axiom**. To keep the cushions, leave the editor, press **G** and choose **Place** to [[use the hologram|Editing in the world]].

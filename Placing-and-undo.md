Press **Enter** to place the hologram, or choose **Place** in the radial menu. **Backspace** cancels it. [[Editing in the world]] covers how to get the shape where you want it first.

## Permissions

Placing needs operator permissions (level 2), the same as `/setblock`. In singleplayer, that means cheats must be on. Without them you can still edit a shape and [[export|Exporting to Litematica]] it, and the hologram tells you why it won't place.

- **With the mod on the server**, or in singleplayer, the blocks go to the server in batches and appear at once. The server checks your permissions.
- **On a server without the mod**, the mod falls back to `/setblock` commands, 40 per tick, so a large shape takes a while. Replies to the mod's commands stay out of chat. Replies to commands you type yourself still show.

On Fabric, placing a shape in [[Axiom]] also needs Axiom's build permission. Use Axiom's **Undo** and **Redo** for those shapes.

## Cushions

The mod places [[cushions|Cushions]] after the blocks that hold them. In singleplayer or with Curve Generator 3.2.0 on the server, undo takes away the cushions you placed and puts back any the placement broke or replaced.

If the server doesn't have Curve Generator or runs a version without cushion support, the mod uses `/summon` to place cushions. Undo uses `/kill` to remove just the cushions from that placement. It can't put back ones the placement broke. With Replace on, new cushions can overlap old ones there.

## Painted shapes

A [[painted|Painting]] shape places the blocks its paint chose, as the hologram shows them. A pattern's holes place nothing and clear nothing, even with Replace and Carve on, so whatever was there stays.

## Undo and redo

With no hologram out, **Z** undoes the last placement and **Y** puts it back. Both need operator permissions. While a hologram is out, the same keys undo and redo edits to it.

Undo puts back every block the placement changed, including blocks that Carve cleared. Redo places the same painted blocks again. Holes changed nothing, so undo leaves them alone. If a block nearby broke because its support went, such as a torch on a carved wall or sand above a hole, undo puts that back too. It leaves the spot alone if you've built something there since.

Undo doesn't restore the contents of chests or other block entities, and it doesn't remove items that dropped. Be careful placing over them.

On a server without the mod, undo can't update the blocks around the ones it restores. A fence beside a restored block keeps the connection it had.

## In version 1

Press **Place** in the menu to show the hologram where you're looking. It follows your view until you lock it with **K**, and you can't resize it in the world.

| Key | Action |
|---|---|
| Enter | Place it |
| R | Rotate by 90° |
| Page Up / Page Down | Move it |
| K | Lock or unlock the position and direction |
| Backspace | Cancel |
| Z | Undo the last placement |

There's no redo, and on a server without the mod each `/setblock` reply shows in chat.

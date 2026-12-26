Since version 2, the mod has a settings screen. Open it with the cogwheel at the top right of the full menu. On Fabric it's also under the mod's entry in [Mod Menu](https://modrinth.com/mod/modmenu), and on NeoForge under the mod list's Config button.

![The settings screen with the default values for the hologram, editing, on-screen info and the radial menu](images/settings.png)

| Setting | What it does | Default |
|---|---|---|
| Hold time | How long to hold a move or resize key before the number box opens | 3 seconds |
| Bar delay | How long to hold one before its progress bar shows | 0.3 seconds |
| Menu opens | **While held** keeps the menu open while you hold its key. **Toggle** opens it with one press and closes it with another. | While held |
| Ring shape | **Stretched** draws the ring in the middle of the radial menu as an oval with even slices. **Round** draws a circle, whose top and bottom slices are wider than its side ones. | Round |
| Wedge order | Where each wedge of the radial menu goes | |
| Key hints | Lists a shape's keys on screen while you edit it | On |
| Shape info | Shows a shape's kind, size and block counts on screen while you edit it | On |
| Handle size | How big the handles are | 0.25 blocks |
| Pick radius | How close to a handle you must look to grab it | 0.4 blocks |
| Opacity | How solid the hologram's blocks look | 45% |
| Block limit | Shapes with more blocks than this show only their outline. 0 always shows the outline alone. | 30,000 |
| Invert drag scroll | Reverses which way scrolling moves a handle while you drag it | Off |

Warnings and errors show on screen even with Key hints and Shape info off.

**Key binds…** opens the game's key binds screen at the mod's keys. **Reset to defaults** puts every setting back.

Settings are saved in `.minecraft/config/curvegen/settings.json`. The [Blocks tab and paint settings](Painting#saved-between-games) are kept in separate files in the same folder.

# Face Weights

**Face Weights** gives a custom face and its parts the weights of the game face it replaces, fitted to its shape.

![The Face sub-tab](images/face-weights/panel.png)

It reads the game's faces from your own FFXIV install. It never changes the game, and the add-on includes none of its faces.

1. Import the face with all its meshes (face, eyes, lashes, teeth, piercings) and leave it where it is.
2. Open **Weights → Face**, in Object or Weight Paint mode.
3. Select the meshes and click **Fill from Selection**. The first time takes a few seconds longer. Fix wrong entries under **Meshes**.
4. Look at the face shown at the top. If it isn't the one your mod replaces, click **Pick** and choose it.
5. Click **Face Weights**.
6. Click through the **Test Poses**, above all **Shut Eyes** and **Talk**. Click **Rest** when you're done.
7. Touch up with **Paint Face Weights**.

If something ends up clearly worse than it was, a warning names it and the test pose to look at.

- **Detect** goes by a name like `c0801f0002` on a mesh or material. Without one it goes by the shape: the race is then usually right, the face number often isn't.
- **Keep the game's UV layout:** the face is matched to the game's through its UVs, which works best around the mouth. Any UV map on the mesh will do. A face with other UVs is matched by its shape. The same goes for a separate mesh lining the mouth.
- **Joined meshes work too:** eyes, lashes or teeth joined into the face mesh are recognized as long as they kept their own materials. Hair or a body joined into it keeps its weights.
- **No armature needed:** without one, Magic Fit makes an armature named "Face Skeleton".
- All bone weights are replaced except [locked groups](Glossary#locked-groups).

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Close Eyes** | on | Fits the lids so they just meet when the eyes shut. |
| **Match Neck** | on | Moves the edge of the neck onto the game face's and gives it the game's normals and weights, so no seam shows. |
| **Max Groups** | 8 | The most bones a point can follow. FFXIV allows 8. |

| Under Meshes | What goes there |
| --- | --- |
| **Face** | The mesh with the skin and lips. |
| **Eyeballs** | The eyeballs, one mesh. The lids are fitted to them. |
| **Lashes** | Lashes and tear lines. |
| **Mouth** | Teeth, gums, tongue. |
| **Other Parts** | Brows, makeup, piercings, horns, ears, beards. |

With **Face** set, only the listed meshes are weighted. With it empty, the selected ones are.

## Face Repairs

Fix one thing and leave the rest alone. With meshes listed, they work on the listed ones that are selected, or on all if none is.

| Button | What it does |
| --- | --- |
| **Fix Eyelids** | Weights the area around the eyes so the lids meet, with the lashes. |
| **Snap Lashes** | Moves the lashes onto the lids and makes them follow. **Lash Lift** sets how far out they sit: raise it a little if the lid pokes through. |
| **Fix Mouth** | Weights the lips and the inside of the mouth. |
| **Attach Parts** | Makes the parts follow the face, without changing the face. |
| **Match Neck** | The same as the setting above, on its own. |

## If it doesn't work

- **"FFXIV wasn't found"** → click **Set the Game Folder** and pick the folder with `game` and `boot` in it.
- **"No name like c0801f0002 among the meshes, so the face was matched by its shape"** → check the face number. If it's wrong, click **Pick** and choose the face your mod replaces.
- **"'...' isn't where the face of ... is"** → set the skin mesh as **Face**, put the face back where it was imported, or **Pick** the right face.
- **Face moves oddly in game** → the wrong face was used. **Pick** the one in the mod's file name.
- **"... was read from TexTools mods in the game's files"** → turn the mod off in TexTools, then click **Read the Game's Faces Again** in [Magic Fit's preferences](Installation-and-Setup#preferences).
- **Eyeballs poke through shut lids** → set the **Eyeballs** mesh and click **Face Weights** again.
- **"The left eyeball comes through the skin around the eye when it looks aside"** → move the eyeballs back by the amount it gives, then click **Face Weights** again.
- **"The face's UVs aren't laid out like the game's, so it was matched by its shape"** → look at the **Talk** and **Shut Eyes** test poses and touch up with the brush. If you have a version of the face with the game's UVs, add them as another UV map and click **Face Weights** again.
- **"'...' tears more than before in the ... test pose"** → look at that **Test Pose**. If it was better before, undo with **Ctrl+Z**. Otherwise touch it up with the brush.
- **"The left eyeball shows past the shut lids from below more than before"** → look at the **Shut Eyes** test pose from there. Undo with **Ctrl+Z**, or touch up the lids with the brush.
- **"No gap between the lips was found"** → look at the **Talk** test pose and touch up the mouth with the brush.
- **"'...' is selected but not under Meshes, so not weighted"** → add it under **Meshes** if it's part of the face. Otherwise ignore this.
- **"Left out '...': weighted to bones the face doesn't use"** → fine for hair and body meshes. A face part goes under **Lashes** or **Mouth**, or needs its old weights removed.
- **"Armature '...' shows its rest position"** → select the armature and set **Pose Position** in its Data properties.

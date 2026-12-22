# Face Weights

**Face Weights** gives a custom face and its parts the weights of the game face it replaces, fitted to its shape.

![The Face sub-tab](images/face-weights/panel.png)

It reads the game's faces from your own FFXIV install (read-only; the add-on includes none of the game's data).

1. Import the face mod with all its meshes (face, eyes, lashes, teeth, piercings).
2. Open **Weights** → **Face**.
3. **Game Face**: leave on **Detect**, or **Pick** the face your mod replaces.
4. Select the meshes and click **Fill from Selection**; fix any wrong entry under **Meshes**.
5. Click **Face Weights**.
6. Check it with the **Test Poses** (Blink, Shut Eyes, Talk, ...); **Rest** resets.
7. Touch up with **Paint Face Weights** in the **Face Brush** panel.

| Setting | What it does |
| --- | --- |
| **Meshes** | Face, Eyeballs, Lashes, Mouth, Other Parts. Unlisted parts aren't weighted. |
| **Close Eyes** | Lids just meet when the eyes shut. |
| **Match Neck** | Neck opening matches the body, no seam. |
| **Face Repairs** | Fix one thing only: **Fix Eyelids**, **Snap Lashes**, **Fix Mouth**, **Attach Parts**, **Match Neck**. |

Face Weights replaces all bone weights except [locked groups](Glossary#locked-groups). **Current Group** limits only the brush; the button always gives all weights.

## If it doesn't work

- **"FFXIV wasn't found"** → click **Set the Game Folder** (the folder with `game` and `boot`).
- **Warning about a mod's face** → turn the mod off in TexTools, click **Read the Game's Faces Again**.
- **Face moves oddly** → wrong **Game Face**; use the one in the mod's file name.
- **Eyeballs poke through shut lids** → set the **Eyeballs** mesh.
- **"No gap between the lips was found"** → the mouth was fitted along the deepest crease near the game's lips: check it in the **Talk** test pose and touch it up with the Face Brush.

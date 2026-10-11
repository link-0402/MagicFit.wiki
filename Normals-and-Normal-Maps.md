# Normals and Normal Maps

These two tools fix shading problems: dark spots and pinches on a mesh, and hard lines along texture seams. Both are on the **Normals** sub-tab of the **Mesh Repair** tab.

A *normal* is the direction a point of the mesh faces. Blender uses it to decide how light hits the surface. Bad normals show as dark patches, pinches or visible seams in the shading. See the [Glossary](Glossary#normals).

## Smooth Normals

Smooth Normals gives meshes clean, even shading that ignores UV seams, part borders and faces that point the other way. It works on any selected meshes, rebuilt or not, and processes them together. [Rebuild Mesh](Rebuild-Mesh) uses it when **Afterwards: Smooth Normals** is on.

![The Normals sub-tab with the Smooth Normals panel and its button](images/normals-and-normal-maps/smooth-normals.png)

### Why not Blender's own tools?

Blender's *Recalculate Outside* and *Set from Faces* often fail on game cloth. Strings, straps and seam strips meet the panels at awkward junctions, and some regions face the other way. The average then mixes faces of different sheets or cancels them out.

### Step by step

1. Select the meshes in Object Mode.
2. Open the **Mesh Repair** tab and its **Normals** sub-tab.
3. Set **Smooth Angle** and **Blur** if you want to change them.
4. Turn on **Fix Flipped Faces** only if you need it (see Settings).
5. Click **Smooth Normals**.

### What you get

- Shading is smooth across UV seams and part borders.
- Face directions never change, so what you see from outside and from inside stays exactly the same.
- Hard edges stay hard. The optional blur never crosses them.

### Settings

| Setting | What it does |
| --- | --- |
| **Smooth Angle** | Faces join into one smooth group when the angle between them is below this. |
| **Blur** | Number of extra smoothing passes. They soften lumpy, decimated surfaces. Hard edges are never blurred across. |
| **Fix Flipped Faces** | Also flips tiny stray groups of faces that face against their surroundings (off by default). Larger inward-facing regions, like seam allowances or the insides of straps, are usually meant to be seen from inside and are left alone. |

### Tips

- Turn **Smooth Normals** off in Rebuild Mesh for hair and for anything with hand-edited normals.

<details>
<summary>Behind the scenes (optional reading)</summary>

Smooth Normals works like this:

- It welds points by position, so UV seams and part borders don't show in the shading.
- It groups the faces around each point. Faces join across an edge when their angle is below **Smooth Angle**, measured after aligning faces that point the other way.
- It averages each group, weighted by corner angles.
- Optionally it blurs the result (**Blur** passes).

It never changes face winding (the order of a face's corners, which decides its front side).

</details>

## Normal Map Seams

Normal maps are textures that fake small bumps. Use this tool when you see hard lines along UV seams in Material Preview or in game, most visibly on glossy materials. It finds normal maps that are the wrong style for Blender and FFXIV.

Recalculating or smoothing the normals does not help here, because the mesh normals are fine. The problem is in the texture.

![The Normal Map Seams panel with the Check and Fix buttons](images/normals-and-normal-maps/normal-map-seams.png)

### DirectX or OpenGL: what this means

Normal maps come in two styles, depending on which way the green color channel points.

- **OpenGL style** (green points up): used by Blender and FFXIV.
- **DirectX style** (green points down): used by most other engines, Unreal among them.

Textures ported from those games keep their style, so the bumps are lit the wrong way along the texture's height. Inside one UV island this looks only slightly off. Where two islands meet whose UVs are turned differently, the two sides disagree. Reflections then break along the seam. A UV island is one flat piece of the texture layout (see [UVs and Textures](UVs-and-Textures)).

### Before you start

- Select the meshes with the suspect materials.
- The tool reads Image Texture nodes that feed a *Normal Map* node set to Tangent Space, as in XIV Instant Edit's material previews.

### Step by step

1. Open the **Mesh Repair** tab's **Normals** sub-tab and find **Normal Map Seams** under **Smooth Normals**.
2. Click **Check**.
3. Read the report for each map (see below).
4. If a map says green points down, click **Fix**.
5. Optional: press **F9** after **Fix** and turn on **Also Unclear Ones**, to flip the maps the check could not judge.
6. Fix the game texture too (see [Fix the texture for the game](#fix-the-texture-for-the-game)).

### What the report says

**Check** compares the two sides of every UV seam, once with the map as it is and once with green flipped. For each map it reports one of these:

- *green points up, fine*.
- *green points down (DirectX style)*, with how much better the seams fit with green flipped.
- *no UV seams to compare*, *too few UV seams to tell* or *can't tell*. The map's islands don't touch each other, or the map is flat.

### Settings and buttons

| Setting | What it does |
| --- | --- |
| **Check** | Reads the normal maps in the selected meshes' materials and reports their style. Changes nothing. |
| **Fix** | Runs the check, then replaces every map whose green points down with a flipped copy named `<name>_green_up`. The copy is saved as PNG next to the original file when there is one. Otherwise it is packed into the .blend. The original image stays in the file. **Ctrl Z** undoes the fix. |
| **Also Unclear Ones** | Appears after **Fix** (press **F9**). Flips the maps the check can't judge as well, for example the remaining textures of a port whose other maps point down. |
| **From File** | Checks an image file instead of the materials' normal maps. See below. |

### Checking the game's own texture (From File)

The normal map Instant Edit loads into Blender can differ from the one the game actually uses. To judge what the game shows, use **From File** and pick the mod's own normal texture: the `.tex` file from the mod's folder, or a PNG or DDS exported from Penumbra. All of the game's texture formats are read, compressed ones (BC1 to BC7) included.

- The file is read on the faces of the active object's active material. It uses the UV map of that material's Normal Map node, or the mesh's render UV map. The panel shows which material.
- **Fix** then saves a flipped copy next to the file and leaves the materials in Blender as they are.
- For a `.tex`, the copy is `<name>_green_up.tex`, with as many mip levels (smaller copies of the texture) as the original. It is ready to use in the mod in place of it.
- It is uncompressed, because Blender can't compress textures. It is about four times the size of a BC7 file. Penumbra's Advanced Editing window can compress it.
- For other files the copy is `<name>_green_up.png`.
- Clear the field to check the materials again.

### Fix the texture for the game

**Fix** only changes the texture inside Blender. The game still uses the mod's own texture, so flip green there too. Pick one way:

- **In Penumbra:** open the texture in the Advanced Editing window's Textures tab. Set the color matrix so that green becomes 1 − green: use −1 for green to green, and 1 as green's constant. Then save the texture as BC7.
- **Or** pick the mod's `.tex` under **From File** and run **Fix**. It saves `<name>_green_up.tex` next to it.

After a fix, leave Transfer Texture's **Green Points Down** off for these maps (see [UVs and Textures](UVs-and-Textures#transfer-texture)).

## If it doesn't work

- **Lines along UV seams remain after Smooth Normals** → the cause is likely a DirectX-style normal map, not the mesh → run **Check** under **Normal Map Seams**.
- **The report says "no UV seams to compare"** → the map's islands don't touch, or the map is flat → use **From File** with the real game texture, or flip it with **Also Unclear Ones** if your other maps need it.
- **The materials show no normal maps** → the tool reads only Image Texture nodes feeding a Tangent Space Normal Map node → set the material up that way, or use **From File**.

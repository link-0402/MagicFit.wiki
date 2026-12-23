# Normals and Normal Maps

Fix shading problems on **Mesh Repair → Normals**: dark spots and pinches come from the mesh's [normals](Glossary#normals), hard lines along UV seams often from the normal map.

## Smooth Normals

Gives clean, even shading that ignores UV seams and part borders.

![The Smooth Normals panel](images/normals-and-normal-maps/smooth-normals.png)

1. In Object Mode, select all parts that touch each other, so no line shows between them.
2. Click **Smooth Normals** (with meshes selected, **Smooth N Objects**).

Hard edges and custom normals are replaced: **don't use it on hair or hand-edited normals.**

| Setting | Default | What it does |
| --- | --- | --- |
| **Smooth Angle** | 80° | Faces that meet more sharply than this keep a hard edge. |
| **Blur** | 1 | Extra passes to soften lumpy surfaces. High values also soften real wrinkles. |
| **Fix Flipped Faces** | off | Turns tiny groups of faces that point the wrong way (holes in game). |

Lines remain? Run **Check** below; it's likely the texture.

## Normal Map Seams

Hard lines along UV seams often come from a normal map made for another engine, with its green channel upside down (DirectX style). This finds and fixes such maps.

![The Normal Map Seams panel](images/normals-and-normal-maps/normal-map-seams.png)

1. In Object Mode, select all meshes that use the map and click **Check**.
2. If a map says green points down, click **Fix**. The materials then use a corrected copy, saved as `<name>_green_up.png` next to the original.
3. Fix the game's texture too: pick the mod's `.tex` under **From File**, with the right mesh and material active, and click **Fix**. It saves `<name>_green_up.tex` next to it; put that in your mod in place of the original.

- **From File** replaces the check of the materials' own maps. Clear the field to check those again.
- A map packed into the .blend has no file to sit next to: its corrected copy is packed too.
- The fixed `.tex` is uncompressed. Penumbra can compress it.
- After fixing, leave **Green Points Down** off in [Transfer Texture](UVs-and-Textures#transfer-texture).

### If it doesn't work

- **"no UV seams to compare"**, **"too few UV seams to tell"** or **"can't tell, both ways fit alike"** → select more meshes that use the map. If other maps from the same source point down, click **Fix**, press **F9** and turn on **Also Unclear Ones**.
- **"No normal maps found"** → the material needs an Image Texture node feeding a Normal Map node set to Tangent Space. Or pick the texture under **From File**.

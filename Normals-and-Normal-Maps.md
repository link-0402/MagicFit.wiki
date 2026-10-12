# Normals and Normal Maps

Fix shading problems: dark spots and pinches ([normals](Glossary#normals)), and hard lines along UV seams (normal maps). Both are on **Mesh Repair** > **Normals**.

## Smooth Normals

Gives clean, even shading that ignores UV seams and part borders.

![The Smooth Normals panel](images/normals-and-normal-maps/smooth-normals.png)

1. Select the meshes in Object Mode.
2. Click **Smooth Normals**.

| Setting | What it does |
| --- | --- |
| **Smooth Angle** | Faces below this angle shade as one. |
| **Blur** | Extra passes to soften lumpy surfaces. |
| **Fix Flipped Faces** | Flips tiny stray backwards patches. |

Don't use it on hair or hand-edited normals.

## Normal Map Seams

Finds DirectX-style normal maps (green points down), which cause hard lines along UV seams. Blender and FFXIV need green up.

![The Normal Map Seams panel](images/normals-and-normal-maps/normal-map-seams.png)

1. Select the meshes and click **Check**.
2. If a map says green points down, click **Fix** (makes a `<name>_green_up` copy).
3. Fix the game texture too: pick the mod's `.tex` under **From File** and click **Fix**, or flip green in Penumbra's Advanced Editing.

After fixing, leave Transfer Texture's **Green Points Down** off ([UVs and Textures](UVs-and-Textures)).

- **Lines remain after Smooth Normals** → run **Check**; it's likely the texture.
- **"No UV seams to compare"** → use **From File**, or press **F9** after **Fix** and turn on **Also Unclear Ones**.
- **No normal maps found** → the material needs an Image Texture feeding a Tangent Space Normal Map node, or use **From File**.

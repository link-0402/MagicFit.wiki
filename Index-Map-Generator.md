# Index Map Generator

Paints the `_id` index texture that Dawntrail colorsets use, from your [UV map](Glossary#uv-map). It tells the game which colorset row each part of the mesh uses. Open it on **Mesh Repair → UV → Index Map Generator**.

![The Index Map Generator panel](images/index-map-generator/panel.png)

## Automatic

1. Select the meshes.
2. Leave **Rows** on **Automatic** and pick **Detect**: **UV Islands** for a row per island, or **Texture** for a row per color of the base texture (open it in the field, as PNG).
3. Set the **Size** and, under **Save To**, a PNG file or folder.
4. Click **Generate Index Map**.
5. Import the PNG into your mod as the `_id` texture. It isn't put into Blender's material.

Rows go to the largest areas first: 1A, 2A, 2B, 3A and so on. Row 1B is what the empty parts of the texture read as, so it's left out. With **Texture**, the result box lists each row's average color, so you can match the rows in the colorset.

## Manual

1. Set **Rows** to **Manual** and enter Edit Mode.
2. Select faces, pick a row and click **Assign**. Repeat for the other rows. **Remove** takes a row off again.
3. Click **Fill Unassigned** to give the rest the rows **Automatic** would pick. Faces left without a row become 1B.
4. Click **Generate Index Map** and go on with step 5 above.

The list shows each row in use. Its arrow selects the row's faces (in Edit Mode), its **X** takes the row off all of them.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Max Rows** | 31 | The most rows to use. Beyond that, the most alike share one. |
| **Match Similar Shapes** (UV Islands) | off | Islands of the same shape and size share a row. **Shape Tolerance** sets how alike they must be. |
| **Color Tolerance** (Texture) | 12 | How different two colors must be to get their own rows. Higher gives fewer rows. |
| **Detail Size** (Texture) | 0.4% | Color areas narrower than this share of the texture (about 4 px at 1024), such as stitching, join what's around them. |
| **Whole Islands** (Texture) | off | Each island gets one row, by its main color. |
| **Padding** | 4 px | Extends each island a little, so nothing else shows at its border. |
| **Save To** | empty | PNG file or folder. Empty keeps the image in the .blend: save it from the Image Editor. |

## If it doesn't work

- **Generate Index Map is gray** → with **Texture**, open the base texture in the field first.
- **Assign is gray, or says "No faces selected"** → enter Edit Mode and select faces.
- **Too many or too few rows** → change **Color Tolerance** (Texture), turn on **Match Similar Shapes** (UV Islands), or lower **Max Rows**.
- **Stitching gets its own row** → raise **Detail Size**.
- **Two islands always share a row** → they're stacked on the same spot of the texture, so they can't differ.
- **Row groups from the old XIV Index Map Generator** (`UV_Group`) → set **Rows** to **Manual** and click **Convert Old Row Groups** in Object Mode.

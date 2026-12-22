# UVs and Textures

Tools for the [UV map](Glossary#uv-map), on **Mesh Repair** > **UV**.

![The UV sub-tab](images/uvs-and-textures/uv-subtab.png)

## Rebuild UVs

Makes a clean layout with no overlaps. The old one is kept as **Old UVs**.

1. Select the meshes in Object Mode.
2. Click **Rebuild UVs**.

| Setting | What it does |
| --- | --- |
| **Use Old Islands** | Cuts along the old island borders. |
| **Use Marked Seams** | Also cuts along edges marked as seams (**Mark Seam** in Edit Mode). Off: marked seams are replaced. |
| **Cut Sharp Edges** | Also cuts creases sharper than **Sharp Angle**. |
| **Keep Orientation** | Keeps islands turned as before (easier texture transfer). |
| **Margin** | Gap between islands. |

## Transfer Texture

Moves a texture made for **Old UVs** onto the new layout, saved as `<name>_newuv.png`.

1. Run **Rebuild UVs** first.
2. Pick the texture (PNG) and its **Type**: **Diffuse or Mask**, **Index / ID**, or **Normal Map**.
3. Click **Transfer Texture**, then import the PNG back as `.tex`.

For DirectX-style normal maps, turn on **Green Points Down** ([Normals and Normal Maps](Normals-and-Normal-Maps)).

## Resize Canvas

Moves the UVs to match a texture whose canvas was cropped or extended.

1. Enter **Old Size** and **New Size** in pixels.
2. Pick the same **Anchor** (and **Offset**, if any) you used in the image editor.
3. Click **Resize UV Canvas**.

- **Transfer Texture fails** → no **Old UVs** layer; run **Rebuild UVs** first.
- **Only part changed in Resize Canvas** → turn off **Only Selected Faces**.

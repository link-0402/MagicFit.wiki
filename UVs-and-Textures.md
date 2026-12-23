# UVs and Textures

Tools for the [UV map](Glossary#uv-map), on **Mesh Repair → UV**. The [Index Map Generator](Index-Map-Generator) is there too.

![The UV sub-tab](images/uvs-and-textures/uv-subtab.png)

## Rebuild UVs

Makes a clean layout without overlaps and keeps the old one as **Old UVs**.

1. In Object Mode, select all meshes that share a texture, so they're packed into one layout.
2. Click **Rebuild UVs**.
3. Move the texture to the new layout with [Transfer Texture](#transfer-texture).

| Setting | Default | What it does |
| --- | --- | --- |
| **Use Old Islands** | on | Cuts along the borders of the old islands. |
| **Use Marked Seams** | off | Also cuts along edges you marked with **Mark Seam**. Off, your marks are replaced. |
| **Cut Sharp Edges** | off | Also cuts creases sharper than **Sharp Angle** (60°). |
| **Keep Orientation** | on | Keeps islands turned as before. |
| **Margin** | 0.004 | Gap between islands, as a share of the texture's size: about 8 px at 2048. |

**Old UVs** always holds the layout from before the first **Rebuild UVs**. To start over from the current one, delete it in **Properties → Data → UV Maps**.

## Transfer Texture

Moves a texture made for **Old UVs** onto the new layout.

1. In Object Mode, select the same meshes as for **Rebuild UVs**.
2. Open **Transfer Texture**, pick the texture (as PNG) and its **Type**: **Diffuse or Mask**, **Index / ID** or **Normal Map**.
3. Click **Transfer Texture**. The new one is saved next to the old one as `<name>_newuv.png`.
4. Import that PNG into your mod. The material in Blender still uses the old texture.

- **Green Points Down** (Normal Map): turn it on for [DirectX-style normal maps](Normals-and-Normal-Maps#normal-map-seams).
- **Padding** (3 px) extends each island a little, so no lines show at its border.
- A texture packed into the .blend has no file to sit next to: save the result from the Image Editor.

## Resize Canvas

Moves the UVs to match a texture whose canvas was cropped or extended. A texture that was only scaled needs no change.

1. In Object Mode, select the meshes.
2. Open **Resize Canvas** and enter **Old Size** and **New Size** in pixels.
3. Pick the same **Anchor** (and **Offset**, if any) as in the image editor.
4. Click **Resize UV Canvas** once: every click moves the UVs again.

- **From Selection** sets the anchor and offset to crop at the faces selected in Edit Mode. Set **Old Size** first.
- **Only Selected Faces** moves only the faces selected in Edit Mode.
- It changes the active UV map only.

## If it doesn't work

- **Transfer Texture is gray** → pick a texture, and select only meshes that went through **Rebuild UVs**, in Object Mode.
- **"Texture transfer failed"** → the reason follows; often the image file is missing. Convert a `.tex` to PNG first.
- **Only a part moved in Resize Canvas** → turn off **Only Selected Faces**.

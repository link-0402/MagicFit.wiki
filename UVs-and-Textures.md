# UVs and Textures

These tools fix the way a texture image wraps around a mesh. The wrapping is called the *UV map* (see the [Glossary](Glossary#uv-map)). Each piece of the mesh is laid flat as an *island* on the texture image. You can rebuild that layout, move an old texture onto the new layout, or follow a texture that was cropped.

All three tools are on the **UV** sub-tab of the **Mesh Repair** tab. [Rebuild Mesh](Rebuild-Mesh) can also run Rebuild UVs for you with **Afterwards: Rebuild UVs**.

![The UV sub-tab with the Rebuild UVs, Transfer Texture and Resize Canvas panels](images/uvs-and-textures/uv-subtab.png)

## Rebuild UVs

Rebuild UVs replaces the UVs of the selected meshes with a clean layout without overlaps. Use it when islands overlap, or when a decimated or ported mesh has a broken, cluttered layout.

The previous UVs are kept in a layer named **Old UVs**. Transfer Texture reads that layer. The MDL exporter ignores it. Delete it once you no longer need it.

### Why not Smart UV Project?

Blender's Smart UV Project cuts by face angle, so on ruched (gathered) cloth every wrinkle becomes a seam. Plain Unwrap needs seams you place yourself, and a rebuilt mesh is welded into one surface. Rebuild UVs places the seams from the model's structure instead.

### Step by step

1. In Object Mode, select the meshes.
2. Open the **Mesh Repair** tab's **UV** sub-tab.
3. Set the options in **Rebuild UVs** (see Settings).
4. Click **Rebuild UVs**.

### What you get

- A new layout with no overlapping islands and equal detail across the texture.
- The old layout in the **Old UVs** layer, ready for Transfer Texture.

### Settings

| Setting | What it does |
| --- | --- |
| **Use Old Islands** | Cuts seams along the borders of the old UV islands. Usually these are the original pattern pieces, whose outline is fine even when their layout isn't. |
| **Cut Sharp Edges** | Also cuts along creases sharper than **Sharp Angle**. |
| **Sharp Angle** | The crease angle used by **Cut Sharp Edges**. |
| **Keep Orientation** | Turns each island the way it was in the old UVs and packs it without rotating. Textures and normal maps are then easy to transfer. |
| **Margin** | The gap between islands. |

<details>
<summary>Behind the scenes (optional reading)</summary>

1. **Seams** go along the old UV island borders (**Use Old Islands**), along junctions of three or more sheets, along borders between parts or materials, and along changes of face direction. **Cut Sharp Edges** adds creases sharper than its **Sharp Angle**.
2. **Disk shapes:** rings and tubes get the shortest cut joining their borders. Closed pieces get a slit. Anything else that can't be flattened is split until it can.
3. **Unwrap** with Blender's *Minimum Stretch* unwrapper. Then narrow bridges the first unwrap reveals are cut, and thin strips far longer than the panels are split so they pack well.
4. **Pack** with equal texel density (the same pixels per surface area) and **Margin** between islands. With **Keep Orientation**, each island is turned the way it was in the old UVs and packed without rotating.

On the test dress, 55 overlapping islands using 20% of the texture (12.9% of it claimed twice) become 97 islands using 50%, with no overlap.

</details>

## Transfer Texture

After you rebuild the UVs, the old texture no longer fits. Transfer Texture moves a texture painted for the old UVs (the **Old UVs** layer) onto the current layout. It saves the result as `<name>_newuv.png` next to the original file.

### Before you start

- Run **Rebuild UVs** first, so the mesh has an **Old UVs** layer.
- Export the textures from Penumbra or TexTools as PNG.

### Step by step

1. On the **UV** sub-tab, open **Transfer Texture**.
2. Pick the texture image.
3. Choose the **Type** that fits the texture (see below).
4. Set **Padding**.
5. Click **Transfer Texture**.
6. Import the resulting PNG back as a `.tex` in TexTools or Penumbra.

### Settings

| Setting | What it does |
| --- | --- |
| **Diffuse or Mask** | Smooth (bilinear) resampling. For color and mask textures. |
| **Index / ID** | Nearest resampling, so `_id` colorset indices are never blended. |
| **Normal Map** | The R and G channels (the tangent direction) are turned with each island. B and A, which FFXIV uses for other data, are copied unchanged. |
| **Green Points Down** | Shown for **Normal Map**. Turn it on for DirectX-style maps. It only matters for islands that were turned. See [Normals and Normal Maps](Normals-and-Normal-Maps#normal-map-seams). |
| **Padding** | Pixels added around each island so filtering doesn't pull in the background. |

## Resize Canvas

When a texture's canvas was cropped or extended in an image editor, its pixels didn't change. They only moved. Resize Canvas moves the active UV map the same way, so every face keeps showing the same pixels.

### Step by step

1. On the **UV** sub-tab, open **Resize Canvas**.
2. Enter **Old Size** and **New Size** (X and Y): the texture before and after, in pixels.
3. Pick the **Anchor**: where the new canvas sits on the old one. Use the same anchor as in the image editor's canvas size dialog.
4. Optional: set **Offset X** and **Y**, an extra shift in pixels to the right and down. With the top-left anchor, it is the top-left corner of a crop rectangle. **From Selection** sets it to the top-left corner of the selected UVs.
5. In Edit Mode, turn on **Only Selected Faces** to limit it to the selection. Otherwise whole meshes change.
6. Click **Resize UV Canvas**.

### What you get

- The line above the button shows the resulting scale and crop position. It is exact for any anchor or offset.
- It works on several objects at once, in Object Mode and Edit Mode.

## If it doesn't work

- **Transfer Texture does nothing useful, or the result is wrong** → the mesh has no **Old UVs** layer → run **Rebuild UVs** first (or Rebuild Mesh with **Afterwards: Rebuild UVs**).
- **Normal map looks wrong after transfer** → the map style does not match the **Green Points Down** setting → see [Normals and Normal Maps](Normals-and-Normal-Maps#normal-map-seams).
- **Only part of the mesh changed in Resize Canvas** → **Only Selected Faces** is on in Edit Mode → turn it off, or select everything.

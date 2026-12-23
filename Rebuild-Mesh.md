# Rebuild Mesh

**Rebuild Mesh** replaces a messy or too dense mesh with a clean one that keeps its borders, creases, seams and every small part. It only works on Windows.

![A piece of cloth with messy triangles, rebuilt and decimated to half of them](images/before-after.jpg)

![The Mesh Rebuild sub-tab](images/rebuild-mesh/panel.png)

1. In Object Mode, select every part of the outfit that touches another, so shared edges stay lined up.
2. Open **Mesh Repair → Mesh Rebuild**. To see what's wrong with the meshes first, click **Analyze**.
3. Pick a **Method**: **Rebuild** for messy meshes, **Decimate** for clean ones that are only too dense.
4. Set **Triangles**: how many the new mesh gets, compared to the original. The panel shows the numbers.
5. Click **Rebuild** (or **Decimate**) and wait: Blender shows the progress in the status bar. **Esc** cancels.
6. Not happy? Click **Restore Original** first, then try other settings. Otherwise you'd rebuild the rebuilt mesh.

- **Carried over:** names, modifiers, weights, UVs, shape keys, vertex colors and materials.
- **Not carried over:** quads (the new mesh is all triangles), marked seams, sharp marks and creases, and drivers on shape keys. Hard shading does stay.
- **The kept original** stays in the .blend and makes it bigger, until you click **Discard Original** under **Advanced**.
- **The report** says about how many vertices the game model will get. The game's limit is 65,535 per mesh.

| Setting | Default | What it does |
| --- | --- | --- |
| **Method** | Rebuild | **Rebuild** makes new, evenly shaped triangles. **Decimate** only removes some and stays closer to the original. Unlike Blender's Decimate modifier, it keeps the shading and seams. |
| **Triangles** | 50% | Triangles of the new mesh, compared to the original. Lower smooths out fine detail, but no part gets lost. Above 100% adds some (Rebuild only). |
| **Smooth Normals** | Auto | Runs [Smooth Normals](Normals-and-Normal-Maps) afterward. **Auto** only does it for meshes whose normals are broken. Pick **Off** for hair or hand-edited normals. |
| **Rebuild UVs** | off | Also makes [new UVs](UVs-and-Textures). |

The gear buttons open the settings of those two.

| Setting (Advanced) | Default | What it does |
| --- | --- | --- |
| **UV Seams**, **Color Seams** | on | Keeps the borders of UV islands and vertex colors as edges. |
| **Original Mesh** | on | Keeps the old mesh for **Restore Original**. |
| **Hidden Layers** | off | Deletes under-layers nobody sees. Leave it off for lace and see-through fabric. |
| **Fragments** | 3 | Deletes loose debris of at most this many triangles and hardly any area. |
| **Merge Distance** | 0.00001 m (0.01 mm) | Points closer than this count as one. The tools on **Normals** and **UV** use it too. |
| **Max Weights** | 0 | The most bones a point can follow; FFXIV allows 8. 0 keeps the original's number. |

![Under-layer kept vs. Hidden Layers removed](images/hidden-layers.jpg)

## If it doesn't work

- **Restore Original is gray** → select the rebuilt mesh in Object Mode. It only works if **Original Mesh** was on when you rebuilt it.
- **Folds or small parts look coarse, or studs turn pointed** → raise **Triangles**, or do those pieces on their own with a higher number.
- **"More triangles than asked for"** → fewer would have changed the shape too much. Keep the result.
- **"... of the surface is a hidden under-layer"** → click **Restore Original**, turn on **Hidden Layers** and rebuild, unless the fabric is see-through.
- **"... over the game's limit of 65,535 per mesh"** → lower **Triangles**, or split the mesh.
- **"Decimate takes nothing away at 100% or more"** → set **Triangles** below 100%.
- **"... is entirely hidden or debris, left unchanged"** → turn **Hidden Layers** off or lower **Fragments**.

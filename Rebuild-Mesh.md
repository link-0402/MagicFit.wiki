# Rebuild Mesh

Replaces a messy decimated or ported mesh with a clean one of even triangles, keeping borders, seams and thin straps.

![Before and after](images/before-after.jpg)

![The Mesh Rebuild sub-tab](images/rebuild-mesh/panel.png)

1. In Object Mode, select every outfit part that touches another (so shared edges stay lined up).
2. Open **Mesh Repair** > **Mesh Rebuild**. Optional: click **Analyze** to list problems.
3. Click **Rebuild**. It runs in the background; **Esc** cancels.

Names, modifiers, weights, UVs, shape keys and materials carry over. **Restore Original** swaps the old mesh back; **Discard Original** deletes it.

| Setting | What it does |
| --- | --- |
| **Density** | How fine the new mesh is; 1.0 is about the original triangle count. |
| **Remove Hidden Layers** | Deletes unseen under-layers. Off for lace or see-through fabric. |
| **Preserve: Sharp Edges** | Keeps hard creases as edges, for hard-surface models. Off for cloth: the folded rims of thin closed cloth (bras, straps) are kept anyway. |
| **Afterwards: Smooth Normals** | Runs [Smooth Normals](Normals-and-Normal-Maps). Off for hair or hand-edited normals. |
| **Afterwards: Rebuild UVs** | Runs [Rebuild UVs](UVs-and-Textures). Off keeps the old layout. |
| **Output: Keep Original** | Keeps the old mesh so you can restore it. |
| **Cleanup: Merge Distance** | Points closer count as one; also used by the [Index Map Generator](Index-Map-Generator). |

![Under-layer kept vs. Remove Hidden Layers](images/hidden-layers.jpg)

## If it doesn't work

- **Under-layer edges show through in Edit Mode** → turn on **Remove Hidden Layers**.
- **Holes in lace after removing layers** → turn **Remove Hidden Layers** off.
- **Want the old mesh back** → **Restore Original** (needs **Keep Original**).

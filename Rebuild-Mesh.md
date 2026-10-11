# Rebuild Mesh

Rebuild Mesh replaces a messy, broken-up mesh with a clean one made of even triangles. Use it on clothing that was shrunk with a decimator or ported from another game. You see it as lumpy shading, thin sliver triangles, and edges that show through the cloth.

It keeps the borders, seams and thin strips (such as straps and strings) of the original.

![Before and after a rebuild](images/before-after.jpg)

![The Mesh Rebuild sub-tab with its settings and the Rebuild button](images/rebuild-mesh/panel.png)

## Before you start

- Stay in Object Mode.
- Select every part of the outfit that touches another part. Their shared edges then stay lined up.
- Optional: click **Analyze** first. It lists what is wrong with the mesh: torn-open edges, UV seams, faces pointing the wrong way, and [hidden layers](#hidden-layers).

## Step by step

1. Open the **Mesh Repair** tab and its **Mesh Rebuild** sub-tab.
2. Select the mesh parts to rebuild.
3. Under **Afterwards**, check **Smooth Normals**. It is on by default. Turn it off for hair or anything with hand-edited normals (see [Normals and Normal Maps](Normals-and-Normal-Maps#smooth-normals)).
4. Turn on **Rebuild UVs** under **Afterwards** if you also want a new texture layout (see [UVs and Textures](UVs-and-Textures#rebuild-uvs)).
5. Click **Rebuild**.

The job runs in the background. The status bar shows its progress. Press **Esc** to cancel. Nothing changes until the new meshes are written.

## What you get

- Each object keeps its name, modifiers, custom properties, weight groups and material slots. Only its mesh data is replaced.
- Borders and junctions where several sheets meet are always kept.
- UVs, colors, normals, weights, shape keys and other data are carried over to the new surface.
- With **Keep Original** on (the default), the old mesh stays in the .blend file as *<mesh> (original)*. See [Restore or discard the original](#restore-or-discard-the-original).
- Rebuilding an already rebuilt object again keeps the first original.

## Restore or discard the original

These two buttons are on the **Mesh Rebuild** sub-tab.

- **Restore Original** swaps the old mesh back in. It sits next to **Analyze**.
- **Discard Original** deletes the saved old mesh once you are happy with the result. It is in the **Output** section.

## Settings

| Setting | What it does |
| --- | --- |
| **Resolution** | **Relative**: **Density** sets how fine the new mesh is. 1.0 aims at the original triangle count and lower is coarser (default 0.6). **Edge Length**: you set a fixed triangle size instead. |
| **Remove Hidden Layers** | Deletes under-layers that can never be seen (off by default). See [Hidden layers](#hidden-layers). |
| **Afterwards: Smooth Normals** | Recalculates the shading direction with the Normals sub-tab (on by default). Off: the original normals are carried over. |
| **Afterwards: Rebuild UVs** | Makes a new texture layout with the UV sub-tab. Off: the original layout is carried over unchanged. |
| **Output: Keep Original** | Keeps the old mesh so you can restore it (default on). |

### Advanced settings

These are in the collapsible **Preserve**, **Cleanup** and **Output** sections.

| Setting | What it does |
| --- | --- |
| **Adaptive Detail**, **Tolerance** | Uses smaller triangles where the new surface would drift from the original by more than **Tolerance**. This helps on wrinkle crests and tight folds. **Tolerance** is a percent of the base triangle size. |
| **Smallest Edge** | Adaptive detail never goes below this share of the base triangle size, or finer than the original's own triangles there. |
| **Iterations** | How many remeshing passes run. 10 is plenty for most meshes. |
| **Preserve: UV Seams**, **Color Seams** | Keep seams as edges, so UVs and colors transfer exactly. |
| **Preserve: Sharp Edges**, **Sharp Angle** | Keep creases as edges. Use for hard-surface models and leave off for cloth. |
| **Preserve: Seam Threshold** | UV or color differences below this are not treated as seams. 0.002 is about 1 pixel on a 512 texture. Decimators leave many tiny UV splits that would otherwise pin points in place. |
| **Preserve: Ignore Tiny Features** | Dissolves seam and crease fragments smaller than the new triangles. It also flips small patches that face the wrong way. Real UV island borders stay. |
| **Preserve: Corner Angle** | Border and seam points that turn sharper than this stay fixed. |
| **Cleanup: Layer Gap** | The largest distance between a surface and the hidden layer under it. 0 means 1% of the selection's size. Only used with **Remove Hidden Layers**. |
| **Cleanup: Merge Distance** | Points closer than this count as one. [Smooth Normals](Normals-and-Normal-Maps#smooth-normals), [Rebuild UVs](UVs-and-Textures#rebuild-uvs) and the [Index Map Generator](Index-Map-Generator) use it too. |
| **Cleanup: Fragments** | Deletes loose pieces with at most this many triangles and practically no area. |
| **Output: Max Weights** | Limits how many bones can pull one point. 0 keeps the same as the original. |

## If it doesn't work

- **Under-layers show through the cloth in Edit Mode** → the model carries a hidden second layer → turn on **Remove Hidden Layers** (not for lace, see below).
- **Holes appear in lace or mesh fabric after removing hidden layers** → the layer below showed through the holes of the outer layer → leave **Remove Hidden Layers** off for see-through textures.
- **Thin triangles remain in a few spots** → very noisy seam networks, such as a junction line that a decimator broke into dashes, leave a few fixed points → the triangles right next to them are the only ones that can stay thin.
- **You changed your mind after rebuilding** → click **Restore Original**. This works only if **Keep Original** was on and you have not clicked **Discard Original**.

## Hidden layers

Some models carry a second copy of a surface a few millimeters under the visible one, facing the same way. It usually comes from simulated cloth thickness or duplicated panels.

You can never see it. The outer layer covers it, and from the inside it is a back face. It still costs triangles, and in Edit Mode its edges show through the cloth.

- **Analyze** reports these layers, and **Rebuild** prints a tip when it finds them.
- With **Remove Hidden Layers** on, they are deleted before rebuilding.
- Keep it off when the outer layer uses see-through textures (lace, mesh fabric), because the layer below shows through the holes.

![Rebuilt with the under-layer kept (its edges show through the shell) and with Remove Hidden Layers](images/hidden-layers.jpg)

## Tips

- Rebuild parts that touch together, so their shared edges stay aligned.
- Keep **Smooth Normals** off for hair and hand-edited normals.
- Keep **Remove Hidden Layers** off for lace.
- Parts made by Instant Edit's *Generate Duplicate with Backfaces* (or any exact duplicate faces) are rebuilt on the new surface in their own object, with their own UVs and flipped facing.

## Behind the scenes

<details>
<summary>Behind the scenes (optional reading)</summary>

**Test numbers.** On the test dress, the defaults give about the original triangle count (60k in, 61k out) in about 12 seconds. The median triangle quality is 0.97 (1.0 is perfectly even). 99% of the original surface lies within about 0.4 mm of the result.

**How it works.**

1. **Heal:** merges split points and removes degenerate faces and zero-area debris. The author's face orientation is kept. Only tiny flipped slivers are fixed.
2. **Find features:** borders, junctions where several sheets meet (the outer cloth, the lining and a seam flange), UV and color seams, borders between the selected objects, changes of face direction and, optionally, sharp creases become *feature curves*. They split the surface into *patches*.
3. **Remesh:** adaptive remeshing with even triangles (split, collapse, flip, relax, project). Feature curves are resampled but never lost. Points are tracked on the surface of their own patch, so they can't jump to a nearby layer. An edge that would join two different curves across a strip is never collapsed, so thin strips survive.
4. **Adapt:** where the new surface deviates from the original by more than the tolerance, triangles get smaller.
5. **Transfer:** every new corner is located on the original surface, on the right side of every seam. UVs, colors, normals, weights, shape keys and other data are interpolated from there.

**Hidden layers.** On the test dress, 46% of the surface is such an under-layer (the front panel, both back halves and the straps). The decision is made per patch, so a string or strap crossing a panel never punches a hole. Where the under-layer stuck out past the outer layer's edge (by about a millimeter on the dress's scalloped rims), that sliver goes too. After removal, the old junction line is marked sharp to keep the original's split normals there.

</details>

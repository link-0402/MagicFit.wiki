# Texture Relax and Close Rips

Two tools on the **Mesh Repair** tab for fixing a mesh after you've moved its points. **Texture Relax** evens out a texture that got stretched. **Close Rips** pulls back together seams that opened.

## Texture Relax

When you reshape a mesh, some triangles stretch and others get squashed, and the texture stretches or squashes along with them. **Texture Relax** slides the points (vertices) under the brush along the surface until the texture looks even again. The shape doesn't change. It needs no body.

![Texture Relax evening out a stretched grid texture](images/texture-relax.gif)

### Before you start

- Select the mesh (one or more) and switch to **Edit Mode** (dropdown at the top left of the 3D Viewport). See the [Glossary](Glossary#modes).
- The mesh needs a UV map, the layout that wraps the texture image around it ([Glossary](Glossary#uv-map)). The brush uses the active one. Meshes without one are skipped.

### Step by step

1. Select the mesh and enter **Edit Mode**.
2. Pick **Texture Relax** in the toolbar, or click **Relax Texture** on the **Mesh Repair** tab's **Texture Relax** sub-tab.
3. Paint over the stretched spots.
4. Go over a spot again to settle it further.

![The Texture Relax sub-tab with the Open Edges choice and the Relax Texture button](images/texture-relax/panel.png)

### What you get

- Areas that are already even don't move, however dense they are. The brush keeps the texture density of the area around the spot.
- Layers close together stay on their own layer.
- Seams stay closed, as in [Body Fit](Body-Fit). X/Y/Z mirror, **Selected Only**, shape keys and armatures work as in Body Fit.
- Across a UV seam, texture density isn't matched, since the UV map doesn't say how the islands compare. Within an island it is.

### Settings

| Setting | What it does |
| --- | --- |
| **Open Edges** | What vertices on the border of the mesh do: **Slide** along the border (default), move **Free**ly, or **Keep** their place. |
| **Radius**, **Strength** | Brush size in pixels, and how much of the remaining way each dab covers. |
| **Falloff: Curve** | The same curves as the other brushes. |
| **Spacing** | Distance between dabs, as a percentage of the radius. |
| **Seam Distance** | Vertices closer than this always move together. |
| **Selected Only** | Only moves selected vertices. Hidden vertices never move. |

## Close Rips

A rip is a seam or crack that opened in the mesh after you moved points. You see a gap where the surface should be continuous, with one side moved and the other left behind. It typically happens with Blender's Move tool when proportional editing (moving nearby points along) is on with Connected Only. That setting stops at split seams and at cracks between parts that only touch.

**Close Rips** pulls the mesh back together. Both sides meet halfway, and the mesh around them follows smoothly, so nothing else needs fixing.

![The Close Rips sub-tab with Max Gap, Spread, Weld and the Find Rips and Close Rips buttons](images/close-rips/panel.png)

### Before you start

- Select the mesh (one or more) and switch to **Edit Mode**. Close Rips works on every mesh in Edit Mode, and closes rips between them too.
- Hidden points (**H**) are never moved. See the tip below.

### Step by step

1. In **Edit Mode**, open the **Mesh Repair** tab's **Close Rips** sub-tab.
2. Click **Find Rips**. It selects every rip in the visible mesh and says how many it found.
3. Check the selection. Deselect what should stay open. Or select a rip yourself: both of its sides and a little around them.
4. Click **Close Rips**. It closes the rips in the selection.

### What you get

- Both sides of each rip move halfway toward each other, and the mesh around them follows.
- Seams that are still closed (split seams) count as joined and stay closed.
- Without **Weld**, only positions change: vertex count, UVs, normals and weights stay as they are.
- With **Weld**, the two sides become one piece, so they can't tear apart again.
- It works on the active shape key, and on meshes displayed posed or with other shape keys as they're shown, like Fit Move in [Body Fit](Body-Fit#fit-move).

### Settings

| Setting | What it does |
| --- | --- |
| **Max Gap** | How far apart the two sides of a rip may be (default 1 cm). Raise it for a wider rip. Lower it when parts that should stay apart get picked. |
| **Spread** | How far along the mesh around a rip the vertices move along with its sides, less and less (default 3 cm). |
| **Weld** | Also joins the two sides into one piece, so they can't tear apart again. See below for what it changes. |

With **Weld**:

- Matched vertices are merged, and the coarser side's edges are split where the other side's vertices meet them.
- Merges that would fold faces onto each other (where the sides overlap) are left out.
- Splitting edges adds vertices. They take the weights and UVs of their edge.
- Merging vertices can change custom normals along the seam.

### If it doesn't work

- **Find Rips selects something that isn't a rip** → gaps the model came with close too, when they look like a rip. Close Rips doesn't know the shape before it tore. Deselect the ones that belong.
- **A hairline crack stays open** → this happens along cracks between parts made with different edges, where the coarse side's straight edges leave a hairline gap where the finer side curves. Turn on **Weld** to close that too.
- **It picks parts that should stay apart** → lower **Max Gap**.
- **A wide rip isn't found** → raise **Max Gap**.
- **The wrong side moved** → the mesh can't tell which side was moved, so both sides move halfway. See the tip below.
- **A rip isn't selected by Find Rips** → check the rules in "What counts as a rip" below. If it's a real rip, select both of its sides yourself and click **Close Rips**.

### Tips

- To keep one side where it is, hide it (**H**). Hidden vertices never move, and the other side goes the whole way.

<details>
<summary>Behind the scenes (optional reading)</summary>

**What counts as a rip.** Two open edges that face each other across a gap up to **Max Gap**. They run opposite ways (as the two sides of one seam do, whatever angle the surface turns there). They are much further apart along the mesh than across the gap, and stay that way over several vertices. That leaves out:

- Layers lying on each other, like a trim on a panel: they run the same way.
- Ribbons, straps and narrow notches: their two sides face each other, but they're only their width apart over their faces.
- Parts that only touch, like the hems of two trouser legs: they bend away from each other, while a rip narrows to its ends or keeps its width.

**How the two sides are put back together**

- Where a split seam was torn open, its vertices are paired one to one again: both sides have as many.
- For cracks between parts made with different edges (the coarse edge of one panel along a finer one), the coarser side's vertices are put on the finer side, which keeps its curve. With straight coarse edges in between, a hairline crack can stay where the finer side curves between them, like in the original model. **Weld** closes that too.

</details>

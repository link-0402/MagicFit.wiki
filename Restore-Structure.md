# Restore Structure

Puts a mesh's structure back after you edited it: even rows, closed seams, layers in the right order, split vertices and normals. It works from a **snapshot** you take before editing. On **Mesh Repair** > **Restore**.

1. Select the mesh and click **Take Snapshot**, before you refit, sculpt or resize it.
2. Edit the mesh: move points, use Magic Fit's tools, even **Merge by Distance**.
3. Click **Restore Structure**. In Object Mode it works on the whole mesh, in [Edit Mode](Glossary#modes) only on the selected points.

The shape your edits gave the mesh stays. Where the points lie in that shape goes back to how the snapshot had them laid out.

| Setting | What it does |
| --- | --- |
| **Shape** | Evens out rows, seams and layers. Off: only merged vertices and normals are restored. |
| **Reach** | What counts as damage. Bunched, shoved or zigzag rows up to about this wide are straightened; wider changes stay. The surface itself is kept more closely, down to about a third of this. |
| **Layer Distance** | Layers this close together in the snapshot keep their distance, so one pushed through another comes back out. 0 leaves layers alone. |
| **Normals** | Brings back the snapshot's custom [normals](Glossary#normals) and hard edges, turned with the surface. |

- Vertices that were merged are split again like the snapshot, with their seams, hard edges, UVs and colors. That includes the back side of double-sided parts, which a merge removes.
- Faces you deleted stay deleted. Faces you cut or added stay as they are.
- With shape keys, it restores the shape key you are editing. After [Auto Resize](Auto-Resize) that is the new size's key; the Basis stays.
- Clicking again evens the mesh out a little more, and takes a little more of your edit back each time. Check for clipping afterward ([Body Fit](Body-Fit)).
- Linked duplicates (**Alt+D** copies) share one mesh: it is restored once, from the snapshot one of them holds.
- The snapshot is saved in the .blend file. The trash button (**Discard Snapshot**) removes it.

## If it doesn't work

- **Restore Structure is greyed out** → the mesh has no snapshot. It has to be taken before the edit; there is nothing to restore from afterward.
- **Rows are still uneven** → raise **Reach**. Meshes with large faces need a larger one.
- **A change you made on purpose got smaller** → lower **Reach**, or select only the damaged points in Edit Mode.
- **"... lost the numbers its snapshot goes by: take a new snapshot"** → the mesh's attributes `magic_fit_snap_corner` or `magic_fit_snap_face` were removed (e.g. by exporting and importing the mesh). Restore can't tell the vertices apart without them.
- **"... face(s) aren't the snapshot's (cut or added since) and stay as they are"** → faces made by Knife, Subdivide or Fill have no place in the snapshot and are skipped.

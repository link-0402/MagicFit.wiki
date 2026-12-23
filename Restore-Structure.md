# Restore Structure

**Restore Structure** puts a mesh back in order after you edited it: even rows, closed seams, layers in the right order, split vertices and normals. Your new shape stays. It works from a **snapshot** you take before editing.

![The Restore sub-tab](images/restore-structure/panel.png)

1. Open **Mesh Repair → Restore**, select the mesh and click **Take Snapshot**, before you refit, sculpt or resize it.
2. Edit the mesh: move points, use Magic Fit's tools, even **Merge by Distance**.
3. Click **Restore Structure**. In Object Mode it straightens the whole mesh, in [Edit Mode](Glossary#modes) only the selected points.

- **Take the snapshot once.** A new one replaces the old one, damage included.
- Take Snapshot and Restore Structure work on all selected meshes.
- The snapshot is saved in the .blend. The trash button removes it.

| Setting | Default | What it does |
| --- | --- | --- |
| **Shape** | on | Evens out rows, seams and layers. Off, only merged vertices and normals are restored. |
| **Reach** | 0.02 m (2 cm) | Uneven rows up to about this wide are straightened; wider changes stay. |
| **Layer Distance** | 0.005 m (5 mm) | Layers this close in the snapshot keep their distance, so one pushed through another comes back out. 0 leaves layers alone. |
| **Normals** | on | Brings back the snapshot's custom [normals](Glossary#normals) and hard edges, if it had any. |

- **Merged vertices** are split again, and the back side of double-sided parts, which a merge removes, is made again.
- **Faces you deleted** stay deleted, unless they were one side of a double-sided part. Faces you added stay as they are.
- **Shape keys:** it restores the key you're editing. After [Auto Resize](Auto-Resize) that is the new size's key.
- **Clicking again** evens the mesh out more, but takes a little more of your edit back each time. Check for [clipping](Clipping) afterward.
- **Before Rebuild Mesh, not after:** the new mesh has other faces, so its old snapshot no longer fits.

## If it doesn't work

- **Restore Structure is gray** → usually the mesh has no snapshot. It has to be taken before the edit; if you still can, undo back to there.
- **Rows are still uneven** → raise **Reach**. Meshes with large faces need more.
- **A change you made on purpose got smaller** → lower **Reach**, or select only the damaged points in Edit Mode.
- **"Select the vertices to restore, or leave Edit Mode for the whole mesh"** → nothing is selected.
- **"... lost the numbers its snapshot goes by"** or **"... has no face of its snapshot left"** → the mesh was replaced by another one, for example by [Rebuild Mesh](Rebuild-Mesh). Undo that, restore, then rebuild.
- **"... face(s) aren't the snapshot's (cut or added since)"** → faces made by Knife, Subdivide or Fill are skipped.

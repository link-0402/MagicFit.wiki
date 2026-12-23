# Texture Relax and Close Rips

Two **Mesh Repair** tools for after you've moved points: **Texture Relax** evens out stretched textures, **Close Rips** closes seams that opened.

## Texture Relax

A brush that slides points along the surface until the texture is even. The shape doesn't change.

![Texture Relax evening out a stretched texture](images/texture-relax.gif)

![The Texture Relax sub-tab](images/texture-relax/panel.png)

1. Select the mesh (it needs a [UV map](Glossary#uv-map)) and open **Mesh Repair → Texture Relax**.
2. Click **Relax Texture**. It switches to Edit Mode and picks the brush.
3. Paint over stretched spots. Repeat to settle further.

**F** changes the brush size, **Shift F** the strength, and **Esc** during a stroke cancels it.

| Setting | Default | What it does |
| --- | --- | --- |
| **Slide / Free / Keep** | Slide | What points on an open border do: **Slide** along it, move **Free**, or **Keep** their place. |
| **Seam Distance** (Edges) | 0.0001 m (0.1 mm) | Points closer than this move together, so seams stay closed. |
| **Selected Only** (Edges) | off | Only moves selected points. |

- **Protect an area:** hide it with **H**; hidden points never move.
- **Both sides at once:** turn on the mesh's X mirror option (top right of the viewport).
- It evens out differences. A texture that's stretched the same all over stays as it is.

## Close Rips

Closes gaps where one side of a seam moved and the other stayed, for example after proportional editing with Connected Only.

![The Close Rips sub-tab](images/close-rips/panel.png)

1. In Edit Mode, open **Mesh Repair → Close Rips**.
2. Click **Find Rips**. It selects both sides of every rip, in place of your selection.
3. Deselect both sides of anything that should stay open.
4. Click **Close Rips**. The two sides meet halfway.

| Setting | Default | What it does |
| --- | --- | --- |
| **Max Gap** | 0.01 m (1 cm) | The widest gap that counts as a rip. |
| **Spread** | 0.03 m (3 cm) | How far around the rip the mesh follows. |
| **Weld** | off | Also joins the sides into one piece. |

- **"No rips found"** → raise **Max Gap**, and show hidden parts (**Alt H**). If it picks parts that should stay apart, lower it.
- **"No rips in the selection"** → both sides of a rip must be visible and selected.
- **A hairline crack stays** → turn on **Weld**. It can't join two objects: join them first (**Ctrl J**). On double-sided cloth it joins one side at most.
- **Double-sided cloth isn't found** → delete the back, duplicate the front (**Shift D**) and flip the copy's normals (**Alt N → Flip**). The two sides need the same triangles.
- **A rip along a very sharp fold isn't found** → merge its sides by hand (**M**).

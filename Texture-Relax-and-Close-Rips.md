# Texture Relax and Close Rips

Two **Mesh Repair** tools for after you've moved points: **Texture Relax** evens out stretched textures, **Close Rips** closes seams that opened.

## Texture Relax

A brush that slides points along the surface until the texture is even. The shape doesn't change.

![Texture Relax evening out a stretched texture](images/texture-relax.gif)

![The Texture Relax sub-tab](images/texture-relax/panel.png)

1. Select the mesh (it needs a [UV map](Glossary#uv-map)) and enter [Edit Mode](Glossary#modes).
2. Pick **Texture Relax** in the toolbar, or click **Relax Texture** on the **Texture Relax** sub-tab.
3. Paint over stretched spots; repeat to settle further.

Mirror, shape keys and armatures work as in [Body Fit](Body-Fit).

| Setting | What it does |
| --- | --- |
| **Open Edges** | Border points **Slide**, move **Free**, or **Keep** their place. |
| **Radius**, **Strength** | Brush size and power. |
| **Selected Only** | Only moves selected points. |

## Close Rips

Closes gaps where one side of a seam moved and the other stayed (e.g. after proportional editing with Connected Only).

![The Close Rips sub-tab](images/close-rips/panel.png)

1. In Edit Mode, open the **Close Rips** sub-tab.
2. Click **Find Rips**, then deselect anything that should stay open.
3. Click **Close Rips**. Both sides meet halfway.

| Setting | What it does |
| --- | --- |
| **Max Gap** | Largest gap counted as a rip. |
| **Spread** | How far the surrounding mesh follows. |
| **Weld** | Also joins the sides into one piece. |

- **Wrong side moved** → hide the side to keep (**H**); hidden points never move.
- **Wide rip not found / parts that should stay apart picked** → raise / lower **Max Gap**.
- **Hairline crack stays** → turn on **Weld**. On double-sided cloth it joins one side at most.
- **Rip between two pieces along a very sharp fold not found** (under about 20°) → join its sides by hand with Blender's **Merge** (**M**).
- **No rips found on double-sided cloth** → its front and back need the same triangles, which Blender's **Tris to Quads** can change. Delete the back, duplicate the front (**Shift D**) and flip the copy's normals.

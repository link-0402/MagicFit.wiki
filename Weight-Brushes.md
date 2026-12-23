# Weight Brushes

The **Weight Brushes** paint [weights](Glossary#weights) by hand, to fix details after [Weight Transfer](Weight-Transfer).

![Weight Brushes panel](images/weight-brushes/panel.png)

1. Make the clothing mesh active and open **Weights → General**.
2. Pick a mode: [Copy](#copy), [Straighten](#straighten) or [Smooth](#smooth).
3. Click **Paint Weights**. It switches to Weight Paint mode and shows the brush's settings.
4. Paint on the mesh.

| Key | What it does |
| --- | --- |
| **F**, or **[** and **]** | Changes the brush size. |
| **Shift F** | Changes the strength. |
| **Esc** or right-click during a stroke | Cancels the stroke. |

- **One stroke goes at most as far as Strength** (0.5 at first, so half way). Paint again, or set it to 1 for the full change. With a tablet, pen pressure lowers it too.
- **All Groups** changes every bone's weights, **Current Group** the vertex group you have active, and the other bones make room for it. The switch also counts for the other brushes on the **Weights** tab, and for **Skirt Weights** and **Heel Weights**.
- [Locked groups](Glossary#locked-groups) are never changed. With face or vertex selection masking on, only selected points change.
- The mesh's X/Y/Z symmetry options work, so you can paint both sides at once.
- Skirt, heels, hair, faces and earrings have brushes of their own: see [Skirt and Heel Weights](Skirt-and-Heel-Weights), [Hair Weights](Hair-Weights), [Face Weights](Face-Weights) and [Earring Weights](Earring-Weights).

## Copy

Paints the weights of the closest point on the body.

1. Pick the **Body** below the tabs and the mode **Copy**.
2. Click **Paint Weights** and paint.
3. If the weights jump at creases, turn on **Auto Smooth**.

| Setting (Sampling) | Default | What it does |
| --- | --- | --- |
| **Sample** | Nearest Surface | Blends the weights at the closest spot on the body, or takes those of its closest point. |
| **Max Distance** | off, 0.05 m (5 cm) | Leaves points farther from the body alone. |
| **Deform Bones Only** | on | Only copies bone weights, not other groups such as masks. |
| **Fade Unmatched Groups** | on | Also fades out bones the body doesn't have, so painted points get exactly the body's weights. |

## Straighten

Fixes fabric that sags into a crease (cleavage, under the breasts) when the body is scaled.

1. Show the pose that makes it sag, such as a [Customize+](Customize-Plus) template.
2. Pick the **Body** below the tabs and the mode **Straighten**, then click **Paint Weights**.
3. Click where it sags, one spot at a time. It works when you release the mouse. Click again for more.

- **"The mesh shows its rest pose"** → turn on a Customize+ template or pose the armature first.
- **"modifiers change its geometry"** → turn off Mirror, Solidify and the like in the viewport.
- **"Nothing around the brush sags more than in the rest pose"** → click right on the sagging fabric, or show a stronger template.

## Smooth

Evens out weights and keeps touching parts and layers together. It needs no body.

1. Pick the mode **Smooth** and click **Paint Weights**.
2. Paint where the weights should be smoother.

| Setting | Default | What it does |
| --- | --- | --- |
| **Reach** | 0.02 m (2 cm) | How far around each point the weights are averaged. |
| **Merge Range** | 0.002 m (2 mm) | Surfaces closer than this are smoothed as if joined, so they move together. |
| **Join Folds** | on | Also joins layers of the same part, like a folded hem. Turn it off for lips and eyelids that must open. |
| **Max Groups** | 8 | The most bones a point can follow. |

- **Parts still drift apart** → raise **Merge Range** a little.

## More brush settings

These are the same for all brushes on the **Weights** tab, in closed sections under **Strength**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Falloff: Curve** | Smooth | How the strength fades toward the brush's edge. |
| **Falloff: Sphere / Projected** | Sphere | **Sphere** changes what is around the point under the cursor, **Projected** everything in the circle, front and back. |
| **Falloff: Front Faces Only** | off | Only changes what faces you. |
| **Stroke: Spacing** | 20% | Distance between the brush's dabs. |
| **Stroke: Accumulate** (Copy and Smooth) | off | On, going over a spot again in one stroke keeps adding. |

## If it doesn't work

The dashed brush circle says what's missing.

- **"Pick a target mesh to copy weights from"** → pick the **Body** below the tabs. (The bar above the viewport calls it **Target**.)
- **"The target must be a different object"** → the body itself is active. Click the clothing.
- **"Target has no vertex group '...'"** → **Current Group** is on and the body doesn't have that group. Pick another group or **All Groups**.
- **"Vertex group '...' is locked"** → unlock it, or pick another.
- **"The mesh has no vertex groups to smooth"** or **"No vertex group matches a bone of '...'"** → the mesh has no bone weights yet. Run [Weight Transfer](Weight-Transfer) first.

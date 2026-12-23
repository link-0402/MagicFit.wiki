# Connect Parts

**Connect Parts** gives small pieces (belts, loops, pockets, trims) the [weights](Glossary#weights) of the bigger piece they lie on, so they move together.

![The Connect Parts panel](images/connect-parts/panel.png)

1. Weight the clothing first with [Weight Transfer](Weight-Transfer), and a skirt with [Skirt Weights](Skirt-and-Heel-Weights).
2. Open **Weights → General**, in Object or Weight Paint mode.
3. Select the meshes whose parts belong together: the small pieces and the big one they lie on. The active mesh always counts.
4. Click **Connect Parts**.

- **The biggest part keeps its weights** and the smaller ones follow it.
- **A strap that touches at one end** follows there and keeps its own weights farther along. A buckle that lies on the cloth all over follows completely.
- **Changed the big piece's weights?** Click **Connect Parts** again.
- **Rigid parts** ([Weight Transfer](Weight-Transfer#settings)) get one set of weights each, so buckles and rings keep their shape.
- [Locked groups](Glossary#locked-groups) and the body are never changed.

| Setting | Default | What it does |
| --- | --- | --- |
| **Distance** | 0.005 m (5 mm) | How close a part must be to a bigger one to take its weights. |
| **Blend** | 0.02 m (2 cm) | Beyond **Distance**, how far the weights take to fade back to the part's own. |
| **Max Groups** | 8 | The most bones a point can follow. |

## If it doesn't work

- **"Nothing changed: no part lies within Distance of a bigger one, or they are connected already"** → select the big mesh too, or raise **Distance** a little. Keep it below the gap between separate layers, such as a jacket over a shirt.
- **"No weights to connect"** → run [Weight Transfer](Weight-Transfer) first.

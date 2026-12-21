# Connect Parts

**Connect Parts** gives small pieces (belts, loops, pockets, trims) the [weights](Glossary#weights) of the bigger piece they lie on, so they move together.

![The Connect Parts panel](images/connect-parts/panel.png)

## Step by step

1. Weight the clothing first with [Weight Transfer](Weight-Transfer).
2. Open the **Weights** tab, **General** sub-tab.
3. Select only the meshes whose parts belong together.
4. Click **Connect Parts**.

The body and [locked groups](Glossary#locked-groups) are never changed.

On a mesh set to **Rigid** ([Weight Transfer](Weight-Transfer)), each piece gets one set of weights, so buckles and rings keep their shape.

## Settings

| Setting | What it does |
| --- | --- |
| **Distance** | How close a part must be to a bigger one to take its weights. |
| **Blend** | How far the weights fade back to the part's own. |
| **Max Groups** | Most bone weights per point. |

## If it doesn't work

- **A part isn't connected** → raise **Distance** a little, but keep it below the gap between separate layers (jacket over shirt).

# Weight Brushes

The **Weight Brushes** paint [weights](Glossary#weights) by hand, to fix details after [Weight Transfer](Weight-Transfer).

![Weight Brushes panel](images/weight-brushes/panel.png)

Click **Paint Weights** on **Weights → General**, or pick **Weight Brushes** in the toolbar in Weight Paint mode. Each sub-tab of the **Weights** tab is a mode: Skirt and Heels are on [Skirt and Heel Weights](Skirt-and-Heel-Weights), Hair on [Hair Weights](Hair-Weights), Face on [Face Weights](Face-Weights), Earring on [Earring Weights](Earring-Weights). **F** sets the brush size, **Shift F** its strength, **[** and **]** make it smaller and bigger. A dashed cursor means something is missing; it says what. [Locked groups](Glossary#locked-groups) are never changed.

## Copy

Paints weights from the closest point on a target, usually the body.

1. Set the mode to **Copy** and pick the **Target**.
2. Choose **All Groups** or **Current Group**.
3. Paint. Turn on **Auto Smooth** for softer weights.

- **Nothing changes** → with **Current Group**, the target needs a group with the same name.

## Straighten

Fixes fabric that sags into a crease (cleavage, under the breasts) when the body is scaled.

1. Show the pose that makes it sag, e.g. a [Customize+](Customize-Plus) template.
2. Set the mode to **Straighten** and pick the **Body**.
3. Click where it sags, one spot at a time.

- **Nothing changes** → the mesh is in its rest pose, or modifiers like Mirror hide the pose. Turn them off.

## Smooth

Evens out all bone weights at once and keeps touching parts and layers together. Needs no body.

1. Set the mode to **Smooth**.
2. Paint where the weights should be smoother.

| Setting | What it does |
| --- | --- |
| **Reach** | How far the weights blend. |
| **Merge Range** | Surfaces this close get the same weights. |
| **Join Folds** | Also hold folded layers of one part together. |

- **Parts still drift apart** → raise **Merge Range** a little.

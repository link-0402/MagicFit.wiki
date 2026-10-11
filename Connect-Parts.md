# Connect Parts

Clothing is full of separate pieces lying on each other, like belts, belt loops, pockets, flaps and trims. **Connect Parts** makes each small piece move together with the bigger piece it lies on. It stops a belt from sinking into a skirt or lifting off it when the legs bend.

![The Connect Parts panel with Distance, Blend and Max Groups](images/connect-parts/panel.png)

## Before you start

- Give the clothing its [weights](Glossary#weights) first, with [Weight Transfer](Weight-Transfer), or after any change to the weights.
- Select only meshes whose parts belong together. A belt can be a mesh of its own.
- Object Mode or Weight Paint Mode both work (see [modes](Glossary#modes)).

## Why it's needed

Each loose part gets its weights on its own, so where one lies on another their weights differ a little. They then move a little differently. A belt weighted to the hips sinks into the skirt under it, or lifts off it, as the thighs bend or Customize+ scales them.

## Step by step

1. Open the **Weights** tab and go to the **General** sub-tab.
2. Select the meshes whose parts belong together.
3. Click **Connect Parts**.

Clicking again changes nothing. To change the result, change the weights of the bigger part, then connect again.

## What you get

- Each part takes the weights of the bigger part it lies on, so they move together.
- Parts go from the biggest down, by area. The biggest part keeps its weights. A loop on a belt on a skirt ends up with the skirt's weights through the belt.
- The body is never changed, even when it's selected.
- Hidden points and [locked groups](Glossary#locked-groups) aren't changed either. In Weight Paint Mode with selection masking, only the selected points change.
- Points without weights are filled in from the rest of their part.
- Meshes are matched by weight group names, and a mesh gets the bone groups it's missing.

## Settings

| Setting | What it does |
| --- | --- |
| **Distance** | Points this close to a bigger part take its weights at their closest point (default 5 mm). A part that comes no closer to a bigger one isn't connected. |
| **Blend** | Farther than **Distance**, the weights blend back to the part's own over this much more (default 2 cm). Past that, the part keeps its own weights. |
| **Max Groups** | At most this many bone weights per point (default 8). |

## If it doesn't work

- **A part isn't connected** → it lies farther than **Distance** from the parts around it → raise **Distance** a little. Keep it below the gap between separate layers that should move on their own, like a jacket over a shirt. Only select meshes whose parts belong together.

## Tips

- What's left after connecting is the gap itself. Bone scaling scales it too: a loop 4 mm off a skirt scaled by 15 % ends up about 0.6 mm farther off.

## Behind the scenes

<details>
<summary>Behind the scenes (optional reading)</summary>

- A part that lies within **Distance** plus **Blend** all over follows what it lies on entirely, even where it stands off (a buckle, a flap's free edge).
- A part that only touches somewhere, like a strap sewn to a dress, follows it there and keeps its own weights farther along. In between, the weights blend smoothly along the part.
- Distances are measured in the rest pose. Split seams count as joined.

</details>

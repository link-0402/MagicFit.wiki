# Weight Transfer

**Weight Transfer** gives a piece of clothing the same movement as the body. Clothing then bends and stretches with the body instead of staying behind. It works on whole meshes in one go. Use the [Weight Brushes](Weight-Brushes) afterwards to fix small details.

![The Weight Transfer panel on the General sub-tab of the Weights tab](images/weight-transfer/panel.png)

## Before you start

- Pick the **Body** once, right below the tabs (see [The Sidebar](The-Sidebar)). It is [the body](Glossary#the-body) the clothing is matched to.
- The clothing needs to be a mesh. Make it the active object. For several meshes, select them all.
- Object Mode or Weight Paint Mode both work (see [modes](Glossary#modes)).

## Step by step

1. Open the **Weights** tab and go to the **General** sub-tab.
2. Pick the **Body** below the tabs.
3. Make your clothing mesh active.
4. To transfer to every selected mesh, turn on **Apply to All Selected**. It is the arrow button left of **Transfer Weights**.
5. Click **Transfer Weights**.

## What to expect

- Where the clothing lies on the skin, it gets the body's weights. Poses and Customize+ then move it along with the skin.
- Where the clothing floats away from the body, it gets weights filled in smoothly from the weights around it. Fabric between the legs, across the cleavage or under the arms blends between both sides. You don't need to smooth it afterwards.
- There are no matching settings to tune. The transfer decides by itself how much to trust the body under each point.
- The pose doesn't matter. Meshes that follow the body's skeleton are matched in the rest pose, so you get the same weights with Customize+ on or off.
- Weights are spread along each loose part and across seams, so parts that touch move together.

## What you get

- Each point's weights add up to 1 and stay within **Max Groups**. Weights under about 0.002 are dropped, because the game would round them to zero anyway.
- [Locked groups](Glossary#locked-groups) are never changed.
- The transfer replaces the mesh's bone weights. Bone groups the body doesn't have (like an imported mod's skirt bones) are cleared where it writes, unless locked.
- If anything fails, nothing is written.
- **Ctrl Z** undoes it.

## Masks and Rigid

Each mesh has its own masks. A mask is a [weight group](Glossary#weights) that limits where something happens. **Apply to All Selected** ignores the masks.

| Setting | What it does |
| --- | --- |
| **Transfer Mask** | Only transfer where this group has weight. The arrow button next to it inverts it. |
| **Inpaint Mask** | Points in this group get weights filled in smoothly from the weights around them, instead of copied from the body. The arrow button inverts it. |
| **Threshold** (default 0.5) | Points with a weight above this in the Inpaint Mask count as inside it. |
| **Rigid** | For hard parts like buckles, plates, rings or jewelry. Each piece of the mesh gets one set of weights, so it moves as one piece when posed or scaled. |

Use the **Inpaint Mask** for a thong or a narrow crotch strip lying in the groove between the buttocks or thighs. Left alone, its halves pull apart when the legs spread wide. In the Inpaint Mask, it blends evenly between both legs instead. Thighs scaled up a lot (with Customize+) then press through it more.

### Rigid

- Each piece gets the average of the weights it would get otherwise.
- Loose parts that touch or pass through each other (within 0.3 mm) are one piece. Pieces apart from each other keep their own weights. The rings on both shoulder straps of a bra each stay on their strap.
- **Rigid** also works with **Apply to All Selected**, for each mesh that has it on. Transfer to a coat and its buckles at once, and only the buckles come out rigid.
- **Transfer it together with what it's attached to.** The other meshes then hold onto the rigid piece where they touch it. A strap looped through a ring stays on the ring as the breasts move or Customize+ scales them. See "Behind the scenes" for details.
- Transferred on its own, a rigid piece moves as the body under it and doesn't change the meshes around it.
- Locked groups keep their weights. If they differ between points, the part isn't fully rigid.
- A blend of several bones can still stretch a rigid piece slightly in extreme poses.
- A ring joining the cups between the breasts can't follow both cups when they swing apart. It holds them back, and right next to it they can touch the breasts in a strong outward swing.

## Settings

Most settings sit in the closed **Settings** section below the button. Click its header to open it.

| Setting | What it does |
| --- | --- |
| **Apply to All Selected** | Transfers to every selected mesh, not only the active one (off). Ignores the masks. |
| **Use Deformed: Body** / **Meshes** | Uses the shape keys and modifiers of the body (**Body**) and of the meshes you transfer to (**Meshes**). Both are on. Modifiers that change the point count (Mirror, Subdivision...) must be applied first, or turn **Meshes** off. See [shape keys](Glossary#shape-keys) and [modifiers](Glossary#modifiers). |
| **Reset to Defaults** | Puts the settings back to their defaults. The body and the masks stay. |
| **Partial Reweight** | Only replaces weights within 5 cm of the body (off). The transfer fades into the old weights over the outer part. The slider next to it sets that fade width (default 20 %). |
| **Virtual Merge** | Treats loose parts closer than this distance as joined, for the calculation only (on, default 0.1 mm). The mesh isn't changed. |
| **Seam Sync** | Gives nearby open edges of separate loose parts the same weights, so they stay together when bones scale (on, default 0.1 mm). The meshes must be single-user. |
| **Across Objects** | With **Seam Sync**, also matches edges between the selected meshes (off). Needs **Apply to All Selected**. |
| **Weights: Normalize** | Makes each changed point's weights add up to 1 (off). Locked groups are kept. |
| **Subset** | **Deform Pose Bones** (only groups of the body's deform bones; the body needs an Armature modifier) or **All Groups**. Deform Pose Bones is the default, and is locked in while **Limit Groups per Vertex** is on. |
| **Limit Groups per Vertex: Max Groups** | At most this many groups per point (on, default 8). Use 4 for VRChat and Unity. The count includes locked groups and old weights that a Transfer Mask or Partial Reweight blends with. Low limits drop the body's smallest groups first, often physics bones. |

### Utilities

The **Utilities** section has two helpers:

- **Inpaint** repairs a mesh's existing weights by filling them in smoothly. It uses the **Inpaint Mask** on its own, and needs no body. It works on meshes in the same pose.
- **Select Rejected Loose Parts** (in Edit Mode) selects the loose parts that can't be filled in. See the first item under "If it doesn't work".

## If it doesn't work

- **The transfer stops with an error about loose parts that can't be filled** → the Inpaint Mask covers the whole mesh, so nothing anchors its weights → shrink the Inpaint Mask, or turn on **Partial Reweight**. In Edit Mode, **Utilities → Select Rejected Loose Parts** selects those parts.
- **A thong or crotch strip pulls apart when the legs spread** → it copies the walls on either side of the groove → put it in the **Inpaint Mask**.
- **A skirt or long dress has no swing** → the body has no skirt bones, so a transfer can't copy any → run the [Skirt weights](Skirt-and-Heel-Weights#skirt-weights) after this transfer.
- **Belts or flaps drift away from the cloth under them** → they got their weights on their own → use [Connect Parts](Connect-Parts).

## Coming from Robust Weight Transfer

Weight Transfer started as [Robust Weight Transfer](https://jinxxy.com/SentFromSpaceVR/robust-weight-transfer) by sentfromspacevr and has changed a lot since.

- You can uninstall the standalone add-on, since this one does everything it did. Both can also stay enabled side by side and share the same SciPy. Settings like each mesh's masks aren't carried over.
- SciPy (a math library) loads the first time you transfer, which can take a few seconds. There is no Install Dependencies button, since Blender installs SciPy with the add-on.
- **Balance L/R**, **Smoothed Limit Vertex Groups** and **Visualize Rejected Weights** are gone. The transfer limits groups by itself.
- **Max Distance**, **Normal Angle**, **Soft Limit**, **Allow Flipped**, **Smoothing** and the **Inpaint Mode** are gone too. The transfer decides how to treat each part of the mesh by itself. It always fills in weights like the old Combined mode.
- The standalone add-on matches meshes as they're shown, so posing the body first (in a split, say) changes what it gives. Here, meshes on the body's armature are always matched in the rest pose. Where you posed the body to open up a crease, use the Inpaint Mask instead (see [Masks and Rigid](#masks-and-rigid)).
- New: **Rigid** meshes.

## Behind the scenes

<details>
<summary>Behind the scenes (optional reading)</summary>

Each point is matched to the closest point on the body. Where the mesh lies on the body, it copies the body's weights. Everywhere else, the weights are filled in as smoothly as the weights around them allow. The transfer decides how much each point trusts the body under it:

- **On the skin** (within about 1 cm), it copies the body's weights, even where its surface turns away from the skin's. Clothing rarely follows the body's curves exactly (seams, plates, low-poly shapes).
- **Floating higher**, it only loosely shapes the weights around it. From about 2.5 cm up, it only anchors its loose part.
- **Bridging a crease** (the butt cleft, between the legs or breasts, under the bust), the weights of both sides blend smoothly across it.
  - The transfer finds these bridges where the body under the mesh jumps from one side of a crease to the other while the mesh floats above it. It blends within about 1.5 cm of them.
  - There, a point turning away from the body (11 to 25 degrees), as where a dress lifts off the butt, lets go of it. The exception is a point that still lies on the skin (within about 2.5 mm): that part follows the skin under it, like elsewhere.
  - Scaled or posed bones can't fold the fabric into the crease or push the body through it.
- **Touched from outside**, like the edges of a leotard's crotch between the thighs, it lets go too. Skin pressing on the mesh's outer side isn't the skin it covers. Those edges take the weights of the rest of the strip, so the crotch doesn't pull apart when the legs spread. Each loose part counts as facing the way most of it faces the body, so back-face layers still work.
- **On fingers and toes**, it copies the body's weights even next to a bridge, like a glove's webbing. Each finger of a glove has to follow its own.
- **Hems** trust the body a bit more within 4 cm of a single-layer edge. A hem along a thigh follows the thigh, while a strap across a crease still blends.
- **Layers of one loose part** are held together too, like a hem turned in or a lining sewn to its shell. They meet only along the rim, so each would take the body's weights under itself, and the inner layer could move out through the outer one. Points that lie over the same skin at different heights, with no edge between them and not facing each other, are linked. The two sides of a fin between the legs, side by side at the same height, aren't.
- **Hem Follow** tests hems over the legs in four walking strides, plain and with the thighs and butt scaled up. Where a thigh would poke through the hem, the hem takes more of that leg's weights. It needs the thigh bones `j_asi_a_l` and `j_asi_a_r`.

Weights spread along each loose part, so they don't jump gaps like the one between loose pant legs. Split seams are welded, and separate parts are linked where they touch, like a lining or a belt, so they move together. On fingers and toes, parts whose outsides face each other aren't linked, like the plates on two fingers of a glove pressed together. A part that nothing anchors takes the weights of whatever is around it.

**Pose and Customize+.** Meshes that follow the body's armature are matched in the rest pose. Other meshes, like gear on its own skeleton, are matched as shown, without Customize+. **Utilities → Inpaint** works on meshes in the same pose.

**Use Deformed** and the body: the pose only counts for meshes that don't follow the body's armature. Customize+ never counts.

**Rigid with other meshes.** A piece that the other meshes of the transfer touch (within 2 mm), like a ring a strap is looped through, moves as they do around it, over twice its size. A ring on a bra follows the bra's movements without bending. The other meshes hold onto it in turn: where they touch it they take its weights. Along the fabric, over three times the piece's size, that change fades out, so the strap stays on the ring. Layers lying on each other there, like a trim on its panel, change together. Parts that don't touch the piece keep their weights.

</details>

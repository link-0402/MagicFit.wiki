# Weight Brushes

The **Weight Brushes** let you paint the weights of clothing by hand. [Weights](Glossary#weights) say how strongly each bone moves each part of the mesh. Use the brushes to fix details after [Weight Transfer](Weight-Transfer), or to copy, smooth or straighten weights where you need to.

![The Weight Brushes panel with the Copy, Straighten and Smooth modes and the Paint Weights button](images/weight-brushes/panel.png)

## How to start

The Weight Brushes are one tool with several **modes**. Each mode does a different job:

- [Copy](#copy), [Straighten](#straighten) and [Smooth](#smooth) are on this page.
- **Skirt** and **Heels** are on [Skirt and Heel Weights](Skirt-and-Heel-Weights).
- **Hair** is on [Hair Weights](Hair-Weights).
- **Face** is on [Face Weights](Face-Weights).

To start painting, use either way:

1. Select the mesh and switch to **Weight Paint** mode (see [modes](Glossary#modes)). Then pick **Weight Brushes** in the toolbar. It sits right after Gradient.
2. Or click **Paint Weights** on the **General** sub-tab of the **Weights** tab. It does both steps for you. The other sub-tabs (Skirt, Heels, Hair, Face) have their own paint button.

The sub-tabs of the **Weights** tab are the brush's modes. Picking a sub-tab sets the mode. Changing the mode in the tool header switches the sub-tab.

While the brush is active, its settings also show in the tool header and under **Properties → Tool**.

If a brush can't work yet (no body picked, a group is missing...), its cursor turns dashed and shows why.

### Keys, Radius and Strength

The keys for all brushes are in the table on [The Sidebar](The-Sidebar). The two main settings:

- **Radius** is the brush size in pixels.
- **Strength** is how far one stroke moves the weights. The pen icons next to them use tablet pressure.

**Ctrl Z** undoes a stroke.

## Copy

**Copy** paints weights from the closest point on a target mesh, usually the body, bit by bit. Use it to fix a spot that [Weight Transfer](Weight-Transfer) got wrong, or to give a mesh body weights by hand.

### Step by step

1. Select the mesh and switch to **Weight Paint** mode.
2. Pick **Weight Brushes** in the toolbar. Or click **Paint Weights** on the **General** sub-tab, which does both steps.
3. Leave the mode on **Copy**. Set the **Target** and choose **All Groups** or **Current Group**.
4. Paint. Each stroke moves the weights under the brush toward the target's. At Strength 1, the brush center copies them exactly.

### What you get

- The brush works on both meshes as you see them, with [shape keys](Glossary#shape-keys), poses and Customize+ scaling. The copied weights then work in every pose.
- Where clothing floats above the body, it copies the skin underneath. Fix those spots with [Straighten](#straighten).
- **Groups are matched by name.** **All Groups** creates the groups the mesh is missing and lists them.
- [Locked groups](Glossary#locked-groups) are never changed. Blender's **Auto Normalize** and **Restrict** are respected.
- **X/Y/Z mirror** also paints the mirrored side, taking `_L` and `_R` weights from the target's matching side. Face and vertex selection masking work too.

### Settings

| Setting | What it does |
| --- | --- |
| **Target** | The mesh to copy from, usually the body. |
| **Groups** | **All Groups** or only the **Current Group**. **Current Group** only changes the active group. The target needs a group with the same name. |
| **Fade Unmatched Groups** | On by default. Fades out groups the target doesn't have, so painted points end up with exactly the target's weights. |
| **Deform Bones Only** | On by default. Only copies and fades bone groups. Helper groups, like masks for normals or shape keys, are left alone. |
| **Radius**, **Strength** | Brush size in pixels, and how far one stroke moves the weights. The pen icons use tablet pressure. |
| **Auto Smooth** | Copies the target's weights evened out, so they don't change in hard steps. Off by default. See [Auto Smooth](#auto-smooth). |
| **Falloff: Curve** | How the brush fades toward its edge: Smooth, Sphere, Root, Sharp, Linear or Constant, like Blender's brush falloffs. |
| **Falloff Shape** | **Sphere** affects points near the spot under the cursor. **Projected** affects everything inside the circle, at any depth. |
| **Front Faces Only** | Skips points facing away from you. |
| **Spacing** | Distance between dabs, as a percentage of the radius. |
| **Accumulate** | Off: one stroke moves a point at most Strength of the way. On: every pass blends further. |
| **Sample** | **Nearest Surface** blends the weights at the closest point on the target's faces. **Nearest Vertex** copies the closest target point. |
| **Max Distance** | Leaves points alone when the target is farther away than this. |

### If it doesn't work

- **A warning says modifiers change the mesh** → modifiers that change the point count (Mirror, Solidify...) are on → the brush then goes by the mesh without them, unposed and without shape keys, and warns you.
- **Nothing changes on a group** → with **Current Group**, the target needs a group with the same name. Locked groups are never changed.

## Auto Smooth

Copied weights can change abruptly. Across a crease, neighboring points copy from spots far apart, and hard edges in the target's weights come along too. Both show as sharp bends when posed.

**Auto Smooth** is a setting of the **Copy** mode. It copies the target's weights evened out over the painted mesh instead. The slider sets how far: at 0.5, a hard edge spreads over about 3 edges, at 1.0 over about 6.

- Where the target's weights don't change, they're still copied exactly.
- The result doesn't depend on how you paint. Going over a spot again doesn't smooth it more.
- Split seams stay closed.
- High values also soften edges the target is meant to have. Use a lower value where those matter.
- It doesn't fix fabric that spans a gap. For that, use [Straighten](#straighten).

## Straighten

Copied weights are right where clothing lies on the skin, but not where it spans a gap. Fabric across the cleavage or under the breasts copies the weights of skin it never touches. Scale the body up, with a Customize+ template for instance, and that fabric sags into the crease.

**Straighten** fixes this in the pose that makes the fabric sag. Click where it sags, and that part gets weights blended from the parts it hangs between. The fabric then moves with the breasts on either side, in every pose and scaling.

### Step by step

1. Show the pose that makes it sag, like a Customize+ template that makes the breasts bigger. Apply your template on the [Customize+](Customize-Plus) tab, or scale the bones. In the rest pose ([the neutral pose](Glossary#rest-pose-and-pose)) nothing sags.
2. Set the brush mode to **Straighten** and pick the **Body**.
3. Click where it sags: the middle of the cleavage, under a breast, a strap below a breast. The weights change when you let go.
4. Click the next spot.

### What you get

- The new weights work for every template and pose, and the rest pose looks exactly as before.
- Only bone weights change. Each point keeps its total, and locked groups are never changed.
- **Strength** sets how far the weights change (1 is all the way). X mirror and selection masking work too.
- A bigger brush looks farther around the click.

### If it doesn't work

- **Nothing changes** → either the mesh is in its rest pose, or nothing there sags. The brush tells you which. Apply the template or scale the bones first.
- **Nothing changes, and modifiers are on** → modifiers that change the point count (Mirror, Solidify...) hide the mesh's pose from Straighten → turn them off in the viewport first.
- **It changed too much or too little** → undo and click again with another brush size.
- **Skin-tight suits** that already follow a crease have nothing to straighten.

<details>
<summary>Behind the scenes (optional reading)</summary>

- Straighten looks at the surface around the click: about 12 cm on a dress, farther along a narrow strap.
- It finds the part there that lies deeper than in the rest pose, and gives it the smoothest weights the weights around it allow.

</details>

## Smooth

Blender's own Smooth brush does one group at a time and stops at the edge of each loose part. FFXIV clothing is full of loose parts and split seams, so smoothing one side opens up the seam.

**Smooth** evens out all bone weights at once. It holds together the parts and layers that touch, even across a small gap, so they move together however the bones are scaled. It needs no body.

### Step by step

1. In **Weight Paint** mode, pick **Weight Brushes** or click **Paint Weights**.
2. Set the mode to **Smooth**.
3. Paint where the weights should be smoother. Paint again to smooth further.

### What you get

- The result doesn't depend on how dense the mesh is or how you paint.
- Each point keeps its total weight. Points with no weights fill in from their neighbors.
- Parts and layers within **Merge Range** get the same weights whatever **Reach** is. To hold them together without evening out anything else, paint over the gap with a small **Reach**, like 2 mm.
- A layer holds on to the surface under it everywhere, even where the two meshes' points don't line up (a dense belt loop on a coarse waistband).
- One smooth surface that comes close to itself, like trouser legs at the crotch or fingers, isn't held together. It can still move apart.
- [Locked groups](Glossary#locked-groups) are never changed.

### Settings

| Setting | What it does |
| --- | --- |
| **Reach** | How far the weights blend, measured over the surface (default 2 cm). Small values smooth gently. Large ones average a wide area but are slower. |
| **Merge Range** | Surfaces this close together (default 2 mm) are held together across the gap, as if merged: they end up with the same weights. A little farther, they're held more loosely. 0 only joins points at the same spot. |
| **Join Folds** | On by default: the layers of one part that lie on each other are held together too, like a hem or cuff folded back, or a lining. Off: only separate parts are, so lips and eyelids that touch can still open. |
| **Groups** | **All Groups** or only the **Current Group**. |
| **Accumulate** | Off: each stroke moves weights at most Strength of the way. On: the longer you paint, the smoother it gets. |

### Advanced settings

These are in the **Options** section, which starts closed. Click its header to open it.

| Setting | What it does |
| --- | --- |
| **Max Groups** | At most this many bone weights per point (default 8). |

### If it doesn't work

- **Nothing changes** → the groups may be locked (some bodies' are, on purpose), or don't match the armature's bones → check the lock icons and that the group names match the [armature's bones](Glossary#armature-and-bones).
- **Parts still drift apart when the bones are scaled** → the gap is wider than **Merge Range** → raise it a little, but not so far that it joins separate layers like a jacket over a shirt.
- **Large Reach values are slow** → SciPy (a math library installed with Weight Transfer) makes Smooth fast. Without it, large Reach values get slow.

<details>
<summary>Behind the scenes (optional reading)</summary>

- Distances are measured in the rest pose.

</details>

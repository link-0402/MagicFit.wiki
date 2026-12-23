# Weight Transfer

**Weight Transfer** copies the body's [weights](Glossary#weights) onto clothing, so it moves with the body. It needs [Blender 5.2 on 64-bit Windows](Installation-and-Setup#without-windows).

![Weight Transfer panel](images/weight-transfer/panel.png)

1. Open **Weights → General** and pick the **Body** below the tabs. The body needs an Armature modifier with its armature.
2. In Object Mode, click the clothing mesh to make it active. (The button works in Weight Paint mode too.)
3. For several meshes, select them all and turn on **Apply to All Selected** (the arrow left of the button).
4. Click **Transfer Weights**.
5. Check the result in motion, especially where the legs meet. Fix single spots with the [Weight Brushes](Weight-Brushes).

- **The clothing needs an Armature modifier** with the body's armature to move. Weight Transfer doesn't add one.
- **The current pose doesn't matter:** clothing on the body's armature is matched in the rest pose.
- **The old bone weights are replaced.** Bones the body has no weights for, such as skirt bones, are cleared. To keep a group, [lock it](Glossary#locked-groups) first: locked groups are never changed.
- **A skirt or high heels** need [Skirt and Heel Weights](Skirt-and-Heel-Weights) afterward, **belts and trims** [Connect Parts](Connect-Parts).

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Transfer Mask** | empty | Only transfers where this vertex group has weight. |
| **Inpaint Mask** | empty | Fills in the points of this vertex group from the weights around them, not from the body. For strips between the legs. |
| **Threshold** | 0.5 | How much weight in the **Inpaint Mask** a point needs to count as inside it. |
| **Rigid** | off | For metal rings and buckles: each piece of this mesh moves as one block and doesn't bend. |
| **Soft** | off | With **Rigid**, for long pieces like chain straps: pieces over 8 cm bend gently with the body, smaller ones stay rigid. |
| **Use Deformed: Body** | on | Uses the body as its shape keys and modifiers show it. Leave it on. |
| **Use Deformed: Meshes** | on | The same for the clothing. Turn it off if Mirror, Subdivision or Solidify isn't applied. |
| **Use Deformed: Pose** | off | Matches the clothing to the body in the pose you see. For clothing modeled in another pose, such as legs apart. Needs **Body** on and **With Customize+** off. |
| **With Customize+** | off | Fits the weights to the [Customize+](Customize-Plus) template you're previewing, so a bigger butt or thighs clip less. Off, they're fitted to a typical template. |

- The double arrow next to a mask turns it around.
- The masks are ignored while **Apply to All Selected** is on: transfer a mesh that needs one on its own.
- **Rigid** and **Soft** are saved on each mesh. [Connect Parts](Connect-Parts) and [Skirt and Heel Weights](Skirt-and-Heel-Weights) respect both, [Auto Resize](Auto-Resize) and [Earring Weights](Earring-Weights) only **Rigid**. Transfer a rigid piece together with the fabric it sits on, so the fabric around it holds on. Strong bone scaling can still stretch the metal.

### Settings (closed at first)

| Setting | Default | What it does |
| --- | --- | --- |
| **Partial Reweight** | off | Only replaces weights within 5 cm of the body. The percentage is how much of that fades into the old weights. |
| **Virtual Merge** | on, 0.0001 m (0.1 mm) | Treats points this close as joined while filling in weights. The mesh doesn't change. |
| **Seam Sync** | on, 0.0001 m (0.1 mm) | Gives touching edges the same weights, so seams don't open. With **Apply to All Selected**, also between meshes on the same armature. |
| **Fill In Together** | off | Fills in what the body can't give across all selected meshes, as if they were one. Needs **Apply to All Selected**, **Virtual Merge** and **Seam Sync**. |
| **Normalize** | off | Makes the weights of every changed point add up to 1. |
| **Smooth Crotch** | off | Softens the weights of the cloth between the legs, so it stretches less when the legs part. Tight bottoms can clip there a little more. Not used with **With Customize+**, **Pose** or **Rigid**. |
| **Subset** | Deform Pose Bones | Which of the body's vertex groups are copied: only those of bones, or all of them. Fixed while **Limit Groups per Vertex** is on. |

**Reset to Defaults** puts every setting of Weight Transfer back, but not the masks, **Rigid** and **Soft**.

**Limit Groups per Vertex → Max Groups** is the most bones a point may follow: 8 for FFXIV, 4 for VRChat and Unity.

### Utilities

- **Inpaint** repairs weights a mesh already has: it fills in the **Inpaint Mask** from the weights around it, without the body.
- **Select Rejected Loose Parts** finds the parts that can't be filled in (see below).

## If it doesn't work

- **A thong pulls apart when the legs spread** → put only the strip between the legs in a vertex group, pick it as **Inpaint Mask** and transfer that mesh on its own.
- **"No usable match for loose parts"** → a loose part lies wholly in the **Inpaint Mask**, so there is nothing to fill it in from. Take part of it out of the mask, or turn on **Partial Reweight**. To find the part, press **Tab** for Edit Mode and click **Utilities → Select Rejected Loose Parts**.
- **A thong or bikini bottom sinks into the butt with your Customize+ template** → preview the template, turn on **With Customize+** and transfer again.
- **Shorts stretch between the legs** → turn on **Smooth Crotch** and transfer again.
- **"... has a modifier that changes its topology"** → apply Mirror, Subdivision or Solidify, turn it off in the viewport, or turn off **Use Deformed: Meshes**.
- **"Body '...' has no Armature modifier"** → pick the right body, or give it an Armature modifier with its armature.
- **"Use Deformed Body is off, so the weights came from ... without its shape keys and modifiers"** → turn **Use Deformed: Body** on and transfer again.
- **"make the mesh single-user before synchronizing seams"** → two objects share this mesh: **Object → Relations → Make Single User → Object & Data**.
- **"Missing Python packages"** → if it says to reinstall, reinstall Magic Fit. Otherwise this Blender or system [isn't supported](Installation-and-Setup#without-windows); the brushes still work.

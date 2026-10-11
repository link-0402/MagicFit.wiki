# Body Fit

This page covers three tools on the **Body Fit** tab: **Body Fit** sculpts clothing around the body, **Fit Move** moves parts of the clothing, and **Clipping marks** show where clothing pokes into the body.

- [Body Fit](#body-fit): push clothing out of the body or pull it in
- [Fit Move](#fit-move): move vertices (the points of a mesh) without dragging the wrong parts along
- [Clipping marks](#clipping-marks): pink patches on the body wherever clothing sinks into it

## Body Fit

**Body Fit** is a brush that sculpts clothing around the body. It pushes parts that poke into the body outward and pulls loose parts inward. All layers move together, so thick clothing keeps its thickness and details.

![Body Fit pushing a dress out of the thighs; the pink clipping marks shrink with each stroke](images/body-fit.gif)

![The Fit sub-tab of the Body Fit tab with Mode set to Fit and the Fit to Body button](images/body-fit/panel.png)

### Before you start

- Pick the **Body** below the tabs. This is the body the clothing is measured against, your FFXIV body mesh. See the [Glossary](Glossary#the-body).
- Select the clothing (one or more meshes) and enter **Edit Mode** (the mode where you work on single points of a mesh, see the [Glossary](Glossary#modes)).
- Body Fit works in Edit Mode because every stroke is then a normal undo step. Add-on brushes can't record undo steps in Sculpt Mode.
- If your body comes in several pieces, join them into one object first. The brush fits against one object only. If you only have part of a body, like a torso, clothing past its open edges is left alone.
- Meshes in Edit Mode that use modifiers that add geometry (Mirror, Solidify...) get those modifiers ignored. The brush warns you.

### Step by step

1. Select the clothing and enter **Edit Mode**.
2. Pick the **Body Fit** tool at the bottom of the toolbar, or click **Fit to Body** on the **Fit** sub-tab of the **Body Fit** tab.
3. Check the **Body** is set.
4. Choose a **Mode** (see the table below).
5. Set the **Offset**, the gap to keep between the body and the innermost layer of the clothing (default 1 mm).
6. Drag the brush over the areas to fix. Going over a spot again settles it. It does not push it further.

| Mode | What it does |
| --- | --- |
| Push Out | Moves clothing that clips, or sits closer than the offset, out to the offset. |
| Tighten | Pulls clothing that floats farther away than the offset in to the offset. |
| Fit (default) | Does both. |

In Push Out or Tighten, hold **Ctrl** to swap the two for one stroke. To sculpt the mirrored side too, turn on **X/Y/Z mirror** in the Edit Mode header.

### What you get

- Clothing that clips moves out to the offset. Loose clothing moves in to it (in Tighten or Fit).
- Thickness is kept. Only the innermost layer is fitted. Every layer lying on it (a lining, a hem folded inside, the outside of a thick coat, a strap) rides along and keeps its distance.
- Folds and wrinkles keep their shape.
- Every stroke is one undo step. **Ctrl Z** undoes it.
- With several objects in Edit Mode, they are sculpted together as if they were one. A stroke can cross from one object to the next, and one **Ctrl Z** undoes all of them.

### Protect an area: hide it with H

To leave an area alone, hide it in Edit Mode (select it and press **H**). Hidden vertices never move.

With **Fade at Hidden** on (the default), the brush fades out toward the hidden area. The visible part doesn't pull away and leave a step at the edge. Next to the hidden part, the clothing keeps its distance from the body. **Fade Distance** (2 cm) away along the mesh it is fitted fully, with a smooth blend in between.

- Going over the edge again does not wear the fade down.
- If the hidden part clips, the visible part next to it clips a little too. Unhide it and fit it as well.
- With **Selected Only** on, unselected vertices count as hidden.
- Separate parts that only touch the hidden part (another object or a loose layer) don't fade. Layers lying over the faded part move with it.

### Shape keys and poses

Body Fit fits what you see. See the [Glossary](Glossary#shape-keys) for shape keys and [rest pose and pose](Glossary#rest-pose-and-pose).

- **The body** is used as it is shown, including its shape keys, pose and modifiers.
- **Your clothing** is used as shown in Edit Mode. To make other shape keys count too, turn on **Shape Key Edit Mode** (next to the pin in Blender's Shape Keys panel). Armature modifiers shown in Edit Mode count as well.
- The brush moves the **active shape key**. With the Basis active, Blender carries the change over to the other keys.
- The panel warns you when a shape key or pose you see in Object Mode isn't shown in Edit Mode.

### Joined split seams

Vertices closer than **Seam Distance** (0.1 mm) always move by the same amount. This keeps seams that were split (UV seams, touching parts, parts in different objects) closed, even in tight spots like the cleavage. The mesh is not merged.

### Settings

| Setting | What it does |
| --- | --- |
| Body | The body to fit against. Picked once below the tabs. |
| Mode | Push Out, Tighten or Fit (default Fit). |
| Offset | Gap between the body and the innermost layer (default 1 mm). |
| Radius | Brush size in pixels (default 60). Key **F**. |
| Strength | How much of the remaining way each dab covers (default 0.5). Key **Shift F**. |
| Auto Smooth | Evens out bumps under the brush while you sculpt, without wearing down wrinkles (on, 0.5). Turn it down where small folds matter. |
| Falloff: Curve | How the strength fades toward the brush edge. Same curves as the [Weight Brushes](Weight-Brushes). |
| Spacing | Distance between dabs, as a percentage of the radius (default 15). |
| Keep Together | Folds, wrinkles and other details closer together than this move as one piece and keep their shape. Wider loose bulges are fitted (default 2 cm). Lower it for tight spots like between the thighs. |
| Seam Distance | Vertices closer than this always move together, across parts and objects (default 0.1 mm). |
| Limit Distance, Max Distance | With **Limit Distance** on, Tighten and Fit leave parts farther from the body than **Max Distance** alone, like skirts and capes (default on, 5 cm). |
| Selected Only | Only moves selected vertices. Hidden vertices never move. |
| Fade at Hidden, Fade Distance | Fades the brush out toward hidden vertices over **Fade Distance** (default on, 2 cm). |

The mode, offset, brush and Auto Smooth settings are also in the tool header at the top of the 3D Viewport. The rest are under **Options** there.

### If it doesn't work

- **The brush warns about modifiers** → Mirror, Solidify and other modifiers that add geometry are ignored by the brush, so the fit doesn't account for what they add.
- **The panel warns about a shape key or pose** → what you see in Object Mode isn't shown in Edit Mode. Turn on **Shape Key Edit Mode** or check the armature modifier is shown in Edit Mode.
- **Nothing happens past the edge of a torso** → with only part of a body, clothing past its open edges is left alone.
- **The brush ignores one object of a split body** → the brush fits against one object. Join the body's parts first.
- **A skirt or cape isn't pulled in** → it is farther than **Max Distance**. Raise it, or turn off **Limit Distance**.
- **A hidden area leaves a dent next to it** → the visible part clips a little where the hidden part clips. Unhide and fit it too.
- **Bumps or lost small folds** → raise or lower **Auto Smooth**. Folds only a few triangles wide are smoothed like bumps.

### Tips

- Body normals don't have to be perfect. Inside-out bodies, bodies joined from closed parts of which only some are inside out (a mirrored leg, say) and split UV seams are all handled.
- A skirt over a gap between the thighs may dip a little into it. Raise **Keep Together** to keep it flatter, or use **Max Distance** to leave the skirt alone.
- A tight suit lying in a narrow crease is held up a little. Lower **Keep Together** to let it settle all the way in.

<details>
<summary>Behind the scenes (optional reading)</summary>

**Tight spots.** Between the thighs, under the arms and in other narrow gaps, Body Fit keeps each part of the clothing on the side of the body it wraps. A trouser leg settles on its own thigh, even where it hangs past the middle of the gap or has sunk into the other thigh, and isn't dragged toward the middle. With Push Out, which never pulls clothing in, a leg sunk into the other thigh is pushed out of it the shortest way. Clothing that clips deep in one place and floats a little farther on is fitted in both places, at any **Keep Together**.

Clothing lying along the body, like a suit that follows the side of a crease, heads more directly onto the skin under it. It slides less toward the crease, but only as far as it stays together. Where clothing rounds off a crease or dips into one, it isn't pulled apart or bunched up at the crease line.

A tight suit lying in a crease narrower than **Keep Together** is still held up a little over its bottom, like clothing spanning it (about 1 mm at 2 cm). Lower Keep Together to let it settle all the way in. With Push Out or Fit, clothing stuck inside the body comes out without bunching up in a crease, and a seam allowance folded inside comes out the shortest way. Clothing hanging loose in a hollow, like a shirt under the arm or a suit at the crotch, is pulled into the hollow along it. It still moves sideways as it settles there, up to about a centimeter.

Where clothing is folded or pinched along a seam in a crease, the brush won't turn its triangles over, unless that's what it takes to get the clothing out of the body. The two sides of a split seam are held back together, so the seam doesn't fold either.

**Why it doesn't flatten the mesh.** A Shrinkwrap (Blender's tool that moves every point onto one surface) gives every vertex the same distance, so a thick garment loses its thickness. Body Fit only fits the innermost layer. Every layer lying on another one rides on the layer under it and keeps its distance, however their vertices line up. A layer is never pulled in through a layer under it, even a hidden one. Where a layer lies much farther from the one under it than it usually does (an overlapping panel sunk deep into the body), pushing the panel out doesn't lift the clothing over it off the skin. It only keeps it clear of the panel.

The innermost layer keeps its folds and wrinkles too. A part that needs to move less than what surrounds it, over a stretch up to about one and a half times **Keep Together**, moves with its surroundings, so a fold stays a fold. A loose bulge wider than that is pulled in. Creases narrower than **Keep Together** are bridged rather than filled.

Clothing spanning a crease (the cleavage, under the bust, the butt cleft) bridges it. It is pulled in no deeper than the body would be if smoothed over Keep Together, and moves straight out of the crease or into it, the way the body turns there. Its vertices don't pull apart or bunch up on either side of the crease.

Loose clothing, farther from the body than Keep Together and at least 2 cm, also spans wider valleys, up to about twice Keep Together, instead of sagging into them. A skirt's front settles on both thighs and stays nearly level across the gap between them. It still dips into a wide gap a little, and its front stretches over the middle of the gap (up to about 2.4 times on a skirt 4 mm off thighs 12 mm apart). Raise Keep Together to keep it flatter, or use **Max Distance** to leave the skirt alone. Clothing that dips into a crease itself, or lies closer to the body, like a tight suit, still settles into it.

**Auto Smooth.** It evens out bumps the size of a few triangles, like vertices sticking out of the surface. It smooths the shape the clothing is heading for rather than the mesh itself, so going over a spot again doesn't flatten it further. Wrinkles 2 cm apart keep 94 % of their depth (88 % at full Auto Smooth). Every step of the slider smooths a bit more. It works the same in every mode, never moves clothing closer than the offset and keeps layer thickness.

**Keep Together** in numbers: folds, wrinkles and details up to about one and a half times this wide keep their shape. Layers always keep their distance.

</details>

## Fit Move

**Fit Move** moves the selected vertices like Blender's Move, but its proportional editing (where the area around the selection follows along) stays on the mesh. Moving a trouser leg on one inner thigh doesn't drag the other leg along. Split seams don't open, and the edge of a hidden part stays joined to it.

![The Move sub-tab of the Body Fit tab with the Fit Move button](images/body-fit/fit-move.png)

### Before you start

- Enter **Edit Mode** and select the clothing.
- Turn on **Proportional Editing** (**O**) if you want the area around the selection to follow.

### Step by step

1. In **Edit Mode**, pick the **Fit Move** tool at the bottom of the toolbar, or click **Fit Move** on the **Move** sub-tab of the **Body Fit** tab.
2. Select the vertices to move.
3. Turn on **Proportional Editing** (**O**) for the area around them to follow.
4. Drag, or press **G**.

| Key | Action |
| --- | --- |
| Drag | Moves the selection. Starting on an unselected vertex selects it first. Click to select, **Shift** click to add or remove. |
| G | Moves the selection until you click or press Enter. |
| X / Y / Z | Move only along that axis. With **Shift**, only across it. Pressing the same key again, or C, frees it. |
| Wheel, Page Up / Page Down | Change the proportional size. |
| Shift | Finer movement. |
| Esc or right mouse button | Cancel. |
| F9 | Change the move afterwards, to the exact distance. |

### What you get

- **Proportional editing follows the mesh.** It reaches along the mesh, like Blender's Connected Only. The other side of a narrow gap is far away along the mesh, so it stays put. Blender's Move goes by the straight distance and drags it along.
- **Split seams stay closed.** Vertices closer than **Seam Distance** (0.1 mm) move alike, even across objects, and proportional editing reaches across them. Blender's Connected Only stops at a split UV seam and tears it open.
- **Separate parts**, like another layer that doesn't touch it, only move when they're selected too.

### Settings

| Setting | What it does |
| --- | --- |
| Fade at Hidden | Keeps the vertices next to hidden ones in place and eases the move in over **Fade Distance** (2 cm) along the mesh. On by default. |
| Seam Distance | Vertices closer than this move alike, across parts and objects, and proportional editing reaches across them (0.1 mm). |
| Proportional Editing | On/off, size and falloff curve are Blender's own, in the header, shared with Blender's Move. Connected Only and Projected don't change anything here. |

### If it doesn't work

- **A selection right next to hidden vertices barely moves** → that's **Fade at Hidden**. Turn it off to move it anyway.
- **You can't type a number, snap or mirror** → Fit Move doesn't snap, take typed numbers or mirror (X/Y/Z mirror). Use **F9** for exact distances.
- **X, Y and Z act on the wrong axis** → they are the global axes, not the local ones.

<details>
<summary>Behind the scenes (optional reading)</summary>

With **Fade at Hidden** on, the vertices next to hidden ones stay in place and the move eases in over **Fade Distance** along the mesh. However often you move near them, the visible part stays joined to the hidden one.

</details>

## Clipping marks

Wherever a mesh you're working on is inside the body, a pink patch shows on the body. The marks update live as you fit, paint, pose or scale bones, and as an animation plays. Clipping means clothing poking into the body (see the [Glossary](Glossary#clipping)).

![The Clipping sub-tab with the checkbox on, and pink marks on the body where the dress clips](images/body-fit/clipping.png)

### Before you start

- Pick the **Body** below the tabs. Without it, the panel says "Pick the body above".
- With only part of a body, like a torso, nothing is marked past its open edges.

### Step by step

1. Open the **Clipping** sub-tab of the **Body Fit** tab.
2. Turn on the checkbox in the **Clipping** panel's header.
3. Work as usual. The marks follow your changes.

Which meshes are checked:

| Mode | Meshes checked |
| --- | --- |
| Edit Mode | Every mesh in Edit Mode. |
| Weight Paint and other paint modes | The mesh you're painting. |
| Object Mode and Pose Mode | The selected meshes. To see clipping while posing, select the clothing, then the armature, and enter Pose Mode. |

### What you get

- A pink patch on the body wherever a checked mesh is inside it.
- A list in the panel of each checked mesh and how many of its vertices clip.
- If you see "measuring...", a big change is still being measured. Wait a moment.
- With nothing checked, the panel says "Edit or select a mesh to check it".

### Settings

| Setting | What it does |
| --- | --- |
| Clipping (checkbox) | Shows the marks. Saved with the file. |
| Color | Color and opacity of the marks. |
| Margin | Also marks, more faintly, where the mesh is outside but closer than this. |
| In Front | Shows marks through everything, like clipping hidden under outer layers. |

### If it doesn't work

- **No marks while posing** → select the clothing first, then the armature, then enter Pose Mode.
- **"Pick the body above"** → set the **Body** below the tabs.
- **Hidden clipping under outer layers** → turn on **In Front**.

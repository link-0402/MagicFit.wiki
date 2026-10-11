# Troubleshooting and FAQ

Find your problem below. Each answer is short. The linked page has the full explanation.

Start with the **panel itself**. When a tool can't work, its panel usually shows a box with a red warning icon that says
why. A **dashed brush circle** means the same for brushes.

## General

### I can't find the Magic Fit tab

- Is Magic Fit installed and switched on? Check **Edit → Preferences → Get Extensions**. It needs **Blender 5.2 or
  newer**.
- Move the mouse over the 3D Viewport and press **N** to open the sidebar. The tabs are along its edge.
- If the sidebar is open but narrow, drag its edge wider. Folding the first Magic Fit panel also hides the tabs, so
  unfold it.

See [Installation and Setup](Installation-and-Setup) and [The Sidebar](The-Sidebar).

### The brush circle is dashed

The brush can't work yet. The text under the circle says why. Usual reasons: no **Body** is picked, a weight group
is missing, or the mesh is in the wrong mode.

### A button or panel shows a red message instead

Read it: it names what is missing, such as a Body, a face to detect or a required bone. Fix that and the message goes
away.

### I clicked and nothing changed

- **Weight groups may be locked.** Magic Fit never changes locked groups. Some bodies have their groups locked on
  purpose.
- **Vertices may be hidden**, or only some selected. Hidden vertices never change. With selection masking on in
  Weight Paint mode, only selected vertices change.
- **The tool may have nothing to do.** For example, [Straighten](Weight-Brushes#straighten) only works on fabric that
  sags, and the brush tells you if the mesh is in its rest pose.

### How do I undo?

**Ctrl Z** undoes every button and brush stroke.

### My exported mesh has the Customize+ template baked in

An exporter that applies modifiers bakes the template into the mesh. **Turn Customize+ off before exporting**
(**Alt Shift C**). Instant Edit's *Reset Armature Scaling* does this for you. See [Customize+](Customize-Plus).

## Weights

### The Weight Transfer panel says something is missing

Weight Transfer needs SciPy, and the copy that comes with Magic Fit is built for 64-bit Windows with Blender 5.2. On
other systems the panel says what's missing. The weight brushes still work. See [Weight Transfer](Weight-Transfer).

### Weight Transfer stops with an error about loose parts

The Inpaint Mask covers the whole mesh, so nothing anchors its weights. Shrink the Inpaint Mask, or turn on
**Partial Reweight**. **Select Rejected Loose Parts** (in Edit Mode) selects the parts that couldn't be filled. See
[Weight Transfer](Weight-Transfer).

### The first transfer takes a few seconds

SciPy loads the first time you transfer. Later transfers are quicker.

### Fabric sags into the cleavage or under the breasts after a Customize+ template

Copied weights are right where clothing lies on the skin, but not where it spans a gap. Use
[Straighten](Weight-Brushes#straighten) with the template on.

### Belts, flaps or buckles drift away from the clothing when bones scale

Run [Connect Parts](Connect-Parts) after Weight Transfer. For parts that still drift, use the
[Smooth](Weight-Brushes#smooth) brush with a larger **Merge Range**, but not so large that it joins separate layers like
a jacket over a shirt.

### Smooth or Straighten does nothing

Check for locked groups, a rest pose with nothing to fix, or modifiers that change the number of vertices
(Mirror, Solidify). Each tool's page lists its own causes: [Smooth](Weight-Brushes#smooth),
[Straighten](Weight-Brushes#straighten).

### Skirt Weights says the armature needs skirt bones

The mesh's armature needs the skirt bones `j_sk_*`. See [Skirt and Heel Weights](Skirt-and-Heel-Weights#skirt-weights).

### My new hair doesn't swing in game

- Did you set the **EST entry** in Penumbra? Hair Weights shows the number. See
  [Hair Weights](Hair-Weights#set-the-est-entry-in-penumbra).
- Short hair, where less than 1 % hangs, gets no hair skeleton because nothing would swing.
- Is the **Race** right? The same EST number is a different skeleton in each race.

### Face Weights can't find the game, or warns about a mod

- **Game not found:** set **Game Folder** to the folder with `game` and `boot` in it, in **Edit → Preferences → Add-ons →
  Magic Fit**.
- **A face was read from a mod:** turn the mod off in TexTools, then click **Read the Game's Faces Again**.

See [Face Weights](Face-Weights).

## Fitting

### Clothing still clips after Resize or Line Up

That's normal for a few spots. Fix the rest with [Body Fit](Body-Fit). The pink clipping marks show where.

### Auto Resize refuses my bodies

Bodies of different body mods must share the same UV layout to be matched by UV. For other bodies, pick **Shape** under
**Match By**. See [Auto Resize](Auto-Resize).

### Sizes says it can't read a setting

Sizes needs the body's own script running, as the body's settings panel does. If Blender didn't run it when opening the file,
Sizes tells you which setting it can't read. See [Sizes](Auto-Resize#sizes).

### Line Up refuses my model

- **"...is posed: clear its pose first".** In Pose Mode, choose **Pose → Clear Transform → All**.
- **"Line up one model at a time".** Meshes on two armatures are refused, unless the armatures are copies of one rig.
  Select all the meshes and they line up together.
- **"...it isn't shaped like a top or a bottom".** The model needs both arms or both legs. A corset on spine bones
  only can't be lined up on its own.

See [Line Up](Line-Up).

## Mesh Repair

### Rebuild Mesh ruined my hair's shading, or removed lace

- For hair and hand-edited normals, switch off **Afterwards: Smooth Normals**.
- Keep **Remove Hidden Layers** off for see-through textures such as lace.
- **Restore Original** brings your old mesh back if you kept the original.

See [Rebuild Mesh](Rebuild-Mesh).

### I see hard lines along UV seams in the shading

The normal map may have its green channel pointing the wrong way (DirectX style). Use **Normal Map Seams**. See
[Normals and Normal Maps](Normals-and-Normal-Maps#normal-map-seams).

## Questions

### Does Magic Fit change my armature or animations?

Customize+ never does. It uses a separate hidden copy and a modifier. [Line Up](Line-Up) changes the meshes and the
armature together, and **Ctrl Z** undoes it. [Hair Weights](Hair-Weights) and [Face Weights](Face-Weights) add the
game's hair or face bones to the armature (or make a new one).

### Does it change my game files?

No. Face Weights only reads the game's faces from your install, and keeps them on your computer.

### Do I still need Robust Weight Transfer?

No. Weight Transfer started there and has been built in. You can uninstall it, or keep it: they don't get in each
other's way.

### Does it work on Mac or Linux?

Everything except Weight Transfer does. Weight Transfer needs 64-bit Windows.

### Can I use it for VRChat or Unity?

Magic Fit is made for FFXIV. Weight Transfer limits each vertex to 8 weight groups by default, which is FFXIV's limit.
For VRChat and Unity, set **Max Groups** to 4. [Line Up](Line-Up) also reads VRChat rigs.

### Where do I report a bug?

[Open an issue](https://github.com/link-0402/MagicFit/issues). Say which tool, which model and which Blender version.

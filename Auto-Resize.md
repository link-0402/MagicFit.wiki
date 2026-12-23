# Auto Resize

**Auto Resize** moves clothing from one body to another and saves the result as a new [shape key](Glossary#shape-keys) on each mesh. The bodies themselves never change.

![The Auto Resize tab](images/auto-resize/panel.png)

For other sizes of the same body (chest, legs, styles), see [Resize to Sizes](Resize-to-Sizes).

## Step by step

1. Have both bodies in the file (**File → Append**), each joined into one object and lying on each other. Or take the new body [from another file](#to-a-body-in-another-file). **With Yet Another Devkit**, open the devkit and append the rest into it: appending its body into another file crashes Blender.
2. On the **Auto Resize** tab, pick the **From Body**: the one the clothing fits now.
3. Pick the **To Body**: the one it should fit.
4. In Object Mode, select all the clothing's meshes and click **Resize**.
5. Fix what still clips with [Body Fit](Body-Fit).

The new key is turned on, so you see the result right away. The bodies count as they look now, shape keys included.

- **Resizing again** updates the key **Resize** made. A key you changed by hand is never overwritten: delete it to have it made again.
- **A mod's own skin** can be resized along with the clothing. It follows the new body's surface exactly.
- **In Edit Mode**, the buttons on this tab work on the meshes you're editing. All but **Subdivide for Sizes** then leave Edit Mode: **Ctrl Z** undoes the button, a second **Ctrl Z** brings you back to Edit Mode.

## From or to a shape key

For a body that has its shapes as shape keys: turn on **Use Shapekeys**, then pick the key the clothing fits now under **From Shapekey** and the new one under **To Shapekey**. An empty field means the body as it looks now.

| Job | From Body | From Shapekey | To Body | To Shapekey |
| --- | --- | --- | --- | --- |
| Outfit for another body → yours | That body | | Your body | |
| Your body's base shape → a style | Your body | | *empty* | The style's key |
| A style → your body's base shape | Your body | The style's key | *empty* | |

## To a body in another file

Resizes to another [devkit](Glossary#devkit)'s body without copying it into your file.

1. In **Edit → Preferences → Add-ons → Magic Fit**, under "Auto Resize can resize to a body in one of these files", click **+** and pick the devkit's .blend in the new row. Magic Fit lists the bodies it finds.
2. On the **Auto Resize** tab, pick the **From Body**, then click the file button next to **To Body** and pick a body:
   - **Shown body**: the body parts the file shows, joined. To change what's taken, show or hide parts in the devkit and save it.
   - A whole-body mesh of the file, by name.
3. Pick [sizes](Resize-to-Sizes) if the body has any, and click **Resize**. Nothing is added to your file.

The **X** next to the body clears it again.

- **A Yet Another Devkit file can't be used:** its bodies show gray, because loading them crashes Blender. Open that file and resize there.
- **To Shapekey** and the devkit's chest sliders aren't available for a body from a file.
- **The devkit changed?** **Resize** reads the file again first.
- **Instant Edit's export** can only resize to a **To Body** in the scene.

## Clothing from another game

If you have the body the outfit was made for: [Line Up](Line-Up) the outfit together with that body on your FFXIV body, then resize from the outfit's body to yours.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Match By** | Auto | How two different bodies are matched. **Vertices** is for copies of one mesh, **UV Map** for bodies that use the same skin textures, **Shape** for any two bodies lying on each other. **Auto** picks for you. |
| **Key Name** | the size, key or body | Name of the new shape key. |
| **Smoothing** (Options) | 0.01 m (1 cm) | How much the body's change is evened out. Smaller keeps details, but clothing can fold over deep creases. |
| **Bridge Creases** (Options) | 0.08 m (8 cm) | Lets clothing span creases such as the cleavage. Raise it if clothing sinks in; 0 follows the skin. |
| **Rigid Parts** (Options) | 0.04 m (4 cm) | Separate pieces smaller than this (rings, studs, buckles) keep their shape. 0 turns it off. |
| **Keep Close** (Options) | on | Keeps tight clothing tight, skin covered and straps stretched. Leave it on. |

- **Subdivide for Sizes** cuts large faces where the body changes shape within them, so low-poly clothing can follow. Resize again afterward. Weights, UVs and shape keys stay.
- **Remove Keys** deletes every key Auto Resize made on the selected meshes, also ones you changed by hand.

## If it doesn't work

- **"Pick a To Body, or turn on ..."** → **Resize** needs somewhere to go: a **To Body**, a shape key or [Sizes](Resize-to-Sizes).
- **"... don't lie on each other"** → move the bodies onto each other, or use [Line Up](Line-Up).
- **"Only ...% of '...' could be matched to '...' by their UV maps"** → set **Match By** to **Auto** or **Shape**.
- **"The From and To shapes are the same"** → check that the bodies or shape keys show what you think they do.
- **Clothing comes out too big, or sinks in** → the **From Body** didn't show the size the clothing was made on. See [Detect From Size](Resize-to-Sizes#detect-from-size).
- **A small tent over the chest on low-poly clothing** → **Subdivide for Sizes**, then resize again.
- **"'From' and 'To' differ by ... cm in places"** → look for creases there, often at the chest, and move details tied to the skin, like piercings, by hand.
- **"... was changed by hand ...: kept as it is"** → delete that key and resize again, or keep your edit.

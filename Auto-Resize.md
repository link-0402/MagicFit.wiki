# Auto Resize

**Auto Resize** moves clothing from one body to another and saves the result as a new [shape key](Glossary#shape-keys) on each mesh.

![The Auto Resize tab](images/auto-resize/panel.png)

## Common jobs

| Job | From Body | From Shapekey | To Body | To Shapekey |
| --- | --- | --- | --- | --- |
| Outfit for another body mod → yours | That body mod | | Your body | |
| Base shape → a style | Your body | | | The style's key |
| A style → base shape | Your body | The style's key | | |
| Another game's outfit → your body | The outfit's own body | | Your body | |

## Step by step

1. Have both bodies in the file (**File → Append**), each joined into one object.
2. On the **Auto Resize** tab, pick the **From Body** (the shape the clothing fits now).
3. Pick the **To Body**, or leave it empty to go to another shape key of the From Body.
4. For shape keys, turn on **Use Shapekeys** and pick **From Shapekey** / **To Shapekey**.
5. Select all the clothing's meshes and click **Resize**.
6. Fix what still clips with [Body Fit](Body-Fit).

From Edit Mode, **Resize** works on the meshes being edited and leaves Edit Mode, so that **Ctrl+Z** can take the new key off again. A second **Ctrl+Z** returns to Edit Mode.

## Settings

| Setting | What it does |
| --- | --- |
| Match By | How different bodies are matched. Leave on Auto. |
| Key Name | Name of the new shape key (optional). |
| Keep Close | Keeps tight clothing at its distance, the body covered, and straps hanging between two places they're held at (a bar between the cups) stretched. Leave on. |
| Bridge Creases | Raise if clothing sinks into creases; 0 follows the skin. |
| Smoothing | How much the body's change is smoothed out. Smaller keeps details like the navel, but clothing over deep creases can fold. Leave as it is. |
| Rigid Parts | Separate pieces smaller than this (rings, studs, buckles) move whole without changing shape. 0: none. |
| Subdivide for Sizes | Cuts low-poly faces where the body bends; resize again after. |
| Remove Keys | Removes all keys Auto Resize made on the selected meshes. From Edit Mode it leaves Edit Mode, like **Resize**. |

## Sizes

Resizes to other sizes of the same body (chest, legs, styles) without switching the body.

1. Pick the body as **From Body** while it shows the size the clothing fits; leave **To Body** empty.
2. Turn on **Sizes** and click the values to resize to (**Shift-click** for several).
3. Select the clothing and click **Resize to N Sizes**. Each size becomes its own key.

With a separate **To Body**, the sizes are that body's, and the one it shows now is made too.

### Detect From Size

Not sure which size the clothing was made on? Select it with its skin and click the magnifier next to **From Body**. It reads the size from the skin the mod carries (faces with the game's skin material) and switches the From Body to it (chest size, Rue, Lavabod, Buff...). **Ctrl+Z** puts it back.

- Without skin, nothing is read: pick the size yourself.
- If two sizes fit about alike, or none fits, it says so and changes nothing.
- A size key that **Resize** made and still shows on the clothing is switched off with it, so the next resize starts from the clothing's own shape.
- From Edit Mode it leaves Edit Mode when it switches the size, so that **Ctrl+Z** can put it back. A second **Ctrl+Z** returns to Edit Mode.
- **Resize** warns when the From Body's size fits the skin clearly worse than another. Resized from the wrong size, clothing comes out too big or sinks in.

### Shared by All Sizes

With Yet Another Devkit, this box under the sizes shows what every size keeps the same:

- **Squeeze, Squish, Push-Up:** one column per chest size picked (Large, also Omoi; Medium, also Teardrop; Small, also Cupcake; Small has only Squeeze). These are the From Body's own sliders, so changing them changes the Mannequin. Lavabod sizes use them too, instead of the values the devkit saved for Lavabod.
- **Genitalia, Squish:** the legs' settings, picked like the other sizes. Pick several to make them sizes of their own.

Body parts exported at a size (Torso, Waist) take these values from the From Body, whatever they're set to themselves.

### Body parts from the devkit

When [Instant Edit](https://github.com/link-0402/XIV-Instant-Edit) exports a model at several sizes, the skin and piercings the model carries are exported as the devkit's own parts, put into each size the way the devkit's buttons do it. They get that size's weights and placement (Rue's waist weights, the navel piercing's spot), instead of resized copies that keep the From size's.

- A part is used when it has the same number (`0.1`), material and attributes as the model's mesh and lies on it at the From size. The export's notes list each one.
- A skin or piercing mesh with no match is resized like clothing, and the notes say so.
- A part the devkit swaps between sizes (Chains S and L) is matched once, at the From size, and that one is used for every size.
- The From Body's sliders (Squeeze, Squish...) must match the body in the model: use [Match Sliders](#match-sliders).

## Match Sliders

Sets the From Body's sliders (Squeeze, Squish, Push-Up...) to match a body imported from a mod.

1. Import the mod's body so it lies on the From Body, and set the From Body's sizes to the mod's.
2. Open **Match Sliders**, pick the imported body as **Mod Body**, click **Match Sliders**. From Edit Mode it leaves Edit Mode, so that **Ctrl+Z** can take it back.

## Clothing from another game

[Line Up](Line-Up) the outfit and its own body on your FFXIV body first, then resize from the outfit's body to yours.

## If it doesn't work

- **Resize refuses the bodies** → set **Match By** to **Shape**.
- **Small tent over the chest on low-poly clothing** → **Subdivide for Sizes**, then resize again.
- **Report says the bodies are far apart** → the sizes differ or the bodies aren't lined up.
- **Report says the skin fits another size better** → [Detect From Size](#detect-from-size), then resize again.
- **"The sizes were matched to ... in different ways"** → the sizes can differ in more than size: set **Match By** so they're all matched one way.
- **"'From' and 'To' differ by ... cm in places"** → check there (often the chest) for creases, and move details tied to the skin, like piercings, by hand.
- **Several sizes and one is refused** → no size gets a key: every size is matched before any key is written.
- **A problem box shows above Resize** → it says what's missing.

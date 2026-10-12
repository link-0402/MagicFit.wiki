# Auto Resize

**Auto Resize** moves clothing from one body to another, for example from an outfit made for one body mod to another body mod, or from another game's body to your FFXIV body. It adds the result to each mesh as a new shape key, so you can switch it on and off.

A shape key is a saved alternative shape of a mesh that you can blend in with a slider (see the [Glossary](Glossary#shape-keys)).

![The Auto Resize tab with From Body and To Body picked, the Match Sliders section, and the Subdivide for Sizes, Remove Keys and Resize buttons](images/auto-resize/panel.png)

## Before you start

- You need two bodies in your Blender file: the one the clothing fits now, and the one you want it to fit. Bring in bodies from other files with **File → Append**.
- The two bodies can be:
  - two shape keys of one body, such as a body mod's different styles,
  - that body at other sizes, several at once (see [Sizes](#sizes)),
  - two different bodies. Another body mod with the same UV layout (how the texture wraps, see the [Glossary](Glossary#uv-map)), or any body the clothing was made on, like an outfit's own body from another game.
- The other shape keys of the bodies count as they are set. If the target should have, say, a medium chest, set that on the body first, or pick both with [Sizes](#sizes).
- If a body comes in several pieces, join them into one object first (on a copy).
- **From must be the shape the clothing fits.** For clothing made on a real body, resize from that body, not from a conversion shape key, which only approximates it.

## The common jobs

**From Body** is the body the clothing fits now. **To Body** is the body you want it to fit. Leave **To Body** empty to go to another shape key of the From Body.

| Job | From Body | From Shapekey | To Body | To Shapekey |
| --- | --- | --- | --- | --- |
| Outfit made for another body mod to yours | The body mod the outfit was made for | | Your body | |
| Your body's base shape to one of its styles | Your body | | | The style's key |
| One of your body's styles back to the base shape | Your body | The style's key | | |
| Another game's outfit to your body | The outfit's own body, lined up with it | | Your body | |

For other sizes of a body (Medium, Large and so on), use [Sizes](#sizes) instead of shape keys.

## Step by step

1. Open the **Auto Resize** tab.
2. Pick the **From Body**, the body the clothing fits now.
3. Pick the **To Body**. Leave it empty to go to another shape key of the From Body.
4. To start from or go to a shape key, turn on **Use Shapekeys** and pick **From Shapekey** and **To Shapekey**. Leave a key empty to use the body as it looks now.
5. Select all of the clothing's meshes, so its parts stay together.
6. Click **Resize**.

## What you get

- A new shape key on each mesh, named after the To Shapekey (or the **Key Name**). It's turned on, and the mesh's other keys are turned off.
- Turn the key off to compare, set it halfway for an in-between size, or keep fitting it with [Body Fit](Body-Fit).
- Auto Resize doesn't change Body Fit's body for you. Its report says what to set to check the fit. Then fix what still clips with [Body Fit](Body-Fit).
- **Resizing again** starts from the shape the clothing fits the From Body in, even while it shows a key Auto Resize made. Resizing to Medium and then to Small gives two keys, both made from the large shape.
- A key made for the same size from the same shapes and settings is kept as it is, and so is one you fixed by hand since. Auto Resize makes it again when the clothing, the bodies or the settings changed and nobody touched it. Delete a key to have it made again anyway.
- Custom normals (the saved shading directions) turn with the shape, so they need no fixing.

## Settings

| Setting | What it does |
| --- | --- |
| From Body | The body the clothing fits now. |
| To Body | The body to fit to. Empty: the From Body. |
| Match By | How different bodies are matched: Auto, Vertices, UV Map or Shape (see below). Only used when the To Body is a different mesh. |
| Match Sliders | Folded section: sets the From Body's sliders (Squeeze, Squish, Push-Up...) to a body imported from a mod. See [Match Sliders](#match-sliders). |
| Sizes | Resize to other sizes of the body, picked in its section, without switching the body yourself. Only shown for a body with shape keys. See [Sizes](#sizes). |
| Use Shapekeys | Resize from or to shape keys. Off by default. |
| From Shapekey | The From Body's key the clothing fits. Empty: the body as its keys show it. |
| To Shapekey | The To Body's key to fit to. Empty: the body as its keys show it. |
| Key Name | Name of the new shape key. Empty: the To Shapekey's name, the sizes that change, the To Body's, or "Resized". With several sizes, each key is named after its size, after the Key Name. |
| Subdivide for Sizes | Button above **Resize**. Cuts the selected meshes' faces where the body changes shape within them, before resizing. See below. |
| Remove Keys | Button next to **Subdivide for Sizes**, taking half the row. Removes every key Auto Resize made on the selected meshes, from the panel or an export, those fixed by hand too. A mesh showing one goes back to the shape it was resized from. Ctrl+Z brings them back. |

### Advanced settings

These are folded away under **Options**.

| Setting | What it does |
| --- | --- |
| Smoothing | How widely the body's change is averaged at the skin (about 1 cm). |
| Bridge Creases | Clothing spans creases a ball this size can't roll into (default 8 cm). 0 follows the skin everywhere. |
| Rigid Parts | Loose parts smaller than this keep their shape (default 4 cm). 0 turns it off. |
| Keep Close | Brings tight clothing back to its old distance from the body afterwards, and pushes clothing the body came out through back over it (on by default). |

### Match By: which should I pick?

**Leave it on Auto unless** the report shows it matched the bodies wrongly, or you know the bodies are of a kind that needs a specific choice. **Match By** tells Auto Resize which spot of the To Body each spot of the From Body is, when they're different meshes.

| Choice | Use it when |
| --- | --- |
| Auto (default) | Always, to start with. It picks by vertices for a copy of the From Body, else by UV map when the bodies share a layout, else by shape. The report says which it used. |
| Vertices | The To Body is a copy of the From Body in another shape (same points, vertex by vertex). |
| UV Map | Both bodies were made for the same skin textures. Several popular body mods share one layout, so each spot of the texture is the same spot on both bodies. |
| Shape | The bodies are of any kind, like an outfit's own body from another game (see [Clothing from another game](#clothing-from-another-game)). Each spot of the From Body goes to the closest spot of the To Body that faces the same way, so the two bodies must lie on each other. |

With **Shape**, hands, feet and heads aren't matched (heeled feet would land on flat ones). They follow the arms, legs and neck.

With **UV Map**, Resize refuses bodies that don't match well enough, like bodies with different layouts.

### Subdivide for Sizes: when to turn it on

Use it on low-poly clothing (few, large faces) when the body changes shape inside a face, like a pointier nipple or the underside of a bigger breast. Such a face can't follow that bend, so Keep Close lifts it, which can show as a small tent.

Select the clothing and click **Subdivide for Sizes**, then resize again. It cuts the faces where the body changes shape between the From Body and the sizes picked (or the To Body). Faces where the body just grows or shrinks evenly aren't cut.

- **Levels** cuts again where it still needs to (up to 3).
- **Tolerance** (0.5 mm) is how far a face's middle must move differently from its corners before the face is cut.
- It keeps weight groups, UV maps, shape keys and custom normals, and leaves skin meshes alone.
- It adds vertices for the game too (a top's chest went from 61,800 to 65,900). Use it only on clothing that needs it.
- Shape keys made before were made for the old faces, so resize again after subdividing.

### Keep Close: when to turn it off

**Keep Close** is on by default and is what you want for most clothing. It keeps tight clothing at its old distance from the body, and keeps the body covered: where the body would come out between the clothing's vertices (a nipple or a breast growing under a low-poly top), the faces over it are pushed out, and so is clothing that sank into the body.

It only ever pushes outward, never turns a face over, and leaves the skin where it is. Turning it off gives the plain result of the body's change, without this correction.

## Sizes

**Sizes** resizes to other sizes of a body without you switching them, so the body keeps showing the size the clothing fits. There's no need to copy the body and set its shape keys by hand. It works with any body whose shape keys follow settings (read from the keys' drivers, the rules that link them to the body's settings):

- **Bodies with a settings panel:** chest and leg sizes, body styles, the butt and hip options and the rest of what the panel sets.
- **Settings kept as custom properties** on a driver object. Numbers are named after the shape keys they turn on, or after their description where it lists them ("0-Default Type 1-NippleInV3...").
- **A body whose keys nothing drives:** its keys are the sizes, each on or off.

### Step by step

1. Pick the body as the **From Body**, while the body shows the size the clothing fits. Leave the **To Body** empty (or pick another body: its sizes are listed instead).
2. Turn on **Sizes**. Every setting starts at what the body shows now. The **From** line below the list says which.
3. Click the values to resize to. **Shift-click** to pick several. Every combination of the values picked is a size, as the **To** line lists them.
4. Select the clothing and click **Resize**, or **Resize to N Sizes**.

### What you get

- Each size becomes a shape key named after what changes, like `Medium`. When a size changes several settings, its name lists them.
- One size is turned on. With several, the clothing keeps showing its own shape and the keys wait, turned off.
- The sizes come out as the body would show them: the shape keys that go with a setting, such as corrections and each chest size's own keys, are switched along.
- The settings are listed from head to toe. Those that barely reshape the body (nails, nipples and the like) are under **More**.
- The refresh button in the section's header lists the body's settings again and starts over from what the body shows.

### Body parts and skin are handled separately

- **Body parts are left out.** Meshes whose own shape keys follow the same settings, like a body's separate torso, waist, hands and feet, or clothing whose keys were transferred from the body, aren't resized. Resize says which it left out.
- **Skin meshes without such keys,** like a top's own skin from a mod imported from the game, follow the body's surface exactly. Clothing over the skin goes along with it, and with **Keep Close**, clothing lying on its own skin keeps its distance from that skin.

### If it doesn't work

- **Sizes says it can't read a setting** → Sizes needs the body's own script running, as the body's settings panel does. If Blender didn't run it when opening the file, Sizes says which setting it can't read.
- **A problem box appears above the Resize button** → read it: it says what is missing before Resize can run.

<details>
<summary>Behind the scenes (optional reading)</summary>

**How skin is told apart.** Skin is what's drawn with the game's skin material (the `mt_c0201b0001_...` materials of the common body layouts), and any mesh with nine tenths of its vertices within 1 mm of the From Body.

Skin a mod's author reshaped under a top (lifted or pressed in by a few millimeters) keeps its shape: each spot keeps its distance from the body. Skin standing more than 3 mm off the body follows it less, and from 6 mm on it's resized like clothing.

Resized like clothing, skin would land a few millimeters off the body where it changes a lot (under and around large breasts), and the clothing resized around the body would clip through it.

Clothing over the skin goes along with it: fully within 5 mm of it, less up to 1.5 cm off.

</details>

## Match Sliders

A body mod is a devkit body with its sliders set some way: a chest's Squeeze, Squish and Push-Up, say. To resize clothing for that body, the devkit's body must show the same sliders. **Match Sliders** reads them off the mod's body for you.

### Step by step

1. Import the mod's body (with Instant Edit, say). It must lie on the From Body as the game shows it. A body exported from the same devkit does.
2. Set the From Body's sizes (chest size, Rue, Lavabod...) to the mod's yourself. Match Sliders only sets the sliders.
3. On the **Auto Resize** tab, open **Match Sliders**, pick the imported body as the **Mod Body**, and click **Match Sliders**.

### What you get

- The From Body's sliders set to the mod's, rounded to 0.01. The report lists them, with how far apart the bodies still are on average. Ctrl+Z undoes it.
- Sliders are the body's shape keys nothing drives and that aren't muted, so on the devkit's Mannequin the keys of the chest size it shows (and the few others it leaves free, like Bibo Arms). Sliders that move nothing under the mod's body (Heels, for a torso) stay as they are, and so do those that make no difference to the fit.
- A body part like a separate Torso isn't set along. Copy the values over, or let your devkit sync it.

### If it doesn't work

- **The report warns the bodies are still far apart** (more than 0.5 mm on average) → the sizes differ (another chest size, Lavabod or Rue), or the mod's body isn't lined up with the From Body.
- **It says the body doesn't lie on what the sliders move** → pick the mod's body itself, not a piece of it the sliders don't move (like the neck), and check it lies on the From Body.

## Clothing from another game

Clothing ripped from another game usually comes with the body it was made on. You resize from that body to your FFXIV body.

### Step by step

1. Join the outfit's body into one mesh, if it comes in pieces.
2. [Line Up](Line-Up) the outfit and its body together, so both sit on your FFXIV body. Selecting one mesh is enough when they share an armature (a skeleton). When each mesh came with its own copy of the armature (Cyberpunk 2077), select them all.
3. On the **Auto Resize** tab, pick the outfit's body as the **From Body** and your FFXIV body as the **To Body**.
4. Select the outfit's meshes and click **Resize**. **Auto** matches the bodies by shape.

### What you get

- The clothing keeps how it sat on its own body. Loose parts stay loose, and tight ones end up as close to your FFXIV body as they were to their own body.
- Clipping drops to about what the outfit already had on its own body.
- Delete the outfit's body afterwards, or keep it for another resize.

### What to check afterwards

- **The chest,** where the bodies differ most. Shape matching knows no anatomy. With a much larger or higher bust than your FFXIV body's, clothing can crease along the old underbust. Details tied to the skin (a piercing, a seam under the breasts) slide by 1 to 2 cm. Auto Resize warns when the bodies differ by more than 3 cm.
- **Shoes and gloves** follow the legs and arms, so your body's toes can poke through heeled boots.
- **The rest of the clipping:** the few percent the outfit had on its own body. Fix it with [Body Fit](Body-Fit).

## If it doesn't work

- **Bunched-up or creased clothing after a very large change** (for example from a body with a small chest to one with a much larger chest) → a few small creases under the breasts can remain. Fix them with [Body Fit](Body-Fit).
- **Small details are gone** (a deeper navel) → the change is smoothed over. Fix what's left with [Body Fit](Body-Fit).
- **A small tent over the chest on low-poly clothing** → the faces can't follow a body that bends within them. Use **Subdivide for Sizes**, then resize again.
- **Clothing sinks into creases that get deeper, or bridges too much** → adjust **Bridge Creases**. Raise it (15 cm) to bridge more, but it can push out clothing meant to hug the body. 0 turns it off.
- **Resize refuses the bodies** → with **UV Map**, the bodies don't match well enough (bodies with different layouts). Try **Shape**.
- **The report warns the bodies differ by more than 3 cm** → check the chest afterwards (see [Clothing from another game](#clothing-from-another-game)).
- **A body is split into pieces** → join its parts into one object first (on a copy).

## Tips

- A necktie that stuck out over large breasts still sticks out over small ones: hanging parts keep their angle.
- Rings, studs and buckles smaller than 4 cm move without changing shape. So do meshes set to Rigid in [Weight Transfer](Weight-Transfer#masks-and-rigid).

<details>
<summary>Behind the scenes (optional reading)</summary>

**How the whole outfit moves.** It moves as one smooth piece. Each point follows how the body around it moves. Tight clothing keeps hugging the skin, and loose parts keep their shape. Layers keep their thickness and touching parts stay together. Tools that bind each vertex to its closest body point (Data Transfer, Surface Deform) tear under the breasts and across the cleavage. Auto Resize doesn't.

**Small steps.** Large changes are done in small steps, so cloth doesn't fold where the body changes a lot in a short distance.

**Bridge Creases** (8 cm) keeps clothing from sinking into creases that get deeper. A dress hanging from medium breasts keeps hanging from large ones instead of wrapping into the fold under them. Skin-tight clothing still follows the skin. It bridges in a curve. Clothing down in a crease moves with the smoothed-over surface only from halfway up from the skin, fully at it. A corset's front and what hangs on it, lying on the breastbone at the bottom of the cleavage, stay on the breastbone instead of sinking with the surface over it, so the layers don't get pushed through each other.

**Rigid Parts.** Parts smaller than 4 cm (rings, studs, buckles) move without changing shape. Parts lying on the body (piercings, the links of a chain on the skin) follow its surface like skin and grow or shrink with it, so a chain doesn't come apart between its links. Parts hanging off it, like a pendant, keep their size. Parts partly on it (a ring on a strap) move along with the body without turning. Rigid parts that touch each other count as one part when they are small together (a piercing's bar and balls). In a longer group, like a chain hanging into the cleavage, the links lying on the body follow its surface and the links touching them take that move in turn, fading over about four links, so the chain doesn't come apart between the links that lie on the body and those that don't.

**Distance to the body.** The clothing keeps its distance to the body: where it clipped before, it clips about as much after.

**Match By details.** With **UV Map**, each spot of the texture is the same spot on both bodies, even where one keeps a part a whole square of the UV map away from where the other does (a texture repeats). Resize doesn't refuse bodies for islands of the UV map only one body has (a third of it at most, like extra detail drawn where the other layout leaves the texture empty). The parts around them carry the clothing there.

</details>

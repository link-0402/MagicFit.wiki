# Customize+

[Customize+](https://github.com/Aether-Tools/CustomizePlus) is a Dalamud plugin for FFXIV. Its templates change the proportions of a character's body in game, such as longer legs or a different bust. The **Customize+** tab shows a template on your armatures in Blender exactly as the game does. That lets you check how clothing sits on a customized character, posed or animated, before you export. It never changes your armatures, poses or animations. It replaces the Bustomize add-on.

Body, face and hair can each have their own armature (skeleton). The template is shown on all of them.

![The Customize+ tab with a pasted template and the Apply button](images/customize-plus/panel.png)

## Before you start

- Have your armatures in the scene, the same ones you want to preview.
- Have the template ready in the Customize+ plugin in the game.

## Step by step

1. In Customize+, open the template and click its **Copy** button. A profile's **Copy** button works too.
2. In Blender, open the **Customize+** tab and click the paste button next to **Template**. The panel shows the template's name, how many bones it changes and which armatures it applies to.
3. Pick which armatures show it. **All Armatures** (default) applies it to every armature with matching bones and takes an earlier template off the others. **One Armature** limits it to the one you pick.
4. Click **Apply**.

## What you get

- The template is shown on top of your armatures, and you can pose and animate freely. It stays on top, like in the game.
- **Alt Shift C** turns it off and on, in any mode. To change the key, open the add-on's preferences, or right-click **Turn Off** and choose **Change Shortcut**.
- **Remove** takes the template off for good.
- Every template version Customize+ copies can be pasted, including old profiles and raw template JSON.
- It works on armatures from any importer and every race. [This reference](https://github.com/link-0402/MagicFit/blob/main/docs/race-skeletons.md) lists how the races' skeletons differ.

## Settings

| Setting | What it does |
| --- | --- |
| **Template** | The pasted Customize+ template. Use the paste button next to it. |
| **All Armatures** / **One Armature** | Which armatures show the template (default **All Armatures**). |
| **Scale**, **Rotation**, **Position** | Which parts of the template to apply (all three by default, like the game). Click **Apply** again after changing them. |
| **Bust Size** | See [Bust Size](#bust-size) below. |
| **Apply** | Shows the template. |
| **Turn Off** / **Turn On** | Switches the template off and on without removing it. |
| **Remove** | Takes the template off for good. |

## If it doesn't work

- **The exported model has the template baked in** → turn Customize+ off before exporting. An exporter that applies modifiers (effects on a mesh) bakes the template in.
- **A mesh you added later doesn't show the template** → meshes added after **Apply** aren't included. Click **Apply** again. The panel tells you when.
- **Changes to the armature's bones or rest pose don't show** → click **Apply** again; the panel tells you when. Bones that [Hair Weights](Hair-Weights) and [Face Weights](Face-Weights) add show right away.
- **Racial scaling and height don't show** → they are not part of a template. Set up the body shape you want in Blender.
- **An armature doesn't show the template** → armatures with all bones at the origin (Instant Edit makes these for imported models) can't show a template. Those bones are skipped, and **Apply** says which.

<details>
<summary>Behind the scenes (optional reading)</summary>

**Apply** adds a hidden copy of each armature (named like "C+ Skeleton") and a "C+ Armature" modifier on each mesh. The original modifier stays but is switched off. Turning Customize+ off removes these again, leaving everything exactly as before.

</details>

## Bust Size

**Bust Size** matches the Bust Size slider of the game's character creator (0 to 100). It works with or without a template.

### Step by step

1. On the **Customize+** tab, tick **Bust Size**.
2. Set your character's value.
3. Click **Apply**.

After that, the slider updates right away. **Alt Shift C** turns it off and on along with the template.

### What you get

- At 50, the breasts keep the model's size.
- At 0 they are about 80 to 92 % as big, and at 100 about 108 to 120 %, depending on the direction.
- Lalafells never go below the model's size. Magic Fit recognizes their skeletons, and the panel shows "(Lalafell)".
- It also scales the IVCS and YAS breast bones that modded bodies use.

### If it doesn't work

- **A male character shows a bust** → male characters get no bust size in the game, so leave **Bust Size** off for them.
- **The size differs from the game** → mods that change racial scaling (in Penumbra) change these ranges in the game, but not here.

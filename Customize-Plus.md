# Customize+

The **Customize+** tab shows a [Customize+](https://github.com/Aether-Tools/CustomizePlus) template on your armatures the way the game does, so you can check weights and clipping on your own proportions. It's only a preview: your armatures and meshes stay as they are.

![The Customize+ tab](images/customize-plus/panel.png)

1. In the Customize+ plugin, click the template's (or profile's) **Copy** button.
2. In Blender, click the paste button next to **Template**.
3. Pick **All Armatures**, or **One Armature** and choose it. Left empty, that is the body's armature, or the active object's.
4. Click **Apply**.
5. **Turn it off before you export**, with **Turn Off** or **Alt Shift C**, or the template is baked into the export.

- **Alt Shift C** turns it off and on, with the mouse over the 3D Viewport. You can change the key in the [preferences](Installation-and-Setup#preferences).
- **Remove** takes it off for good.
- While it's on, each mesh has a **C+ Armature** modifier, and its own Armature modifier is off. Don't apply or delete them: **Turn Off** and **Remove** put everything back.

| Setting | Default | What it does |
| --- | --- | --- |
| **Scale**, **Rotation**, **Position** | on | Which parts of the template to show. Click **Apply** again after changing them. |
| **Bust Size** | off, 50 | The character creator's Bust Size slider. 50 is the size of the model. It works without a template too, and shows right away once applied. |

## If it doesn't work

- **"Not a Customize+ template"** → click **Copy** in Customize+ again, then paste.
- **"No armature has the template's bones"** → import the body with its FFXIV armature.
- **"'...' isn't included: Apply again"** or **"Bones of '...' changed: Apply again"** → click **Apply**.
- **"No mesh follows '...'"** → give the mesh an Armature modifier with this armature, then click **Apply** again.
- **"... bones without a rest pose (at its origin), left out"** → this armature's bones all sit at one point (Instant Edit imports). Use an armature with a real rest pose, such as a devkit's.
- **"Not in any armature, left out: ..."** → usually fine: your model doesn't have those bones.
- **"Leave the Edit Mode of '...' first"** → the armature is in Edit Mode.
- **A male character shows a bust** → leave **Bust Size** off for male characters.
- **A Lalafell doesn't get smaller with Bust Size** → theirs never goes below the size of the model.

# Customize+

The **Customize+** tab shows a [Customize+](https://github.com/Aether-Tools/CustomizePlus) template on your armatures exactly as the game does, without changing them.

![The Customize+ tab](images/customize-plus/panel.png)

## Step by step

1. In the Customize+ plugin, click the template's (or profile's) **Copy** button.
2. In Blender, click the paste button next to **Template**.
3. Pick **All Armatures** or **One Armature**.
4. Click **Apply**.

**Alt Shift C** turns it off and on. With **All Armatures**, turning it on also puts it on armatures you imported since **Apply**. **Remove** takes it off for good.

## Settings

| Setting | What it does |
| --- | --- |
| **Scale**, **Rotation**, **Position** | Which parts of the template to apply. Apply again after changing. |
| **Bust Size** | The character creator's Bust Size slider (0-100, 50 = model's size). |

## If it doesn't work

- **Export has the template baked in** → turn Customize+ off before exporting.
- **A new mesh or changed bones don't show it** → click **Apply** again.
- **An armature doesn't show it** → its bones all sit at the origin (Instant Edit imports); **Apply** lists them.
- **Male character shows a bust** → leave **Bust Size** off for male characters.

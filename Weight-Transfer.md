# Weight Transfer

**Weight Transfer** copies the body's [weights](Glossary#weights) onto clothing, so it moves with the body.

![Weight Transfer panel](images/weight-transfer/panel.png)

1. Open **Weights → General**.
2. Pick the **Body** below the tabs ([The Sidebar](The-Sidebar)).
3. Make the clothing mesh active (Object or Weight Paint mode).
4. For several meshes, select them all and turn on **Apply to All Selected** (arrow left of the button).
5. Click **Transfer Weights**. **Ctrl Z** undoes it.

Fix details afterwards with the [Weight Brushes](Weight-Brushes). [Locked groups](Glossary#locked-groups) are never changed.

| Setting | What it does |
| --- | --- |
| **Transfer Mask** | Only transfer where this group has weight. |
| **Inpaint Mask** | Fill these points from their neighbors instead of the body (thongs, crotch strips). |
| **Rigid** | Hard parts (buckles, rings) move as one piece. Transfer them together with what they're attached to. |
| **Use Deformed: Body / Meshes** | Use shape keys and modifiers. Turn **Meshes** off if Mirror or Subdivision isn't applied. |
| **Partial Reweight** | Only replace weights near the body, fading into the old ones. |
| **Max Groups** | Bone weights per point (8; use 4 for VRChat/Unity). |

## If it doesn't work

- **Error about loose parts that can't be filled** → shrink the Inpaint Mask. **Utilities → Select Rejected Loose Parts** finds them.
- **A thong pulls apart when the legs spread** → put it in the **Inpaint Mask**.
- **A skirt doesn't swing** → run [Skirt and Heel Weights](Skirt-and-Heel-Weights) afterwards.
- **Belts or flaps drift off the cloth** → use [Connect Parts](Connect-Parts).

Coming from [Robust Weight Transfer](https://jinxxy.com/SentFromSpaceVR/robust-weight-transfer)? This replaces it; its matching settings are gone, and meshes are always matched in the rest pose.

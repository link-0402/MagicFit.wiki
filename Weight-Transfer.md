# Weight Transfer

**Weight Transfer** copies the body's [weights](Glossary#weights) onto clothing, so it moves with the body.
The weight transfer logic is originally based on Robust Weight Transfer, but various optimizations have been made, with some being specific to FFXIV skeletons.

![Weight Transfer panel](images/weight-transfer/panel.png)

1. Open **Weights → General**.
2. Pick the **Body** below the tabs ([The Sidebar](The-Sidebar)).
3. Make the clothing mesh active (Object or Weight Paint mode).
4. For several meshes, select them all and turn on **Apply to All Selected** (arrow left of the button). The line under the button says which meshes get weights.
5. Click **Transfer Weights**. **Ctrl Z** undoes it.

On a bound mesh in the rest pose, the transfer checks how tight fabric follows the back of the thighs during strides and hip bends. Check the result in motion, especially where the legs meet. Use the [Weight Brushes](Weight-Brushes) for local fixes. [Locked groups](Glossary#locked-groups) are never changed; the new weights share what they leave.

| Setting | What it does |
| --- | --- |
| **Transfer Mask** | Only transfer where this group has weight. |
| **Inpaint Mask** | Fill these points from their neighbors instead of the body (thongs, crotch strips). |
| **Rigid** | For rings and buckles, turn this on only for the metal object. Select the fabric with it and use **Apply to All Selected**. Fabric vertices within 2 mm follow the metal. The hold fades along the fabric over the size of the piece, up to 3 cm. Strong bone scaling can still stretch the metal. |
| **Soft** (next to **Rigid**) | Pieces longer than 8 cm, like chain straps, bend gently along the body. They stay in place. A chain between the breasts keeps its width under larger breasts. Smaller pieces move as one piece, as with **Rigid**. |
| **Use Deformed: Body / Meshes / Pose** | **Body** and **Meshes** use shape keys and modifiers. Turn **Meshes** off if Mirror or Subdivision isn't applied. If **Body** is off and the body's shape keys or modifiers move it or change its weights, the transfer warns. **Pose** (off by default) also matches in the pose the body shows, such as legs apart. It needs **Body** on and **With Customize+** off. |
| **With Customize+** (needs [Customize+](Customize-Plus) on) | Fits the cloth to the body's Customize+ template: where the template's bigger thighs or butt would push the skin through the cloth, the cloth follows that skin, and a thong over the butt cleft is lifted out of it. Without it, the cloth follows a typical template with thicker thighs and butt. |
| **Partial Reweight** | Only replace weights near the body, fading into the old ones. |
| **Smooth Crotch** (in **Settings**, off by default) | Averages the weights of the cloth between the legs once, so it stretches less when the legs part. The cloth then follows the body less closely there, so tight bottoms can clip at the crotch when moving. Has no effect with **With Customize+**, a **Pose** transfer or **Rigid**. |
| **Seam Sync** (in **Settings**) | Gives touching edges the same weights, so seams don't open. With **Apply to All Selected**, also where the selected meshes meet. |
| **Fill In Together** (in **Settings**, off by default) | Also fills in what the body can't give across the selected meshes, as if they were one mesh. |
| **Max Groups** | Bone weights per point (8; use 4 for VRChat/Unity). |

## If it doesn't work

- **Error about loose parts that can't be filled** → shrink the Inpaint Mask. **Utilities → Select Rejected Loose Parts** finds them.
- **A thong pulls apart when the legs spread** → put it in the **Inpaint Mask**.
- **A thong or bikini bottom sinks into the butt with your Customize+ template** → turn on Customize+ and **With Customize+**, and transfer again.
- **Shorts stretch between the legs when the legs part** → turn on **Settings → Smooth Crotch** and transfer again.
- **A skirt doesn't swing** → run [Skirt and Heel Weights](Skirt-and-Heel-Weights) afterwards.
- **Belts or flaps drift off the cloth** → use [Connect Parts](Connect-Parts).

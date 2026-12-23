# Skirt and Heel Weights

**Skirt Weights** makes skirts swing like the game's; **Heel Weights** keeps heels and boots stiff below the ankle.

## Skirt weights

![Skirt sub-tab](images/skirt-and-heel-weights/skirt-panel.png)

1. Give the skirt body weights first ([Weight Transfer](Weight-Transfer)).
2. Open **Weights → Skirt** and pick the **Body**.
3. In Object Mode, click the skirt mesh to make it active. For several meshes, select them and turn on the arrow left of the button.
4. Click **Skirt Weights**. Leave **Auto** on.
5. Fix spots with **Paint Skirt Weights**. The brush paints toward what the button gives with the current settings.
6. Belts and trims on the skirt: run [Connect Parts](Connect-Parts) again.

With **Auto**, the cloth follows the body only where a bigger butt or thighs would come through it, and the rest hangs from the skirt bones and swings. Turn it off to set that yourself:

| Setting (Auto off) | Default | What it does |
| --- | --- | --- |
| **Blend Start** | 0 m | Height above the hips where the skirt bones start. Nothing above it changes. |
| **Blend Length** | 0.4 m | How far below that they have taken over fully. |
| **Skin Weight** | 1 | How much body weight stays where cloth lies on the body. |
| **Skin Distance** | 0.07 m (7 cm) | How far from the body **Skin Weight** fades out. |
| **Body Weight** (Options) | 0 | Body weight kept all over the skirt. Raise it so the skirt follows the legs. |

These count either way, under **Options**:

| Setting | Default | What it does |
| --- | --- | --- |
| **Spread** | 1.5 | How far each chain of skirt bones reaches sideways. |
| **Joint Blend** | 0.1 m (10 cm) | How softly the skirt bones blend into each other. |
| **Max Groups** | 8 | The most bones a point can follow. |

- **Everything on the skirt bones:** turn **Auto** off, set **Skin Weight** to 0 and **Blend Length** to 0.001.
- **Sleeves, gloves and hair** on the same mesh are left alone, however low they hang.
- **Buttons and buckles** set to **Rigid** in [Weight Transfer](Weight-Transfer#settings) stay stiff with the button. The brush can still bend them.
- **"...% of the weight below the hips kept on the body"** is for your information. A high number means the skirt is tight and swings less.

### If it doesn't work

- **"Armature '...' has no skirt bones (j_sk_...)"** → use an armature with the `j_sk_` bones, such as a devkit's.
- **"Skirt needs an Armature modifier"** → give the skirt an Armature modifier with the body's armature. The same goes for Heels.
- **"The body has no butt weights, so Auto didn't test them"** (or "no thighs weights") → pick a body weighted to those bones, such as a devkit's.
- **"Auto needs a body weighted to the butt or thighs"** → the wrong mesh is picked as **Body**.
- **"... clip more than 2 mm into the scaled body"** → move the cloth out a little with [Body Fit](Body-Fit) and click **Skirt Weights** again.
- **"Nothing changed: no part of the mesh hangs below Blend Start, or it has its skirt weights already"** → check that the right mesh is active.
- **Capes or slit skirts swing oddly** → set **Spread** to 1.
- **The skirt sits skewed in game** → change pose once before you judge it. Right after loading, the physics can still be off.

## Heel weights

![Heels sub-tab](images/skirt-and-heel-weights/heel-panel.png)

1. Give the shoe body weights first ([Weight Transfer](Weight-Transfer)).
2. Open **Weights → Heels**.
3. Set **Toe Bend**: 0 for high heels, up to 1 for flat shoes and boots.
4. Select the shoe **and the foot's skin mesh**, and turn on the arrow left of the button. If only the shoe is stiff, the toes bend through it.
5. Click **Heel Weights**. Fix spots with **Paint Heel Weights**.

The mesh picked as **Body** changes too if it is selected. Work on a copy if your devkit's body should stay as it is.

| Setting | Default | What it does |
| --- | --- | --- |
| **Ankle Height** | 0.02 m (2 cm) | Height above the ankle joint where calf and ankle share the weight evenly. |
| **Ankle Blend** | 0.12 m (12 cm) | Height over which the calf hands over to the ankle. Higher is softer. |
| **Toe Bend** | 0 | How much the toes bend. 0 keeps the whole foot stiff. |

- **"Nothing changed: no part of the mesh is below the ankle, or it has its heel weights already"** → check that the right mesh is active and sits on the foot.
- **"Everything painted is above the ankle"** → paint lower, or raise **Ankle Height** or **Ankle Blend**.

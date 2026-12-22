# Skirt and Heel Weights

**Skirt Weights** makes skirts swing like the game's; **Heel Weights** keeps heels and boots stiff below the ankle.

![Skirt sub-tab](images/skirt-and-heel-weights/skirt-panel.png)

## Skirt weights

1. Give the mesh body weights first ([Weight Transfer](Weight-Transfer)).
2. Open **Weights → Skirt** and pick the **Body**.
3. Click **Skirt Weights** (the arrow next to it does all selected meshes; the line under the button says which).
4. Fix spots with **Paint Skirt Weights**.

| Setting | What it does |
| --- | --- |
| **Auto** | On: body weight stays only where the cloth would go into the body when Customize+ scales the butt and thighs; the rest hangs from the skirt bones, fully from 25 cm below the hips. The settings below are for Auto off. |
| **Blend Start** / **Blend Length** | Where the skirt bones start and fully take over. |
| **Skin Weight** | Body weight kept where cloth lies on the body. At 0 the top of the skirt still blends from the body over **Blend Length**; set that to 0.001 to put it all on the skirt bones. |
| **Body Weight** (Options) | Body weight kept everywhere; raise so the dress follows the legs. |

- With **Auto**, layers lying on each other (a lining under the cloth) get the same body share, so they swing together.
- A mesh set to **Rigid** in [Weight Transfer](Weight-Transfer) (buttons, buckles) keeps one set of weights per piece with **Skirt Weights** and **Heel Weights** too.
- **Skirt bones missing** → the armature needs the `j_sk_` chains.
- **"The body has no butt weights, so Auto didn't test them"** → pick a body weighted to the butt bones (`iv_shiri`), such as a devkit body.
- **Judge it in game after one pose change**: right after loading, the skirt's physics can still sit skewed.
- **Capes or slit skirts swing oddly** → set **Spread** (Options) to 1.

## Heel weights

1. Give the shoe body weights first.
2. Open **Weights → Heels**.
3. Set **Toe Bend**: 0 for high heels, 1 for flat shoes and boots.
4. Click **Heel Weights**. Fix spots with **Paint Heel Weights**.

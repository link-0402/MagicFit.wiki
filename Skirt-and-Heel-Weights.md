# Skirt and Heel Weights

**Skirt Weights** makes skirts swing like the game's; **Heel Weights** keeps heels and boots stiff below the ankle.

![Skirt sub-tab](images/skirt-and-heel-weights/skirt-panel.png)

## Skirt weights

1. Give the mesh body weights first ([Weight Transfer](Weight-Transfer)).
2. Open **Weights → Skirt** and pick the **Body**.
3. Click **Skirt Weights** (the arrow next to it does all selected meshes).
4. Fix spots with **Paint Skirt Weights**.

| Setting | What it does |
| --- | --- |
| **Blend Start** / **Blend Length** | Where the skirt bones start and fully take over. |
| **Skin Weight** | Body weight kept where cloth lies on the body. 0 swings freely. |
| **Body Weight** (Options) | Body weight kept everywhere; raise so the dress follows the legs. |

- **Skirt bones missing** → the armature needs the `j_sk_` chains.
- **Capes or slit skirts swing oddly** → set **Spread** (Options) to 1.

## Heel weights

1. Give the shoe body weights first.
2. Open **Weights → Heels**.
3. Set **Toe Bend**: 0 for high heels, 1 for flat shoes and boots.
4. Click **Heel Weights**. Fix spots with **Paint Heel Weights**.

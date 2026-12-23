# Body Fit

**Body Fit** gets clothing out of the [body](Glossary#the-body) and pulls loose clothing in. Layers keep their thickness.

![Body Fit pushing a dress out of the thighs](images/body-fit.gif)

The **Body Fit** tab has more tools with pages of their own: [Move and Slide](Move-and-Slide), [Clipping](Clipping) and [Squish](Squish).

## Which button?

| You want to... | Use |
| --- | --- |
| Get the skin out of a whole outfit at once | [Fit Garment](#fit-garment) |
| Push out one part, all at once | [Push Out Selection](#push-out-selection) |
| Fix spots by hand, or pull loose cloth in | [Fit to Body](#fit-to-body) |

All three are on **Body Fit → Fit**. **Fit Garment** shows in Object Mode, **Push Out Selection** in Edit Mode. They use the **Body** below the tabs and the **Offset**, and change the active [shape key](Glossary#shape-keys) if the mesh has any, so pick the right one first.

## Fit Garment

![The Fit sub-tab](images/body-fit/panel.png)

1. Pick the **Body** and set the **Offset** (1 mm is fine for most clothing).
2. In Object Mode, select all pieces of the outfit.
3. Click **Fit Garment**.

Wherever skin shows through, all the clothing around moves out by the same amount and fades off. Layers, seams and buttons stay together, and folds keep their shape. Pieces you don't select stay as they are.

- It only fixes places where skin can be seen. Clothing inside the body where nobody sees it, such as between touching thighs, stays.
- With the [Customize+](Customize-Plus) preview on, it fits the clothing both with and without the template. The clothing needs weights for that.
- **A few places still show:** brush them out with **Fit to Body**.

## Push Out Selection

1. In Edit Mode, select the part to fix. For a whole piece, hover it and press **L**.
2. Click **Push Out Selection**. Every selected vertex that's inside the body or too close moves out to the **Offset**.

It uses **Auto Smooth** and the **Layers** settings [below](#fit-to-body), which show once you click **Fit to Body**.

## Fit to Body

![The brush's settings](images/body-fit/brush.png)

1. Select the clothing and click **Fit to Body**. It switches to Edit Mode and picks the brush.
2. Pick what it does: **Push Out** what's inside the body, **Tighten** what floats off it, or **Fit** (both).
3. Brush over the problem areas.

| Key | What it does |
| --- | --- |
| **F**, or **[** and **]** | Changes the brush size. |
| **Shift F** | Changes the strength. |
| **Ctrl**, held before you start the stroke | Swaps **Push Out** and **Tighten**. Does nothing in **Fit**. |
| **Esc** or right-click during a stroke | Cancels the stroke. |

| Setting | Default | What it does |
| --- | --- | --- |
| **Offset** | 0.001 m (1 mm) | Gap kept between the body and the innermost layer. |
| **Auto Smooth** | on, 0.5 | Smooths the mesh under the brush so it doesn't get bumpy. Lower it to keep small details. |
| **Keep Together** (Layers) | 0.02 m (2 cm) | Layers and folds closer together than this move as one. Lower it for tight spots, raise it to keep bigger folds. |
| **Seam Distance** (Layers) | 0.0001 m (0.1 mm) | Vertices closer together than this always move together, also between objects, so seams stay closed. |
| **Max Distance** (Layers) | on, 0.05 m (5 cm) | **Tighten** and **Fit** leave clothing farther from the body alone, such as skirts and capes. |
| **Selected Only** (Layers) | off | Only moves selected vertices. |
| **Fade at Hidden** (Layers) | on, 0.02 m (2 cm) | Next to hidden vertices the mesh stays put, and the change eases in over this distance. |

- **Protect an area:** hide it with **H** in Edit Mode; the brush and **Push Out Selection** never move hidden vertices. For **Fit Garment**, leave the whole piece unselected.
- **Zippers, buttons, studs:** separate parts up to 4 cm across move with the clothing they sit on and keep their shape.
- **A mod's own skin** is pushed off the body like clothing. Leave its object out of Edit Mode, or unselected.
- **Both sides at once:** turn on the mesh's X mirror option (top right of the viewport).

## If it doesn't work

- **A skirt isn't pulled in** → raise **Max Distance**, or untick the box next to it.
- **"Left 2 place(s) alone"** → there the clothing lies more than 20 mm in the body, like a trouser leg next to the leg. Move it to where it belongs and click **Fit Garment** again.
- **"... selected vertices are still inside the body"** → **Fade at Hidden** holds back what is next to hidden or unselected vertices. Select more, or turn it off: click **Fit to Body** and open **Layers**.
- **"Nothing to push out"** but skin still shows → it shows between the vertices. Use **Fit Garment**.
- **"Shape key '...' of '...' isn't shown"** → turn on **Shape Key Edit Mode** below the shape key list.
- **"Body is posed, '...' isn't shown posed"** → set the armature to **Rest Position**, or turn on the Edit Mode button of the clothing's Armature modifier.
- **"Customize+ is on, '...' isn't shown with it"** → press **Alt Shift C** to turn the preview off, or turn on the Edit Mode button of the **C+ Armature** modifier.
- **"'...' has a modifier that changes its topology"** → Fit Garment needs Mirror, Subdivision and Solidify applied, or turned off in the viewport.
- **"'...' stays as it is: its active shape key '...' isn't shown, or only a little"** → set that key's value to 1, or make the Basis active.
- **Fit Garment is gray and mentions SciPy** → see [Without Windows](Installation-and-Setup#without-windows).

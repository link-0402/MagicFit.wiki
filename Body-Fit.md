# Body Fit

The **Body Fit** tab has three sub-tabs: **Fit** sculpts clothing around the body, **Move** moves parts of it, **Clipping** shows where it pokes into the body.

## Fit

A brush that pushes clipping clothing out of the [body](Glossary#the-body) and pulls loose clothing in. Layers keep their thickness.

![Body Fit pushing a dress out of the thighs](images/body-fit.gif)

![The Fit sub-tab](images/body-fit/panel.png)

1. Pick the **Body** below the tabs (join a multi-piece body into one object first).
2. Select the clothing and enter [Edit Mode](Glossary#modes).
3. Click **Fit to Body** (or pick the tool at the bottom of the toolbar).
4. Choose a **Mode** and **Offset**, then brush over the problem areas.

| Setting | What it does |
| --- | --- |
| Mode | Push Out, Tighten, or Fit (both). Ctrl swaps for one stroke. |
| Offset | Gap kept between body and clothing. |
| Keep Together | Lower for tight spots, raise to keep skirts flatter. |
| Max Distance | Leaves skirts and capes farther than this alone. |

- **Protect an area:** hide it with **H**; hidden vertices never move.
- **Zippers, buttons, studs:** separate parts up to 4 cm across move with the clothing they sit on and keep their shape.
- **A mod's own skin pieces** are pushed off the body like clothing: hide them, or leave them out of Edit Mode.
- **Shape key or pose warning:** turn on **Shape Key Edit Mode** ([shape keys](Glossary#shape-keys), [poses](Glossary#rest-pose-and-pose)).
- **Skirt not pulled in:** raise **Max Distance** or turn off **Limit Distance**.

## Move

**Fit Move** works like Blender's Move, but proportional editing follows the mesh, so the other trouser leg stays put and split seams stay closed.

![The Move sub-tab](images/body-fit/fit-move.png)

1. In Edit Mode, click **Fit Move** on the **Move** sub-tab.
2. Turn on **Proportional Editing** (**O**) if the area around should follow.
3. Select vertices and drag, or press **G**. **F9** sets an exact distance.

- **Selection next to hidden vertices barely moves:** turn off **Fade at Hidden**.

## Clipping

Pink marks on the body wherever a mesh you're working on is inside it ([clipping](Glossary#clipping)).

1. Pick the **Body**, then turn on the checkbox in the **Clipping** panel header.
2. Work as usual; the marks update live.

- **No marks while posing:** select the clothing, then the armature, then enter Pose Mode.
- **Clipping hidden under outer layers:** turn on **In Front**.

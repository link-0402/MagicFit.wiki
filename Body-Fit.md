# Body Fit

The **Body Fit** tab has five sub-tabs: **Fit** sculpts clothing around the body, **Move** moves parts of it, **Slide** slides it along the body, **Clipping** shows where it pokes into the body, **Squish** presses it into the skin.

## Fit

A brush that pushes clipping clothing out of the [body](Glossary#the-body) and pulls loose clothing in. Layers keep their thickness.

![Body Fit pushing a dress out of the thighs](images/body-fit.gif)

![The Fit sub-tab](images/body-fit/panel.png)

1. Pick the **Body** below the tabs (join a multi-piece body into one object first).
2. Select the clothing and enter [Edit Mode](Glossary#modes).
3. Click **Fit to Body** (or pick the tool at the bottom of the toolbar).
4. Choose a **Mode** and **Offset**, then brush over the problem areas.
5. Clipping all over? Select the clothing (or the part) and click **Push Out Selection** instead: it pushes every selected vertex out to the **Offset** at once, in Push Out mode whatever **Mode** says.

To fit a whole outfit in one go, stay in Object Mode, select all its pieces and click **Fit Garment**. Wherever skin shows through, all the clothing around moves out by the same amount and fades off, so layers, seams and buttons stay together and folds keep their shape. Pieces you don't select stay as they are.

| Setting | What it does |
| --- | --- |
| Mode | Push Out, Tighten, or Fit (both). Ctrl swaps for one stroke. |
| Offset | Gap kept between body and clothing. |
| Keep Together | Lower for tight spots, raise to keep skirts flatter. |
| Max Distance | Leaves skirts and capes farther than this alone. |

- **Protect an area:** hide it with **H**; hidden vertices never move.
- **Zippers, buttons, studs:** separate parts up to 4 cm across move with the clothing they sit on and keep their shape.
- **A mod's own skin pieces** are pushed off the body like clothing: leave their object out of Edit Mode.
- **Shape key or pose warning:** turn on **Shape Key Edit Mode** ([shape keys](Glossary#shape-keys), [poses](Glossary#rest-pose-and-pose)).
- **Skirt not pulled in:** raise **Max Distance** or turn off **Limit Distance**.
- **"... still inside the body" after Push Out Selection:** vertices next to hidden or unselected ones are held back by **Fade at Hidden**. Select more, or turn it off.
- **Fit Garment and Customize+:** with the [Customize+](Customize-Plus) preview on, it fits the clothing both with and without the template. The clothing needs weights for that.
- **"Left 2 place(s) alone":** there the clothing lies more than 20 mm in the body, like a trouser leg next to the leg. Fit Garment doesn't stretch it that far: move it to where it belongs, then click again.
- **A few places still show after Fit Garment:** brush them out with **Fit to Body**.

## Move

**Fit Move** works like Blender's Move, but proportional editing follows the mesh, so the other trouser leg stays put and split seams stay closed.

![The Move sub-tab](images/body-fit/fit-move.png)

1. In Edit Mode, click **Fit Move** on the **Move** sub-tab.
2. Turn on **Proportional Editing** (**O**) if the area around should follow.
3. Select vertices and drag, or press **G**. **F9** sets an exact distance.

- **Selection next to hidden vertices barely moves:** turn off **Fade at Hidden**.

## Slide

**Fit Slide** slides clothing along the body: a cup sideways off the chest, a strap off a shoulder, a waistband down. Every vertex keeps its distance from the body and the mesh keeps its shape, so layers, thickness and details stay as they are (a Shrinkwrap modifier would flatten them).

1. Pick the **Body** below the tabs.
2. In Edit Mode, click **Fit Slide** on the **Slide** sub-tab.
3. Select what to slide. For a whole piece, hover it and press **L**. For a part of one, turn on **Proportional Editing** (**O**) so the cloth around it follows.
4. Drag, or press **G**. **X**, **Y**, **Z**, the mouse wheel and **Esc** work as in Fit Move.

| Setting | What it does |
| --- | --- |
| Max Distance | Parts farther from the body than this (skirts, capes) move along without following the body's shape. |
| Fade at Hidden, Seam Distance | The same settings as Fit Move's. |

- **Clothing deep inside the body slides badly:** push it out with **Fit** first.
- **Cloth around the selection bunches up or folds:** it takes up the move. Slide less far than that cloth is wide, select more of the piece, or raise the proportional size.
- **The selection lags behind the mouse:** loose cloth far off the body does. Keep dragging.
- **Sliding back doesn't give the start again:** the result follows the path of the mouse. Press **Esc** while sliding, or **Ctrl Z** after.
- **Textures stretched afterward:** even them out with [Texture Relax](Texture-Relax-and-Close-Rips).
- **"The mesh keeps less of its shape":** that step needs SciPy, which comes with the add-on for Blender 5.2 on Windows (the same as [Weight Transfer](Weight-Transfer)). Distances from the body are still kept.

## Clipping

Pink marks on the body wherever its skin shows through a mesh you're working on ([clipping](Glossary#clipping)).

1. Pick the **Body**, then turn on the checkbox in the **Clipping** panel header.
2. Work as usual; the marks update live. Skin that only shows between the mesh's vertices is looked for once you pause, and the panel says "measuring..." until that is done.

| The panel says | Meaning |
| --- | --- |
| skin shows in 3 places | Skin comes through in that many spots. **Up to** is how deep the mesh lies under the skin there. |
| 2 places out of sight | The same, but nobody can see it as the model stands now: between thighs that touch, in a cleft or under other visible clothing. Marked faintly. |
| 40 vertices inside the body | Vertices of the mesh that are inside, seen or not. |
| no skin shows | Something is inside, but none of it can be seen. |
| clear | Nothing is inside, and no skin comes through. |

- **Places out of sight can come out in a pose:** legs that touch at rest part when walking. Check them posed.
- **No marks while posing:** select the clothing, then the armature, then enter Pose Mode.
- **Clipping hidden under outer layers:** turn on **In Front**.

## Squish

**Squish** presses clothing into the body, or moves it against it, and takes the skin along: the skin under the clothing goes in or out with it, and the skin around it bulges out by the volume that was pressed in. Press a bikini top into the chest and the chest squishes around it; press the top of a stocking into the thigh and the thigh bulges over it.

1. On the **Squish** sub-tab, pick the **Body**: the skin to squish. It is a field of its own, because Squish edits this mesh: pick the body the outfit is exported with, not one you only fit against.
2. Select the clothing and click **Squish**. The clothing and the body go into Edit Mode together.
3. Select the clothing that presses on the skin. For a whole piece, hover it and press **L**. For a part of one, turn on **Proportional Editing** (**O**) so the cloth around it follows.
4. Drag, or press **G** and move the mouse. In **Press** mode (the default), down presses the clothing in and up takes it out. In **Move** mode it moves one way, and **X**, **Y**, **Z** work as in Fit Move. The mouse wheel, **F9** and **Esc** work as in Fit Move in both.

| Setting | What it does |
| --- | --- |
| Mode | **Press** takes each part of the clothing in along the skin under it, so a whole top or a band around a thigh goes in all around. **Move** moves the clothing one way. |
| Bulge | How much of the volume pressed in comes out again around it. 1 keeps the body's volume, less is flatter, more exaggerates. |
| Bulge Width | How far around the pressed skin the bulge reaches. Narrow is higher, wide is lower. |
| Max Gap | Clothing floating farther than this over the skin takes it along less and less, and not at all at twice this. |
| Fade at Hidden, Seam Distance | The same settings as Fit Move's. |

- **Both ways:** moving the clothing away from the body takes the skin under it back out. In Move mode, a whole top pushed toward the chest also pulls its back band, and the back with it, away from the body: press it instead, or move only the part that presses.
- **A high bulge:** what is pressed in all around comes out next to it. A whole top pressed in 5 mm bulges up to about 2 cm above and beside it, and pressed deeper the skin there folds. Press less deep, or lower **Bulge**.
- **Sliding:** only the part of a move that goes into or out of the skin moves it. Clothing moved along the skin slides over it.
- **A groove instead of a flat dent:** select only the middle line of a cup or band and turn on Proportional Editing: the press is deepest there and eases out to the edges.
- **Protect an area:** hide skin with **H**; hidden skin never moves.
- **Shape keys:** the squish goes into each mesh's active [shape key](Glossary#shape-keys).
- **"Edit the body together with the clothing":** the body isn't in Edit Mode. Leave Edit Mode, select the clothing and the body, and press **Tab**. A hidden body has to be shown first.
- **"Select the clothing to move: the body moves only with it":** only skin is selected. Selected skin never moves by itself; select the clothing.
- **Moving back:** pressed in, then moved back out by as much in a later move, the clothing and the body are exactly where they started. Squish remembers where they were while Blender runs. It starts afresh after any other edit, after a reload, and once the clothing has slid along the skin more than it pressed, in one move or over several. A slide moved back can leave a ridge. Press **Esc** while moving, or **Ctrl Z** after, to take a move back exactly.
- **Skin folds at the tip of a pointed piece:** press less deep, or select less of the piece and use Proportional Editing.
- **"The skin around doesn't bulge":** the bulge needs SciPy, which comes with the add-on for Blender 5.2 on Windows (the same as [Weight Transfer](Weight-Transfer)). The skin under the clothing still goes along.

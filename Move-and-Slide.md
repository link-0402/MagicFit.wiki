# Move and Slide

Two tools on the **Body Fit** tab for moving part of a mesh. **Fit Move** moves it freely, **Fit Slide** slides it along the body.

## Fit Move

Works like Blender's Move, but proportional editing follows the mesh: the other trouser leg stays put, and split seams stay closed.

![The Move sub-tab](images/body-fit/fit-move.png)

1. Select the clothing, open **Body Fit → Move** and click **Fit Move**. It switches to Edit Mode.
2. Select the vertices to move. For a whole piece, hover it and press **L**.
3. Turn on **Proportional** (**O**) if the area around should follow.
4. Drag a handle: an arrow moves along one axis, a square along two, the ring freely. Or press **G** and move the mouse.

| Key while moving | What it does |
| --- | --- |
| **X**, **Y**, **Z** | Keeps to that axis. With **Shift**, to the other two. **C** frees the move again. |
| Mouse wheel, or **Page Up** and **Page Down** | Changes the size of the proportional area. |
| **Shift** | Moves more precisely. |
| Click or **Enter** | Confirms. |
| **Esc** or right-click | Cancels. |
| **F9** afterward | Sets an exact distance. |

| Setting | Default | What it does |
| --- | --- | --- |
| **Fade at Hidden** | on, 0.02 m (2 cm) | Vertices next to hidden ones stay put, and the move eases in over this distance. |
| **Seam Distance** | 0.0001 m (0.1 mm) | Vertices closer together than this move together, so split seams stay closed. |
| **Proportional**, **Size** | as in Blender | Whether the area around follows, how it fades, and how far it reaches. |

- **The wrong part moves:** a drag that starts on an unselected vertex selects and moves that one. Drag a handle or press **G** to move your selection.
- **The selection barely moves:** it's next to hidden vertices. Turn off **Fade at Hidden**.
- **No handles:** select something, and check that **Active Tools** is on in the viewport's **Gizmos** menu.

## Fit Slide

Slides clothing along the body: a cup sideways off the chest, a strap off a shoulder, a waistband down. The clothing keeps its shape and its distance from the body, so layers and details stay as they are.

![The Slide sub-tab](images/body-fit/fit-slide.png)

1. Pick the **Body** below the tabs.
2. Select the clothing, open **Body Fit → Slide** and click **Fit Slide**. It switches to Edit Mode.
3. Select what to slide. For a whole piece, hover it and press **L**. For a part of one, turn on **Proportional** (**O**) so the cloth around it follows.
4. Drag a handle, or press **G** and move the mouse. The keys are [the same as Fit Move's](#fit-move), but there's no **F9**.

**Max Distance** (on, 5 cm): parts farther from the body than this, such as skirts and capes, move along without following its shape. **Fade at Hidden** and **Seam Distance** are the same settings as Fit Move's.

- **Clothing deep inside the body slides badly:** push it out with [Body Fit](Body-Fit) first.
- **The cloth around bunches up or folds:** slide less far, select more of the piece, or raise the proportional size.
- **The selection lags behind the mouse:** loose cloth far off the body does. Keep dragging.
- **Cloth stands off the skin around a nipple:** that's on purpose, so it doesn't crumple there. Brush it closer with [Fit to Body](Body-Fit#fit-to-body) in **Tighten** mode.
- **Sliding back doesn't give the start again:** press **Esc** while sliding, or **Ctrl Z** after.
- **The texture is stretched afterward:** even it out with [Texture Relax](Texture-Relax-and-Close-Rips).
- **"The mesh keeps less of its shape"** → the add-on's SciPy is missing: see [Without Windows](Installation-and-Setup#without-windows). The distance from the body is still kept.

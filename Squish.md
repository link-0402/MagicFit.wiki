# Squish

**Squish** presses clothing into the body and takes the skin along: the skin under it goes in, and the skin around it bulges out. Press a bikini top into the chest or the top of a stocking into the thigh, and the skin squishes around it.

![The Squish sub-tab](images/body-fit/squish.png)

1. Open **Body Fit → Squish** and pick the **Body**. This field is separate from the one on other tabs, because **Squish changes this mesh**: pick the body you export with the outfit, not one you only fit against.
2. Select the clothing and click **Squish**. The clothing and the body go into Edit Mode together.
3. Select the clothing that presses on the skin. For a whole piece, hover it and press **L**. For a part of one, turn on **Proportional** (**O**) so the cloth around it follows.
4. Press **G** and move the mouse down to press the clothing in, or up to take it out. Click to confirm.

| Setting | Default | What it does |
| --- | --- | --- |
| **Press / Move** | Press | **Press** takes each part of the clothing in along the skin under it, so a band around a thigh goes in all around. **Move** moves the clothing one way, with [Fit Move's](Move-and-Slide#fit-move) handles and axis keys. |
| **Bulge** | 1 | How much of what's pressed in comes out again around it. 1 keeps the body's volume, less is flatter. |
| **Bulge Width** | 0.07 m (7 cm) | How far around the bulge reaches. Narrow is higher, wide is lower. |
| **Max Gap** | 0.03 m (3 cm) | Clothing floating farther over the skin than this takes it along less and less. |

**Fade at Hidden**, **Seam Distance**, **Proportional**, the mouse wheel, **Esc** and **F9** work as in [Fit Move](Move-and-Slide#fit-move).

- **Whole tops and bands:** use **Press**. In **Move** mode, pushing a top toward the chest also pulls its back band and the back outward.
- **A soft groove instead of a flat dent:** select only the middle line of the cup or band and turn on **Proportional**. The press is deepest there and eases out.
- **Protect skin:** hide it with **H**.
- **Shape keys:** the squish goes into each mesh's active [shape key](Glossary#shape-keys).
- **Take it back:** press **Esc** while moving, or **Ctrl Z** after. Pressing it back out by hand works too, but can leave a ridge.

## If it doesn't work

- **The bulge is too high, or the skin folds** → press less deep, lower **Bulge**, or select less of the piece and use **Proportional**.
- **The skin doesn't move** → the clothing only slid along it. Only what goes into or out of the skin moves it.
- **"Edit the body together with the clothing"** → leave Edit Mode, select the clothing and the body, and press **Tab**. Show the body first if it's hidden.
- **"Select the clothing to move: the body moves only with it"** → only skin is selected. Select the clothing.
- **"The skin around doesn't bulge"** → parts of the add-on are missing: see [Without Windows](Installation-and-Setup#without-windows).

# Earring Weights

**Earring Weights** weights dangly earrings to the earring bones of the **Earring Bones** mod, so they swing from the earlobe in game. The game's own earring points sit at the cat or rabbit ears on Miqo'te and Viera; the mod adds bones at the human earlobe instead.

![The Earrings sub-tab](images/earring-weights/panel.png)

1. Import the earrings, parented to the character's armature, lined up on the head.
2. Open **Weights** → **Earrings**.
3. Pick the **Race** and **Bones per Side**.
4. Select the earring meshes and click **Earring Weights**. Meshes selected together count as one pair of earrings.
5. Touch up with **Paint Earring Weights** in the **Earring Brush** panel.

| Setting | What it does |
| --- | --- |
| **Race** | Where the earlobes are: Miqo'te Female, Viera Female (faces 1 to 4), or Au Ra Female (faces 1 to 4 and 101 to 104). |
| **Bones per Side** | 1: the earring swings as one stiff piece. 2 to 5: it also bends along its length. |
| **Split at Joints** | For earrings made of separate pieces (hook, rings, beads, pendant): each piece moves whole, and the earring bends only where pieces meet. |
| **Bone** (brush) | **Auto** paints toward the weights Earring Weights gives; **A** to **E** paint that bone by hand, on the side you paint. |

- The bones share the earring's length, from the lobe to its lowest point: each takes an even share, blending into the next.
- With **Split at Joints**, the bones change at the joints closest to those even shares. Parts at the same height (a gem set in a pendant) count as one piece. An earring in one piece is shared evenly.
- Anything at or above the lobe (the hook or stud) follows the top bone.
- Each vertex goes to the left or right earring by its side of the head, so one mesh can hold both earrings.
- The armature gets the head bone and all ten earring bones if it lacks them, even when fewer are used.
- Earring Weights replaces all weights except [locked groups](Glossary#locked-groups). **Current Group** limits only the brush; the button always gives all weights.

## If it doesn't work

- **The earrings don't swing in game** → the Earring Bones mod must be on: the bones only exist with it.
- **Warning about vertices far from the earlobes** → the earrings aren't lined up on this race's head, or **Race** is wrong.
- **Bends in the wrong place** → turn **Split at Joints** off, or paint the bones by hand with the brush.
- **Other races and faces** → the mod has earring bones only for the races in the **Race** list, and not for NPC faces.

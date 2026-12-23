# Earring Weights

**Earring Weights** weights dangly earrings to the bones of the **Earring Bones** mod, so they swing from the earlobe in game. The game's own earring points sit at the cat or rabbit ears on Miqo'te and Viera; the mod adds bones at the human earlobe instead.

![The Earrings sub-tab](images/earring-weights/panel.png)

1. Import the earrings and place them on the head, at the earlobes. If they should use the character's armature, give them an Armature modifier with it.
2. Open **Weights → Earrings**, in Object or Weight Paint mode.
3. Pick the **Race** and the **Bones per Side**.
4. For hard metal earrings, make each mesh active and turn on **Rigid (Active Mesh)**.
5. Select all the earring meshes and click **Earring Weights**. Meshes selected together count as one pair.
6. Touch up with **Paint Earring Weights**.

| Setting | Default | What it does |
| --- | --- | --- |
| **Race** | Miqo'te Female | Whose earlobes the earrings hang from: Miqo'te Female, Viera Female (faces 1 to 4), or Au Ra Female (faces 1 to 4 and 101 to 104). |
| **Bones per Side** | 5 | 1: the earring swings as one stiff piece. 2 to 5: it also bends along its length. |
| **Split at Joints** | on | An earring made of pieces (hook, rings, beads, pendant) bends only where they meet. An earring in one piece bends evenly. |
| **Rigid (Active Mesh)** | off | Each piece of this mesh follows one bone and doesn't bend. The same switch as in [Weight Transfer](Weight-Transfer#settings). |
| **Bone** (brush) | Auto | **Auto** paints toward what the button gives. **A** (top) to **E** (lowest) paint that one bone, on the side you paint. |

- The hook or stud follows the top bone. **Studs, cuffs and chains worn higher up the ear** stay with the head there, and only what hangs below swings.
- One mesh can hold both earrings.
- Missing earring bones are added to the armature. Without an Armature modifier, a new armature named "Earring Skeleton" is made.
- All weights are replaced except [locked groups](Glossary#locked-groups).

## If it doesn't work

- **The earrings don't swing in game** → turn on the Earring Bones mod: the bones only exist with it.
- **"... vertices hang more than 3 cm to the side of both earlobes"** → check **Race**, or move the earrings to the earlobes.
- **"The earring meshes are deformed by different armatures"** → point their Armature modifiers at the same one.
- **Bends in the wrong place** → turn **Split at Joints** off, or paint the bones by hand.
- **"Armature '...' lacks the earring bones"** → click **Earring Weights** before you use the brush.
- **Other races and faces** → the mod has earring bones only for the races in the list, and not for NPC faces.

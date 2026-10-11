# Face Weights

FFXIV moves faces with a **face skeleton**: bones for the eyelids, eyeballs, brows, cheeks, nose, lips, jaw and tongue. Custom faces are usually new, denser meshes, so the game's weights can't simply be copied. Hand-painted weights often leave lids that don't close or a mouth that deforms oddly.

**Face Weights** gives a custom face and its parts the weights of the game face it replaces, fitted to its shape. It needs FFXIV installed on the same computer.

![The Face sub-tab with the game face found from the mesh name and the Meshes filled in](images/face-weights/panel.png)

## The game's faces (first run)

Face Weights compares your face with the real game faces. So the first time you use the **Face** sub-tab, Magic Fit reads them from your game install. It reads the faces, the face skeletons and the face animations. This takes a few seconds.

- **It is read-only.** Magic Fit never changes the game's files.
- **It remembers them.** It reads them again only after a game update, or after TexTools installs or removes mods in the game's files.
- **Mod warning.** If a face was read from a mod that TexTools installed, the face tools warn you. Turn the mod off in TexTools, then click **Read the Game's Faces Again**.

### If the game isn't found

Magic Fit finds the game where XIVLauncher, the game's installer or Steam put it. If it can't, the panel says "FFXIV wasn't found".

1. Click **Set the Game Folder** in the panel. Or go to **Edit → Preferences → Add-ons → Magic Fit**.
2. Set **Game Folder** to the folder that has `game` and `boot` inside it.

Magic Fit then reads the faces from that folder the next time you use a Face tool.

## Before you start

- Import the face mod with all its meshes (face, eyes, lashes, teeth, piercings), where TexTools, Instant Edit and Yet Another Addon put imported models.
- If the mod has an armature (the skeleton it is attached to), the head bone `j_kao` can be anywhere, as long as the face sits on it.

## Step by step

1. Open the **Weights** tab and click the **Face** sub-tab.
2. Set the **Game Face**, which is the game face your mod replaces:
   - **Detect** reads it from a name like `c0801f0002` on the object, mesh or material.
   - Without such a name, it guesses by shape. That is usually the right race but often the wrong face number, and the report says so.
   - **Pick** lets you choose the race and face from a list.
3. Under **Meshes**, set the face and its parts. Select them all and click **Fill from Selection**, then check each one and change any that's wrong. Or pick them one by one. See the [Meshes table](#meshes) below.
4. Click **Face Weights**. It adds the face bones to the armature (or makes a new **Face Skeleton**), weights the face and each part, and reports what it did.
5. Check the result with the [Test Poses](#test-poses).
6. To fix a spot, click **Paint Face Weights** in the **Face Brush** panel and paint. To paint a part, it must be under **Meshes** (or, with no Face set, select the face too).

## Meshes

This tells Magic Fit which mesh is what. Only the **Face** is needed, but parts not set here aren't weighted. The report names any such parts that are selected.

| Mesh | What it is |
| --- | --- |
| **Face** | The skin, with the lips and the neck opening. Loose parts of it inside the mouth (a mouth socket, teeth) are found by themselves. |
| **Eyeballs** | Both eyeballs. The eye openings and lid edges are measured against them. |
| **Lashes** | Lashes, and the tear lines over the eyes. You can add any number of meshes: pick one in the empty field below the list to add it. |
| **Mouth** | What's inside the mouth: teeth and gums, the tongue, the mouth's socket or bag, a tongue piercing. Any number of meshes, each holding any of them. Each loose part is told apart by its shape, and **Fill from Selection** reports what it found in each mesh. |
| **Other Parts** | Anything else: brows, makeup, liner, piercings, jewelry, horns, ears, beards, or a second eyeball or teeth mesh. Each is weighted by what it is and where it sits. |

With no Face set, the face tools use the selected meshes and tell their parts apart by themselves. **Fill from Selection** shows what they are taken for. The trash can button empties the list.

## Test Poses

Use the **Test Poses** panel to see if the face moves like the game's. Each pose is held at its peak:

- **Blink**
- **Shut Eyes** (the game's Shut Eyes expression, which the Bow emote's face uses too)
- **Talk**
- **Shout**
- **Angry**
- **Clench**
- **Ouch**
- **Die**
- **Salute**

**Rest** puts the bones back.

## What you get

- The face, and each part you set under **Meshes**, get the game face's weights, fitted to your shape.
- Eyelids that meet when the eyes shut, lashes that follow the lids, and a mouth and teeth that part when the mouth opens.
- A neck opening that matches the body, if **Match Neck** is on.
- Only bone weights change. [Locked groups](Glossary#locked-groups) are never changed.
- Meshes that are weighted mostly to non-face bones (hair, Viera ears, the body) are left out and reported. Meshes set as Eyeballs, Lashes or Mouth never are left out. Other Parts can be.

## Face Repairs

The **Face Repairs** fix one thing on a face whose weights are otherwise fine. They work on the Meshes: on the selected ones among them, or all of them when none is selected. With no Face set, they work on the selected meshes. Each repair only changes what goes with it.

| Repair | What it does |
| --- | --- |
| **Fix Eyelids** | Weights the lids like the game's face, so they meet in the Shut Eyes expression. The lashes and films around the eyes follow them. |
| **Snap Lashes** | For lashes that float off or sink into the lids. It moves them out or in until their roots sit on the lids (plus **Lash Lift** farther out), then weights them. They keep their shape and where they are along the lid. Only lashes far past the lid's edge move along it. Lashes aren't pushed into the skin, at rest or with the eyes shut. With no Face set, select the face, the lashes and the eyeballs. |
| **Fix Mouth** | Weights the lips and mouth like the game's face. The teeth, tongue, inside of the mouth and piercings in and around it follow. |
| **Attach Parts** | Weights the parts to follow the face's current weights. The face keeps its own weights. |
| **Match Neck** | Gives the neck the game's weights, and its opening the game's positions, normals and weights. |

## Settings

| Setting | What it does |
| --- | --- |
| **Game Face** | **Detect** finds the game face from names or shape. **Pick** uses the one you choose. |
| **Meshes** | The face and its parts (see above). **Fill from Selection** sets them from the selected meshes. The trash can empties them. |
| **Close Eyes** | Makes the lids just meet in the game's Shut Eyes expression, without stopping short or sliding past each other. |
| **Match Neck** | Gives the neck opening the game's positions, normals and weights, so no seam shows against the body. |

### Advanced settings

| Setting | What it does |
| --- | --- |
| **Max Groups** | At most this many bone weights per point. Under **Options**. |
| **Lash Lift** | For **Snap Lashes**: how much farther out from the lid the roots go. Raise it if the lid pokes through the lashes. |
| **Game Folder** | In the add-on preferences: where FFXIV is installed, if it isn't found by itself. **Read the Game's Faces Again** re-reads the faces. |

## If it doesn't work

- **The panel says FFXIV wasn't found** → Magic Fit can't see your game install → set the **Game Folder** (see above).
- **A warning about a mod's face** → the face data came from a mod TexTools installed → turn the mod off in TexTools, then click **Read the Game's Faces Again**.
- **The face moves oddly or the wrong face is used** → the wrong game face → use the face the mod replaces, the one in its file name. Au Ra and Viera faces 101 to 104 use faces 1 to 4.
- **The report warns about the eyes, or eyeballs poke through shut lids** → the eyeballs are missing, or too big for the lids → set the **Eyeballs** too (or, with no Face set, select them), also for the repairs. The eye openings and lid edges are measured against them.
- **Weights you painted are gone** → **Face Weights** replaces all bone weights → lock the groups you want to keep first, or use a repair instead.
- **An NPC face** → faces 91 and 92 have no eyeball bones, so the eyeballs follow the eye bones. Other NPC faces aren't supported.
- **A part wasn't weighted** → it isn't under **Meshes** → add it there. The report names selected parts that were skipped.

## How the face is weighted (short version)

Your face is warped onto the game's. Each point then takes the weights of the game face at that spot. Parts are weighted by what they are: eyeballs follow the eyeball bones, lashes follow their lids, teeth follow the gums, and so on. The details are below.

<details>
<summary>Behind the scenes (optional reading)</summary>

- **Fitting.** Your face is warped onto the game's so the lid edges, lip line and neck opening line up. Each vertex then takes the game face's weights at that spot. An upper lid never gets lower lid weights, and a lower lip never gets upper lip weights.
- **Closing the eyes.** The game's **Shut Eyes** expression holds the lids about as far closed as its blink goes, for as long as it lasts. With **Close Eyes** on, your lids are made to just meet there, all along the eye.
  - Where the eye still shows, the lid weights are raised.
  - Where the lids would meet much earlier (smaller eyes than the game's) or press into each other, they'd slide past each other and fold while the eyes stay shut. So the weights are lowered, bit by bit across the eye, but not so far that the blink leaves more than a hairline gap.
  - On faces with more detail than the game's, the lid weights are smoothed too, so the closed lid doesn't crumple.
  - The report says how well the lids meet.
- **The neck.** With **Match Neck** on, the neck opening gets the game's positions, normals and weights, so no seam shows against the body.
- **Parts** are weighted by what they are:
  - **Eyeballs** follow the eyeball bones.
  - **Lashes** follow the lid they grow from, taking the weights of the skin under their roots, so they stay on it as it closes. Their tips lag slightly, like the game's.
  - **Films and tear lines** over the eye stretch between the lids.
  - **Brows, makeup and liner** on the skin take the skin's weights.
  - **Teeth and gums** follow the gum bones like the game's: the upper row `j_f_hagukiup`, the lower row `j_f_hagukidn`. The rows are told apart by their shape, not by where the game's teeth are. So they part when the mouth opens even if your teeth sit lower or farther back. Gums of both rows in one piece blend from one bone to the other where they join.
  - **The tongue** takes the game's tongue weights, matched to the game's tongue from the tip back. A tongue modeled only to its visible front bends like the front of the game's.
  - **The inside of the mouth** (a socket or bag) follows the teeth and lips next to it: the upper teeth at its roof and the lower teeth at its floor. It never follows the tongue, so the teeth don't pass through it and it doesn't pass through the face.
  - **A tongue piercing** moves as one piece with the tongue where it sits, balls and bar together.
  - **Ears, horns, scales, beards and whiskers** take the game's weights for those parts.
  - **Everything else** (piercings, jewelry) moves as one piece with the skin it's attached to, or inside the mouth with the teeth or tongue it's on. A chain lying along the skin follows it link by link. A barbell's balls move with its bar.
  - Meshes weighted mostly to non-face bones (hair, Viera ears, the body) are left out, and reported. Meshes set as Eyeballs, Lashes or Mouth never are. Other Parts can be.

</details>

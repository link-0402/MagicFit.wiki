# Hair Weights

**Hair Weights** weights new hair to FFXIV's hair bones, so it swings in game. It either finds the game's hair skeleton that fits best, or [builds one from the hair](Own-Hair-Skeleton).

![The Hair sub-tab](images/hair-weights/panel.png)

1. Place the hair on the head ([Line Up](Line-Up#hair) does it for you).
2. Open **Weights → Hair** and pick the **Race** the hair is for.
3. Leave the row below it on **Best Match**.
4. In Object Mode, click the hair mesh. For hair in several meshes, select them all and turn on the arrow left of the button: they then count as one hair.
5. Click **Hair Weights**. A box below shows the **EST entry**: the number of the skeleton it used.
6. Touch up with **Paint Hair Weights**. The brush paints toward the weights the button gives.
7. Export. Instant Edit sets the [EST entry](Glossary#est-entry) for you. With another exporter, set it in Penumbra: **Edit Mod → Meta Manipulations**, add **Extra Skeleton Parameters** (hair slot, race and gender, hair number) with that entry.

- **No armature needed:** without one, Magic Fit makes an armature named "Hair Skeleton". An armature the hair already has gets the bones it lacks.
- **"EST entry 0: the body's hair bones only"** → the hair needs no hair skeleton, and there's no entry to set.
- **The box is gone?** It only shows while the hair is active and **Race** is the one it was weighted for.
- **Hair for several races:** set the race, click **Hair Weights** and export, once per race.
- All weights are replaced except [locked groups](Glossary#locked-groups). Hidden points stay as they are.

## Which skeleton

| Choice | What it does |
| --- | --- |
| **Best Match** | Tries the race's hair skeletons and uses the one that fits best. |
| **Pick** | Uses the **EST Entry** you type. The magnifier searches by number or by a game hairstyle that uses it. |
| **Own Skeleton** | Builds bones from the hair itself: see [Own Hair Skeleton](Own-Hair-Skeleton). |

Not happy with the match? Click one under **Also fitting**, or **Try Another EST Entry**. Either weights the hair again right away and switches to **Pick**.

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| **Hang Start** | 0.025 m (2.5 cm) | Hair closer to the scalp than this doesn't hang from the hair bones. |
| **Hang Length** | 0.07 m (7 cm) | How far past **Hang Start** hair takes to hang from them. Higher is softer. |
| **Neck Weight** | 0.3 | For hair below the head that doesn't hang: how much follows the neck and upper back instead of the head. |
| **Chain Stretch** (Options) | 0.5 | For hair longer than its bones. Raise it if the tips flap from the last bone. |
| **Joint Blend** (Options) | 0.3 m | How softly the bones blend into each other. |
| **Layer Range** (Options) | 0.01 m (1 cm) | Layers of hair this close get the same weights, so they don't pass through each other. 0 turns it off. |
| **Ears** (Options) | on | Miqo'te only: cat ears in the hair mesh move with the ear bones. |
| **Max Groups** (Options) | 8 | The most bones a point can follow. FFXIV allows 8. |

## Own Skeleton

For hair no game skeleton fits. It has a page of its own: [Own Hair Skeleton](Own-Hair-Skeleton).

## If it doesn't work

- **Hair doesn't move in game** → the EST entry isn't set. See step 7.
- **Swings wrongly in game** → check **Race**, or try another skeleton under **Also fitting**.
- **"Nothing hangs far enough from the head to swing"** → lower **Hang Start** and click **Hair Weights** again.
- **"The hair's other part '...' still uses another hair skeleton"** → select all parts, turn on the arrow and click **Hair Weights**.
- **"The hair meshes are deformed by different armatures"** → give all parts the same armature in their Armature modifier, or weight them one at a time.
- **"Make the hair mesh active"** → click the hair, not its armature.
- **"Give the hair Hair Weights first"** → the brush only works on hair that got **Hair Weights** once.

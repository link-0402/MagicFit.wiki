# Hair Weights

**Hair Weights** weights new hair to FFXIV's hair bones and tells you which [EST entry](Glossary#est-entry) to set so the hair swings.

![The Hair sub-tab](images/hair-weights/panel.png)

1. Place the hair on the head where imported models go (see [Line-Up](Line-Up)).
2. Open **Weights** → **Hair**.
3. Pick the hair's **Race**; leave **Skeleton** on **Best Match**.
4. Click **Hair Weights** (the arrow next to it treats all selected meshes as one hair).
5. Write down the **EST entry** the panel shows.
6. In Penumbra: **Edit Mod** → **Meta Manipulations** → add **Extra Skeleton Parameters** (hair slot, race and gender, hair number) with that entry. Instant Edit export does this for you.
7. Touch up with **Paint Hair Weights** in the **Hair Brush** panel.

| Setting | What it does |
| --- | --- |
| **Race** | Race and gender the hair is for. |
| **Skeleton** | **Best Match**, or **Pick** an EST entry. |
| **Hang Start** | Hair closer to the scalp only follows the head. |
| **Hang Length** | How quickly hair past Hang Start hangs from the hair bones. |
| **Neck Weight** | Neck's share of the part that doesn't hang. |

Hair Weights replaces all weights except [locked groups](Glossary#locked-groups).

## Own Skeleton

**Own Skeleton** builds bone chains from the hair itself, for hair no game skeleton fits. The hair is cut into columns around the head, and each column gets one chain down the hair: at most 3 behind and 2 on each side, plus the bangs. A round ponytail or braid gets a chain of its own.

1. Set **Skeleton** to **Own Skeleton**.
2. Set **Chain Spacing**, the columns' width (wider: fewer chains on bangs and narrow hair).
3. Click **Hair Weights**. The chains are built on the hair's armature and the panel lists them with their kinds.
4. Change a chain's kind in the list if it is wrong; the eye shows only the chains.
5. Move, delete or add bones in Edit Mode if you like, then click **Hair Weights** again: it keeps your bones.
6. **Rebuild Chains** builds new chains from the hair (after changing **Chain Spacing**, say).

Instant Edit's export writes the skeleton and its physics.

| Setting | What it does |
| --- | --- |
| **Chain Spacing** | Width of the columns around the head, one chain each (default 0.08 m). |

- The hair starts to hang at each chain's first bone; **Hang Start** and **Hang Length** don't apply.
- A round bun standing up off the head gets a light chain, which moves less. Hair in a column never does.

## If it doesn't work

- **Swings wrongly in game** → wrong **Race**; run once per race.
- **Swing feels off** → try another skeleton under **Also fitting**.
- **Short hair gets no hair skeleton** → lower **Hang Start**.

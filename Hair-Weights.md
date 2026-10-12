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

## If it doesn't work

- **Swings wrongly in game** → wrong **Race**; run once per race.
- **Swing feels off** → try another skeleton under **Also fitting**.
- **Short hair gets no hair skeleton** → lower **Hang Start**.

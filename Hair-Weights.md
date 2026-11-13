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

**Own Skeleton** builds bone chains from the hair itself, for hair no game skeleton fits. You set how many chains each area gets: the hair there is cut into that many columns side by side, one chain down each. A round ponytail or braid gets a chain of its own.

1. Set **Skeleton** to **Own Skeleton**.
2. Set **Hair Type**: **Ponytail** for hair tied into one tail, else **Loose**.
3. Set the chain counts, or click **Detect** to have Magic Fit pick them from the selected hair.
4. Click **Hair Weights**. The chains are built on the hair's armature and the panel lists them with their kinds.
5. Change a chain's kind in the list if it is wrong; the eye shows only the chains.
6. To add a chain of your own: in the hair's Edit Mode, select the hair it should run along (one row of vertices is enough) and click **Add Chain**. **Bones** in the Adjust Last Operation panel sets how many bones it gets.
7. To delete a chain: click it in the list, then press **Delete** with the mouse over the panel, or click **−** beside the list.
8. Move, delete or add bones in the armature's Edit Mode if you like, then click **Hair Weights** again: it keeps your bones and chains.
9. **Rebuild Chains** builds new chains from the hair (after changing **Hair Type** or a count, say). Chains you added or deleted are lost.

Instant Edit's export writes the skeleton and its physics.

| Setting | What it does |
| --- | --- |
| **Hair Type** | **Loose**: hair down the back gets **Back Chains** chains side by side. **Ponytail**: all hair behind the head is tied into one tail with **Ponytail Chains** chains, which the game swings as one and doesn't hold to the back. |
| **Back Chains** | Chains down the back, 1 to 4 (Loose). With 2, they split straight behind. |
| **Ponytail Chains** | Chains of the tied tail, side by side, 1 to 3 (Ponytail). |
| **Left Side Chains**, **Right Side Chains** | Chains on the character's left and right side, from the front back, 1 or 2 each. |
| **Bang Chains** | Chains across the front, 1 to 6. On short hair (nothing longer than 20 cm, a ponytail or bun counted too) they go all around the head instead, the first in front. |
| **Detect** | Sets the counts to what the selected hair gets with columns **Chain Spacing** wide (at most 3 behind and 2 per side). Areas with no hair keep their counts. |
| **Chain Spacing** (Options) | Column width for **Detect**, and how close separate ponytails or braids merge into one chain (default 0.08 m). |
| **Bones** (Add Chain) | Bones in the added chain, 1 to 10; 0 gives it one per 10 cm, like the built chains (2 to 5). |

- The hair starts to hang at each chain's first bone; **Hang Start** and **Hang Length** don't apply.
- An area with too little hair for its count gets fewer chains; **Hair Weights** reports it ("Built 1 of 2 Left Side chains: too little hair there for more").
- On short hair each chain takes a slice of the head; a slice holding locks far apart puts its chain between them, off the hair. More **Bang Chains** make the slices narrower.
- A round bun standing up off the head gets a light chain, which moves less. Hair in a column never does.

## If it doesn't work

- **Swings wrongly in game** → wrong **Race**; run once per race.
- **Swing feels off** → try another skeleton under **Also fitting**.
- **Short hair gets no hair skeleton** → lower **Hang Start**.
- **A ponytail tears, clips into itself or sticks to the back in game** → set **Hair Type** to **Ponytail** and click **Rebuild Chains**.

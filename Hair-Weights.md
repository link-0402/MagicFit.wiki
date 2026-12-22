# Hair Weights

**Hair Weights** weights new hair to FFXIV's hair bones and tells you which [EST entry](Glossary#est-entry) to set so the hair swings.

![The Hair sub-tab](images/hair-weights/panel.png)

1. Place the hair on the head where imported models go (see [Line-Up](Line-Up)).
2. Open **Weights** → **Hair**.
3. Pick the hair's **Race**; leave **Skeleton** on **Best Match**.
4. Click **Hair Weights** (the arrow next to it treats all selected meshes as one hair; the line under the button says which meshes it weights).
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
| **Chain Stretch** (Options) | For hair longer than its chain of bones. 0: it bends only at the bones' joints. Toward 1: it bends evenly along its whole length instead of swinging from the last bone. |
| **Joint Blend** (Options) | How smoothly the bones blend into each other at their joints. Higher: softer bends. |
| **Layer Range** (Options) | Layers of hair this close on each other get the same weights, so they move together and don't pass through each other. 0: each layer on its own. |
| **Ears** (Options) | Miqo'te only: cat ears in the hair move with the ear bones. |

Hair Weights replaces all weights except [locked groups](Glossary#locked-groups). **Current Group** limits only the brush; the button always gives all weights.

## Own Skeleton

**Own Skeleton** builds bone chains from the hair itself, for hair no game skeleton fits. The hair is sorted into back, left side, right side and bangs by where it hangs. You set how many chains each area gets. The hair there is cut into that many lanes side by side, each with an equal share of the hair. One chain runs down each lane. The chains of one area have their joints at the same heights.

1. Set **Skeleton** to **Own Skeleton**.
2. Set **Hair Type**: **Ponytail** for hair tied into one tail, else **Loose**.
3. Set the chain counts, or click **Detect** to have Magic Fit pick them from the selected hair.
4. Click **Hair Weights**. The chains are built on the hair's armature and the panel lists them with their kinds.
5. Change a chain's kind in the list if it is wrong; the eye shows only the chains.
6. To add a chain of your own: in the hair's Edit Mode, select the hair it should run along (one row of vertices is enough) and click **Add Chain**. **Bones** in the Adjust Last Operation panel sets how many bones it gets.
7. To delete a chain: click it in the list, then press **Delete** with the mouse over the panel, or click **−** beside the list.
8. Move, delete or add bones in the armature's Edit Mode if you like, then click **Hair Weights** again: it keeps your bones and chains.
   To even out a chain's bones after moving them, select a bone of it in Edit Mode (or pick the chain in the list) and click **Even Bones**: it spreads the joints evenly along a smooth curve through yours, one bone per 10 cm, and keeps the chain's root and tip.
9. **Rebuild Chains** builds new chains from the hair (after changing **Hair Type** or a count, say). Chains you added or deleted are lost.

Instant Edit's export writes the skeleton and its physics.

| Setting | What it does |
| --- | --- |
| **Hair Type** | **Loose**: hair down the back gets **Back Chains** chains side by side. **Ponytail**: all hair behind the head is tied into one tail with **Ponytail Chains** chains, which the game swings as one and doesn't hold to the back. |
| **Back Chains** | Chains down the back, side by side, 0 to 4 (Loose). |
| **Ponytail Chains** | Chains of the tied tail, side by side, 0 to 3 (Ponytail). |
| **Left Side Chains**, **Right Side Chains** | Chains on the character's left and right side, from the front back, 0 to 2 each. |
| **Bang Chains** | Chains across the front, 0 to 6. With 2 or more, bangs parted to both sides get a chain on each side, even when one side has less hair. On short hair (hardly any of it hangs below the chin) they go all around the head instead, the first in front. Separate strands framing the face (beside the cheeks, ending above the shoulders) get a bangs chain of their own on top of this count; with 0 they stay side hair. |
| **Bun Chains** | Chains for buns or topknots standing on the head, one per bun, largest first, 0 to 2. A bun's chain runs from the scalp straight out through it with two bones, and the whole bun follows it, so it wobbles as one piece in game. No other chain takes the bun's hair. |
| **Detect** | Sets the counts from the selected hair: a chain per **Chain Spacing** of each area's width, within each count's range. Areas without hair keep their counts, and **Bun Chains** stays as you set it. On short hair it sets **Bang Chains** only. Where the hair can't hold that many chains, it sets the count that builds the most. |
| **Chain Spacing** (Options) | How wide a chain's share of the hair is when **Detect** counts the chains (default 0.08 m). It does not change the chains the counts build. |
| **Bones** (Add Chain) | Bones in the added chain, 1 to 10; 0 gives it one per 10 cm, like the built chains (2 to 5). |

- The hair starts to hang at each chain's first bone; **Hang Start** and **Hang Length** don't apply.
- An area with too little hair for its count gets fewer chains. **Hair Weights** reports it ("Built 1 of 2 Left Side chains: too little hair there for more").
- A count of 0 builds no chains there, for hair that should stay still in that area. With every count at 0 nothing is built ("Every chain count is 0: no chains built").
- An area you asked chains for that has no hair gets none. **Hair Weights** reports that too ("No hair found for Left Side Chains: none built").
- A chain stops where the hair it follows ends. So an outer chain over a rounded bottom can have fewer bones than its neighbors.
- On short hair each chain takes an equal slice of the head. More **Bang Chains** make the slices narrower.
- Without **Bun Chains**, a bun standing up off the head gets a light chain, which moves less. A chain that starts at the lower edge of the scalp never does.
- A bun chain holds the hair that stands off the head around it, from its first bone's level up. Move its bones to change that. A chain you added becomes a bun chain when you set its kind to **Bun** in the list. When a bun is split over several meshes, weight them together (the arrow next to **Hair Weights**).
- When **Bun Chains** finds no bun, **Hair Weights** reports it ("No bun or topknot standing on the head found for Bun Chains: none built").
- Bun chains need an Instant Edit version that knows them. An older one stops the export with "invalid chain type 'bun'".

## If it doesn't work

- **Swings wrongly in game** → wrong **Race**; run once per race.
- **Swing feels off** → try another skeleton under **Also fitting**.
- **Short hair gets no hair skeleton** → lower **Hang Start**.
- **A ponytail tears, clips into itself or sticks to the back in game** → set **Hair Type** to **Ponytail** and click **Rebuild Chains**.
- **A bun or topknot doesn't move in game** → set **Bun Chains** to 1 and click **Rebuild Chains**.
- **"Bun chain 02 moves no hair: no hair stands off the head around its upper half"** → move the chain's last bone into the bun, or give the chain another kind.
- **Some hair has no chain** → raise that area's count or click **Detect**, then **Rebuild Chains**. Or add a chain along that hair with **Add Chain**.

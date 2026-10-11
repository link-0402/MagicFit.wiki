# Hair Weights

New hair needs weights for FFXIV's hair bones, plus a setting in your mod that tells the game which extra hair bones to load. **Hair Weights** does the weighting for you, and tells you which setting to enter.

## What this is about

- **Hair bones.** Every body has four hair bones: `j_kami_a`, `j_kami_b`, `j_kami_f_l` and `j_kami_f_r`.
- **Hair skeleton.** On top of those, each hairstyle can load its own extra chains of bones, like `j_ex_h0170_ke_a`. These make long hair swing.
- **EST entry.** This is a number that tells the game which hair skeleton a hairstyle loads (see [the Glossary](Glossary#est-entry)). You enter it in Penumbra.

A new hair needs weights for those bones, and an EST entry with bones where the hair hangs. Without both, the hair stays stiff or moves wrongly.

![The Hair sub-tab with the Race picked and Skeleton on Best Match](images/hair-weights/panel.png)

## Before you start

- **Hair Weights** is made for hair that has no weights or armature yet. If the hair already has weights, they are replaced. [Lock](Glossary#locked-groups) the groups you want to keep first.
- It needs no body: each race's head comes with the add-on.
- Put the hair where it belongs on the race's head, where TexTools, Instant Edit and Yet Another Addon put imported models.
- If the hair has an armature, the head bone `j_kao` can be anywhere, as long as the hair sits on it.
- To line hair up onto a head first, see [Lining up hair](Line-Up#lining-up-hair).

## Step by step

1. Open the **Weights** tab and click the **Hair** sub-tab.
2. Pick the hair's **Race**.
3. Leave **Skeleton** on **Best Match**.
4. Click **Hair Weights**. It does three things:
   - picks the hair skeleton that fits the hair best,
   - adds its bones to the hair's armature (or makes a new **Hair Skeleton** armature),
   - and replaces the hair's weights.
5. Read the panel. It shows the **EST entry** to set and which game hairstyles use it. Write the number down.
6. Optional: under **Also fitting**, click another skeleton to use it instead. **Try Another EST Entry** lets you search any entry by number or hairstyle. **Pick** in the settings does the same.
7. Set the EST entry in Penumbra (next section).
8. To fix a spot, click **Paint Hair Weights** in the **Hair Brush** panel and paint. It blends toward the same weights and skeleton.

The arrow next to **Hair Weights** treats every selected mesh as one hair.

A split hair can also be done one mesh at a time. Later parts join the earlier parts' armature and skeleton, and their layers are held to the earlier parts'. The earlier parts keep their weights.

## Set the EST entry in Penumbra

Do this step. Without it, the game never loads the hair skeleton and the hair won't swing. The only exception is exporting with Instant Edit, which does it for you (see the end of this section).

1. In Penumbra, open your mod and go to **Edit Mod**.
2. Open **Meta Manipulations**.
3. Add an **Extra Skeleton Parameters** entry.
4. Fill it in: the **hair** slot, your **race and gender**, and the **hair number**.
5. Enter the EST entry number that Magic Fit showed in the panel.

An entry of 0 means no hair skeleton.

Magic Fit also stores the entry on each mesh as `xiv_est_hair` and `xiv_est_race`, for export tools. **If you export the hair with Instant Edit, it writes this EST entry into your mod for you.** You then don't need to enter it by hand. Instant Edit shows "Sets hair EST entry" in its export options when it does.

## What you get

- The right hair skeleton's bones are added to the hair's armature.
- **Hair Weights** replaces all weights, except [locked groups](Glossary#locked-groups) and masks. It then removes empty groups.
- The **Paint Hair Weights** brush only changes bone weights.
- Hair that hangs less than 1 % (short hair) gets no hair skeleton, since nothing would swing. Lower **Hang Start** to let bangs move.

## Settings

| Setting | What it does |
| --- | --- |
| **Race** | The race and gender the hair is for. |
| **Skeleton** | **Best Match** picks the best skeleton. **Pick** uses the EST entry you choose. |
| **Hang Start** | Hair closer to the scalp than this only follows the head (default 2.5 cm). |
| **Hang Length** | Two thirds of the hair hangs from the hair bones this far past Hang Start (default 7 cm). |
| **Neck Weight** | Share of the neck and upper back below the head (default 0.3). |

### Advanced settings

These are under **Options**.

| Setting | What it does |
| --- | --- |
| **Chain Stretch** | How far long hair spreads a short chain's joints (default 0.5). |
| **Joint Blend** | The least distance over which a chain's bones blend (default 30 cm). |
| **Layer Range** | Layers of hair this close on each other get the same weights (default 1 cm). 0 weights each layer on its own. |
| **Ears** | Miqo'te only: cat ears follow the ear bones. |
| **Max Groups** | At most this many bone weights per point. |

## If it doesn't work

- **The hair swings wrongly in game** → the race is wrong. The same EST number is a different skeleton in each race → pick the right **Race**. Hair for several races needs **Hair Weights** once per race.
- **The hair moves as if it hung free everywhere** → the hair isn't in the right place on the head → move it where imported models go, then run it again.
- **Weights you painted are gone** → **Hair Weights** replaces all weights → lock the groups you want to keep first.
- **The swing feels off** → each skeleton brings its own swing → try the other matches under **Also fitting** and check them in game.
- **The mod has its own hair skeleton file** → only the game's own skeletons are known → weight the bones of your own skeleton by hand.
- **Short hair has no hair skeleton** → under 1 % of it hangs → lower **Hang Start**.

<details>
<summary>Behind the scenes (optional reading)</summary>

Magic Fit works the weights out in the rest pose, which is the skeleton's neutral position.

- **Close to the scalp,** hair follows the head. From **Hang Start** (2.5 cm) out, more and more of it hangs from the hair bones: two thirds at **Hang Length** (7 cm) further out.
- **Which chain** is picked by a score fitted on how modders and the game weight hair. Like most modders, it splits long hair at the ears. The back goes to the back chain, and the front locks to `j_kami_f_l/r`. Each strand or card goes to one chain as a whole, so strands don't tear apart.
- **Down a chain,** bones blend over at least **Joint Blend** (30 cm). When hair is longer than the chain, **Chain Stretch** (0.5) spreads the joints over its length, so the tips swing with the whole chain.
- **What doesn't hang** is shared between the head, the neck and the upper back. **Neck Weight** (0.3) sets the neck's share.
- **Layers** of hair lying on each other (cards over cards, strands over a scalp cap, also in separate meshes) within **Layer Range** (1 cm) get the same weights. They swing together instead of passing through each other, which shows up as spots of the inner layer's shading. Layers farther apart, and strands side by side, keep their own.
- **Miqo'te ears:** with **Ears** on, hair that has cat ears gives them to the ear bones (`j_mimi_l/r`). Hair without ears stays with the head.

</details>

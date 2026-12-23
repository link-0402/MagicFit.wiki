# Own Hair Skeleton

**Own Skeleton** builds chains of bones from the hair itself, for hair no game skeleton fits. It's part of [Hair Weights](Hair-Weights).

> **You need Instant Edit to export it.** The game doesn't have these bones, so [Instant Edit](https://github.com/link-0402/XIV-Instant-Edit)'s export writes the skeleton and its physics into your mod. There's no EST entry to set yourself.

![Own Skeleton with its list of chains](images/hair-weights/own-skeleton.png)

## Build the chains

1. Place the hair on the head ([Line Up](Line-Up#hair)) and open **Weights → Hair**.
2. Pick the **Race** and click **Own Skeleton**. Get the race right first: changing it later builds the chains anew.
3. Click the hair mesh, in Object Mode. For hair in several meshes, select them all and turn on the arrow left of **Hair Weights**.
4. Set **Hair Type**: **Ponytail** for hair tied into one tail, else **Loose**.
5. Click **Detect** to have the chains counted from the hair, or set the counts yourself. For a bun, set **Bun Chains**: Detect leaves it alone.
6. Click **Hair Weights**. The chains are built, the hair is weighted to them, and the panel lists them.
7. Export with Instant Edit.

| Setting | Default | What it does |
| --- | --- | --- |
| **Hair Type** | Loose | **Loose** spreads the hair behind the head over **Back Chains**. **Ponytail** ties it into one tail that swings as one. |
| **Back Chains** | 2 | Chains side by side down the back, 0 to 4 (Loose). |
| **Ponytail Chains** | 2 | Chains side by side down the tail, 0 to 3 (Ponytail). |
| **Left Side Chains**, **Right Side Chains** | 2 | Chains on the character's left and right side, 0 to 2 each. |
| **Bang Chains** | 2 | Chains across the front, 0 to 6. On short hair they go all around the head. |
| **Bun Chains** | 0 | Buns or topknots that get a chain, 0 to 2, the largest first. The bun wobbles as one piece. |
| **Chain Spacing** (Options) | 0.08 m (8 cm) | How far apart **Detect** wants the chains. Smaller gives you more of them. |

**Neck Weight** and the other **Options** work as in [Hair Weights](Hair-Weights#settings). **Hang Start** and **Hang Length** don't apply: the hair hangs from each chain's first bone.

- **0 chains** builds none there. Hair lying on the head then stays still; hair hanging down can still move with a neighboring chain.
- **Fewer chains than you asked for?** There's too little hair there, and the report says so.
- **One chain more than you asked for?** Loose strands beside the cheeks get their own on top of **Bang Chains**.
- **A chain with fewer bones than its neighbors** is normal: it stops where its hair ends.
- **A bun split over several meshes:** weight them together, with the arrow on.

## Change the chains

**After any change below, click Hair Weights again.** It keeps your chains and weights the hair to them.

- **See them:** the eye in the box shows only the chains, and tints the hair by the chain that moves it.
- **Wrong kind** (Bangs, Side, Back, Ponytail, Bun): change it in the list. It decides how the game swings the chain.
- **Add one:** in the hair's Edit Mode, select a row of vertices down the strand, at least 3 cm long, and click **Add Chain**. **Bones** in the Adjust Last Operation box sets how many bones it gets. Then leave Edit Mode.
- **Delete one:** click it in the list, then **−**. Or press **Delete** with the mouse over the panel.
- **Move, add or delete bones:** do it in the armature's Edit Mode. Then leave Edit Mode and click the hair mesh.
- **Even out the joints:** pick the chain in the list and click **Even Bones**. It can change the number of bones: the chain gets about one per 10 cm.

**Rebuild Chains** starts over: it builds new chains with the current settings and weights the hair. **Everything you changed is lost**, also when you change **Race** and click **Hair Weights**.

## If it doesn't work

- **"Give hair weights in Object or Weight Paint mode"** or **"Make the hair mesh active"** → leave Edit Mode (**Tab**) and click the hair mesh.
- **Some hair has no chain** → raise that area's count or click **Detect**, then **Rebuild Chains**. Or add a chain along that hair with **Add Chain**.
- **Hair sinks into the back or shoulders in game** → move that chain's bones toward the body side of the hair, click **Hair Weights** and export again. Instant Edit keeps the hair around each bone off the body, up to 3 cm from the bone.
- **A ponytail tears, clips into itself or sticks to the back in game** → set **Hair Type** to **Ponytail** and click **Rebuild Chains**.
- **A bun or topknot hardly moves in game** → set **Bun Chains** to 1 and click **Rebuild Chains**.
- **"Bun chain 02 moves no hair"** → move the chain's last bone into the bun, or give it another kind.
- **"No bun or topknot standing on the head found for Bun Chains"** → add a chain along the bun yourself and set its kind to **Bun**.
- **"The hair is too short or lies too flat for chains: no chains built"** → use **Best Match** for this hair, or add a chain by hand.
- **"The chains were rebuilt: give '...' Hair Weights again"** → another part of the hair still has weights for the old chains. Do all parts at once with the arrow.
- **"'...' hangs where no chain may reach"** → add a chain along that part, or click **Rebuild Chains**.
- **The export stops with "invalid chain type 'bun'"** → update Instant Edit.

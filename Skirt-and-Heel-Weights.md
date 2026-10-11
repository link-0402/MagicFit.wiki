# Skirt and Heel Weights

This page covers two quick weighting tools. **Skirt Weights** makes skirts and long dresses swing like the game's. **Heel Weights** keeps high heels and boots stiff below the ankle, so they don't wobble or fold.

Both live on the **Weights** tab, each in its own sub-tab. Each has a button for the whole mesh and a brush for fixing single spots.

![The Skirt sub-tab with the Skirt Weights button and its settings](images/skirt-and-heel-weights/skirt-panel.png)

## Skirt weights

FFXIV swings skirts and long dresses with **skirt bones**. There are six chains of them hanging from the hips: `j_sk_{f,s,b}_{a,b,c}_{l,r}` (front, side, back; top to bottom; left, right).

Weights copied from a body have none of these bones, so a skirt made that way would not swing. Cloth lying on the thighs and butt still needs some body weights, though. Without them, Customize+ scaling pushes the body through the cloth.

**Skirt Weights** works out the skirt bone weights from where the bones hang and blends them over the body weights.

### Before you start

- Give the mesh body weights first, with [Weight Transfer](Weight-Transfer) or [Copy](Weight-Brushes#copy).
- The mesh's armature (the skeleton it is attached to) must have the skirt bones. The brush and button tell you if they are missing.
- Pick the **Body** below the tabs. See [The Sidebar](The-Sidebar) if you haven't set it before.

### Step by step

1. Open the **Weights** tab and click the **Skirt** sub-tab.
2. Check that the **Body** is picked.
3. Click **Skirt Weights** to weight the whole mesh. The arrow next to it weights every selected mesh instead.
4. To fix one spot afterwards, click **Paint Skirt Weights** in the **Skirt Brush** panel and paint.

### What you get

- Below the hip bone `j_kosi`, the skirt bones take over from the body bones. Above it, nothing changes.
- Cloth that lies on the body keeps some of its body weights. This keeps Customize+ pushing it out over the thighs and butt.
- Around the hips, each spot follows the two nearest skirt chains. Down a chain, the segments blend smoothly.
- Sleeves, gloves and hair keep their arm and head weights, however low they hang.
- Applying it again changes nothing.
- [Locked groups](Glossary#locked-groups) are never changed. Missing groups are created.

### Swing or follow the legs?

Three settings decide how much the skirt still follows the body and how much it swings freely:

- **Skin Weight** and **Skin Distance** only act where the cloth lies on the body. The skirt keeps that share of its body weights there and loses it gradually, until it is **Skin Distance** away from the body. Higher means more follow Customize+ on the thighs and butt.
- **Body Weight** acts everywhere on the skirt, even far from the body. Raise it for dresses that should follow the legs a little instead of only swinging.

Starting points:

| Look | Skin Weight | Skin Distance | Body Weight |
| --- | --- | --- | --- |
| Like the game's skirts: swings freely (also set Blend Start 10 cm, Blend Length 30 cm) | 0 | (not used) | 0 |
| Default: swings freely, but follows Customize+ on the body | 1.0 | 7 cm | 0 |
| Floor-length dress that follows the legs a little | 0.75 | 10 cm | 0.2 |
| Mostly legs, a little swing | 0.75 | 10 cm | 0.6 |

### Settings

| Setting | What it does |
| --- | --- |
| **Blend Start** | How far above the hip bone the skirt bones start (default 0). |
| **Blend Length** | How far below Blend Start the skirt bones fully take over (default 40 cm). |
| **Skin Weight** | How much body weight cloth keeps where it lies on the body (default 1.0). 0 hangs it all from the skirt bones. |
| **Skin Distance** | Skin Weight fades out to nothing at this distance from the body (default 7 cm). |

#### Advanced settings

These are under **Options**.

| Setting | What it does |
| --- | --- |
| **Body Weight** | Body weight kept everywhere below the blend (default 0). |
| **Spread** | How far each chain reaches sideways (default 1.5, range 1 to 2). At 1, each spot follows only the two chains beside it. |
| **Joint Blend** | How far a chain's segments blend into each other at each joint (default 10 cm). Higher gives softer bends. |
| **Max Groups** | At most this many bone weights per point (default 8, the game's limit). |

### If it doesn't work

- **A message says the skirt bones are missing** → the mesh's armature doesn't have them → use an armature that has the `j_sk_` chains.
- **A cape or a slit skirt swings strangely** → chains are picked by angle only → lower **Spread** to 1, or lock the skirt groups a part shouldn't use.
- **The left and right sides don't match on a mirrored mesh** → turn on **Mirror Vertex Groups** in the Mirror [modifier](Glossary#modifiers).
- **Small body weights disappear, often physics bones like `ya_shiri_phys`** → **Max Groups** (8) pushes out the smallest weights → lock those groups, or accept the loss.

<details>
<summary>Behind the scenes (optional reading)</summary>

Magic Fit works the weights out in the rest pose, which is the skeleton's neutral position.

- **Height.** Below **Blend Start** (measured from the hip bone `j_kosi`), the skirt bones take over. They are fully in charge by **Blend Length** (40 cm) lower.
- **On the body.** Where the cloth lies on the body, it keeps **Skin Weight** (1.0) of its body weights. This fades out by **Skin Distance** (7 cm). **Body Weight** keeps some body weight everywhere.
- **Around the hips,** each spot blends between the two nearest chains. **Spread** sets how far each chain reaches to the side.
- **Down a chain,** the segments blend over **Joint Blend** (10 cm) at each joint.
- **Sleeves, gloves and hair** keep their arm and head weights. Only the rest of a spot's body weight gives way to the skirt bones. Skirt weights a sleeve already has go back to the arm.

</details>

## Heel weights

Weights copied from a body's feet make a high heel bend like a foot. The heel wobbles and the sole folds. Good heel weights use just two bones: the calf, and the ankle bone, which holds everything below it stiff.

**Heel Weights** gives a shoe exactly that. It needs no body.

### Before you start

- Give the shoe body weights first, especially boots, whose shafts keep them.

### Step by step

1. Open the **Weights** tab and click the **Heels** sub-tab.
2. Choose **Toe Bend** for your shoe (see the table below).
3. Click **Heel Weights** to weight the whole mesh. The arrow next to it weights every selected mesh instead.
4. To fix one spot afterwards, click **Paint Heel Weights** in the **Heel Brush** panel and paint.

| Shoe | Toe Bend |
| --- | --- |
| High heels, wedges, platforms | 0 |
| Flat shoes, sneakers, boots | 1 |

### What you get

- Around the ankle, the weight passes from the calf to the ankle bone `j_asi_d`.
- Below that, the heel, sole and toe box all follow the ankle bone, so they stay stiff.
- **Toe Bend** can let the toe bone bend the front of the foot. The heel stays stiff either way.
- Above the blend nothing changes. Applying it again changes nothing.

### Settings

| Setting | What it does |
| --- | --- |
| **Ankle Height** | Height above the ankle joint where the calf and ankle each get half (default 2 cm). |
| **Ankle Blend** | Height over which the calf hands over to the ankle (default 12 cm). Higher gives a softer change. |
| **Toe Bend** | How much the toe bone moves the front of the foot (default 0). Use 0 for high heels, 1 for flat shoes and boots. |

### Tips

- If you have a mesh that already has good calf and ankle weights, you can copy from it with [Copy](Weight-Brushes#copy), or with [Weight Transfer](Weight-Transfer) set to **Subset: All Groups**. A mesh that only covers the foot still leaves boot shafts needing the body's weights.

<details>
<summary>Behind the scenes (optional reading)</summary>

In the rest pose, the calf hands over to the ankle bone (`j_asi_d`) around the ankle. Each gets half at **Ankle Height** (2 cm above the ankle joint). The ankle bone has everything fully 6 cm lower, which is half of **Ankle Blend**.

</details>

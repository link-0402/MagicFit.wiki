# Line Up

A model from another game, VRChat or The Sims stands in its own pose and size, so it doesn't match the FFXIV body. **Line Up** scales, turns and poses the model so its hips, shoulders and limb joints land on the body's. Afterwards you can refit it with [Auto Resize](Auto-Resize), [Body Fit](Body-Fit) and [Weight Transfer](Weight-Transfer) from the right starting place.

Line Up has been tested mostly with Sims 4, VRChat and Unreal Engine models. If a model from another game doesn't line up, [open an issue on GitHub](https://github.com/link-0402/MagicFit/issues) and describe it.

![The Line Up tab with Outfit picked, the Body set and the Line Up button](images/line-up/panel.png)

If the model comes with the body it was made on, line that body up too. Then you can [resize from it](Auto-Resize#clothing-from-another-game) to fit the clothing around the FFXIV body. For hair, see [Lining up hair](#lining-up-hair) below.

## Before you start

- Have the FFXIV body in your scene (see [the Body](Glossary#the-body)).
- Keep the imported model's armature (its skeleton) if the import has one. Bones give exact joints.
- The model's armature must be in its rest pose (not posed). See [If it doesn't work](#if-it-doesnt-work).
- Line up one model at a time.

## Step by step

1. On the **Line Up** tab, keep **Outfit** picked at the top.
2. Pick the **Body** below it.
3. In Object Mode, select the model. One of its meshes or its armature is enough: everything on that armature comes along.
4. Click **Line Up**.

The meshes, their shape keys and the armature all change together. **Ctrl Z** undoes everything at once.

## What you get

- The torso turns to face the front, scales to the body's size and moves onto the body's hips.
- The neck and head move with the torso and keep the model's own proportions. Rigs put the head joint anywhere from the base of the skull to the jaw, so matching it would stretch the neck.
- Each arm and leg turns at its joints to point like the body's. A T-pose ends up in the body's A-pose. The clavicles (collarbones) turn with the torso, which already puts the shoulders at the body's height.
- Hands and fingers turn to point like the body's, which straightens curled fingers. A finger segment the body doesn't have is left straight. (FFXIV's thumbs have two segments.) Fingers the body has no bones for are straightened.
- Feet keep their angle, so heels stay heels.
- With **Fit Shape** on, the model is also reshaped bone by bone to sit around the body without losing its details.
- The report in the panel says how far the model's surface typically sat from the body's before and after.

**Tops and bottoms.** A model with arms but no legs (a top) lines up by its shoulders, sized by its arms. A model with legs but no arms (a bottom) lines up by its hips, sized by its legs. Either one is expected to stand upright like the body.

## Settings

Change these before you click, or afterwards in **Adjust Last Operation** (F9), the small panel at the bottom left of the 3D Viewport.

| Setting | What it does |
| --- | --- |
| **Stretch Limbs** (off) | Also stretches the clavicles and each limb segment lengthwise, so the shoulders and every limb joint land exactly on the body's. Off: limbs keep their own lengths. |
| **Fit Shape** | Then scales, turns and moves each bone of the model a little, so its surface lies on the body's where the two are close. Off: keeps the model's own shape. |

**Fit Shape** changes the model's build toward the body's. A slim model's hips and thighs fill out, and a thick one's slim down where they're close. Up close, the model keeps its own look. Turn **Fit Shape** off to keep the model's own shape.

## If it doesn't work

- **The panel says an armature "is posed: clear its pose first"** → the armature isn't in its rest pose, which is its neutral standing position. Clear the pose: select the armature, switch to Pose Mode (dropdown at the top left of the 3D Viewport), then choose **Pose → Clear Transform → All**. This resets every bone to its neutral position. Then switch back to Object Mode and click **Line Up** again.
- **The panel says "Line up one model at a time"** → Line Up handles one model at a time. The exception is armatures that are copies of one rig. Cyberpunk 2077's importer gives each mesh its own copy. Select all the meshes and they line up together as one model, and every copy of the armature moves along.
- **"Found only part of a body in the model, and it isn't shaped like a top or a bottom"** → the model needs both arms or both legs. A piece with neither can't be lined up on its own. Examples are a corset on spine bones only, or a gown's separate skirt that starts below the hips.
- **"Found too few joints", "Found no hips" or "Can't tell the joints"** → Line Up can't find the model's skeleton. It needs an armature, or weight groups named after bones.
- **"Line up in Object Mode"** → switch to Object Mode first.
- **Knees end up a little off** → rigs place joints differently. Fix what's left with [Body Fit](Body-Fit).
- **A few millimeters of gap or clipping at the collarbones or between the thighs** → that's left to [Body Fit](Body-Fit).
- **Objects parented to a bone** follow the bone but aren't scaled.
- **The model has no armature, or its bones are named `bone_00`, `bone_01`…** → Line Up still works from the weight groups, but this is a few centimeters less exact. The model must stand upright, facing the front or +X. Long skirts weighted to the legs still sort right, but can pull the hips a few centimeters off.

## Tips

- **Keep the armature** if the import has one. Bones give exact joints.
- For bodies and skin-tight models lined up from weight groups, Magic Fit checks the joints against the body's shape.
- Bones that all sit at one spot, as in The Sims' exports, are moved to where their weights are, so the armature fits the lined-up model.
- **For FFXIV,** give the meshes the body's weights afterwards with [Weight Transfer](Weight-Transfer).

<details>
<summary>Behind the scenes (optional reading)</summary>

**How Fit Shape reshapes the model**

- Bone by bone: each bone of the model gets a little thicker or thinner, turns and moves, the way you'd pose and scale bones by hand. The mesh follows its weights as it follows the armature, so straps, seams and ornaments keep their shape. Where one bone's weights hand over to the next, the mesh neither creases nor tears. Bones change within limits (about 30 % in girth, 6° in turn), so a finger's loop can't balloon.
- Around the body: wherever the body pokes out of the model, by up to about 3 cm, the model moves out over it. Where the model sits outside the body, it's only drawn in when it's within about a centimeter. Skirts, puffy sleeves and other loose parts keep their shape and distance.
- The innermost layer: a jacket isn't drawn in onto the shirt under it. Only what lies nearest the body counts.
- As far as the body reaches: a bone thickens only as far out as the body reaches around it. A skirt hanging from the hips moves out with them instead of growing with them.
- Small loose parts (gems, studs, buttons, rings under 4 cm) keep their shape and move as one piece, as with Auto Resize.
- The head and feet follow the neck and legs but aren't fitted themselves. The model's face isn't the body's neck, and heeled feet aren't flat ones.

**How Stretch Limbs works.** The stretch eases in from each joint, so a squashed thigh doesn't crease against a stretched shin. A leg without a foot stretches as much as its thigh.

**How Line Up finds the joints**

- From bone names: it knows Unity/VRChat, Mixamo, Unreal, 3ds Max Biped, Rigify, DAZ, VRoid, MMD, The Sims, Cyberpunk 2077 and FFXIV, fingers included. It also reads The Sims' bone names from the hashes some exports name their groups after (such as `bone_1B82D8B2`). Extra bones (jiggle, skirt, tail…) go with the bone they hang from.
- Bones that hang from none, as Cyberpunk 2077's imports have them, are sorted by their names and places. Each part's main bone is the one with the plainest name (`LeftUpLeg`, not `l_thigh_0_JNT`), so knees aren't taken for hips. Twist bones go with the limb they lie along, even when named after the next joint (`l_Wrist_0_JNT` along the forearm). Bones whose names say nothing go where their weights are.
- From weight groups, when there's no usable armature: this is a few centimeters less exact, so for bodies and skin-tight models, the joints are then checked against the body's shape.
- Unnamed groups (`bone_00`, `bone_01`…) are sorted by where they lie. Each branch off a hand is a finger, and the thumb is the one starting nearest the wrist.

</details>

## Lining up hair

Hair from The Sims, VRChat, another game or another FFXIV race was made on its own head, so it floats or sinks on yours. With **Hair** picked at the top of the **Line Up** tab, **Line Up** scales and moves the hair so it rests on the head you pick. It then pushes the hair out wherever it's inside that head. It needs neither the hair's own head nor its weights.

![The Line Up tab with Hair picked and the Head set to the face model's 0.0 mesh](images/line-up/hair.png)

### Before you start

- Import the face model of the race the hair is for. You use its skin as the head.
- The hair must stand upright and face the front like the head, as imports from the game, The Sims and VRChat do. Line Up doesn't turn it.

### Step by step

1. On the **Line Up** tab, click **Hair** at the top.
2. Pick the **Head**: the skin of the face model, its **0.0** mesh (like `c0201f0001_fac Part 0.0`). Pick the face of the race the hair is for.
3. In Object Mode, select all the hair's meshes, scalp caps and inner layers included. They're placed as one. Selecting an armature brings the meshes it bends.
4. Click **Line Up**.

The meshes and their shape keys change together. **Ctrl Z** undoes everything at once. The report in the panel says how many vertices were pushed out, and how far at most.

### What you get

- The hair rests on the scalp. It is scaled and moved onto the head, but not turned.
- Layers stay layers. Strands lying over each other, a cap under the hair, flyaway strands, the opening for the face and sheets the game's hair cuts through the skull don't throw it off.
- Where the head is fuller than the one the hair was made on, **Push Out** lifts the hair until it clears the scalp by **Distance**.
- Everything over a spot rises alike, so layers lying on each other keep their distance and order.
- Hair that is tucked in deep on purpose stays where it is.

### Settings

Change these before you click, or afterwards in **Adjust Last Operation** (F9).

| Setting | What it does |
| --- | --- |
| **Outfit** / **Hair** | What to line up: a model or outfit with the **Body**, or hair on the **Head**. |
| **Head** | The head the hair is lined up on: the face model's 0.0 mesh. |
| **Push Out** | Then pushes the hair out where it's inside the head, with the hair over it rising along. Off: only scales and moves it. |
| **Distance** | How far the hair's innermost layer stays off the scalp (default 2 mm). |

### If it doesn't work

- **Hair made for FFXIV floats off the scalp** by 4 to 11 mm → on another race's head it's lined up about 10 % smaller, resting closer to the scalp. Raise **Distance** to keep it looser.
- **Long hair still clips into the shoulders or back** → only the head counts for Line Up. Push the hair out there with [Body Fit](Body-Fit).
- **Clicking Line Up again does nothing** → hair already lined up stays where it is, unless you moved it since. With **Push Out** turned on, or a larger **Distance**, it's only pushed out (further).
- **The hair's armature didn't change** → an armature that bends only the hair moves along with it, so its bones keep their place. One that bends other meshes too (a VRChat avatar's) is left as it is.

For FFXIV, give the hair its weights afterwards with [Hair Weights](Hair-Weights).

<details>
<summary>Behind the scenes (optional reading)</summary>

**How the hair finds its place.** Line Up looks for where the hair's own head was and how big it was. That is the place inside the hair from which, all around the head where hair grows (not the face, not the neck), a layer of the hair lies just **Distance** off the scalp and none sinks into it. It then scales the hair about that place and moves it onto the head. Hair with a scalp cap or a close inner layer, as Sims and VRChat hair have, sits about as you'd place it by hand. On a Sims hair ported to Au Ra by hand, it picked the same scale to 0.03 %.

**How Push Out works**

- Everything over a spot rises alike, so layers lying on each other keep their distance and order. A strand that clips in one spot lifts with those around it.
- The lift eases out over about a centimeter around, and over 4 cm out past 6 cm from the scalp, so long hair hanging down doesn't bend.
- Hair more than about a centimeter deep rises less the deeper it is. From a quarter of the head's radius (under 2 cm) it stays where it is. It's tucked in on purpose, like the sheets the game's hair cuts through the skull.

</details>

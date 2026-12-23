# Line Up

**Line Up** scales, turns and poses a model from another game, VRChat or The Sims so it matches your FFXIV body, or puts [hair on a head](#hair).

- **VRChat clothing:** list the avatar base it was made for first, see [Source Bodies](Source-Bodies).
- **An export without a skeleton,** all its pieces at one point: see [Unrigged Pieces](Unrigged-Pieces).

## Outfit

![The Line Up tab with Outfit picked](images/line-up/panel.png)

1. Set your body's size and heel height the way you want them: Line Up uses the body as you see it.
2. Open the **Line Up** tab, keep **Outfit** picked and set the **Body**.
3. In Object Mode, select one mesh of the model or its armature. The line above the button shows what will move: every mesh on that armature.
4. Click **Line Up**.
5. Go on with [Body Fit](Body-Fit) and [Weight Transfer](Weight-Transfer), or with [Auto Resize](Auto-Resize#clothing-from-another-game) if you lined up the model's own body with it.

| Setting | Default | What it does |
| --- | --- | --- |
| **Stretch Limbs** | off | Makes arms and legs longer or shorter so their joints land on the body's, and lays the feet on the body's where it can. Off, limbs are only turned. |
| **Fit Shape** | on | Reshapes the model bone by bone to sit around the body. Off, it keeps its own shape. |
| **Use Source Body** | on | Fits clothes around the body they were made for, if you listed it: see [Source Bodies](Source-Bodies). Needs **Fit Shape**. |

Line Up also smooths out rows of the mesh that came out stretched or squashed. Faces, UVs and weights stay as they are.

### If it doesn't work

- **"... is posed: clear its pose first"** → in Pose Mode, press **A**, then **Pose → Clear Transform → All**.
- **"Line up one model at a time"** → the selection has two armatures. Select one model.
- **"Found too few joints"** → the model needs its armature, or vertex groups named after its bones.
- **"Found only part of a body in the model"** → a lone accessory. Line it up together with the rest of the outfit.
- **"The model has no ...: moved with the part above"** → fine if the model really lacks that part, such as hands or feet.
- **Shoes or socks sit under or over the body's feet** → raise the body's heels to the height they were made for, turn on **Stretch Limbs** and line up again. The report says "feet laid on the body's" when it worked. Check empty shoes: they can be a centimeter or two off front to back.
- **"... has no usable joints"** → the meshes are lined up, but the armature isn't. Use your body's armature with [Weight Transfer](Weight-Transfer).
- **"Uneven patches left on ..."** → look at those meshes: small areas lost their shape.
- **"Not eased, left as lined up"** → the smoothing step didn't run. If it mentions SciPy, see [Without Windows](Installation-and-Setup#without-windows).
- **Small gaps or clipping left** → fix them with [Body Fit](Body-Fit).
- **"Left as lined up, easing would not have improved it"** needs nothing from you.

## Hair

![The Line Up tab with Hair picked](images/line-up/hair.png)

1. Import the face model of the race the hair is for.
2. On the **Line Up** tab, click **Hair** and set the **Head** to the face's **0.0** mesh.
3. In Object Mode, select all the hair's meshes and click **Line Up**.
4. Go on with [Hair Weights](Hair-Weights).

| Setting | Default | What it does |
| --- | --- | --- |
| **Push Out** | on | Pushes hair that's inside the head out of it. Off, the hair is only scaled and moved. |
| **Distance** | 0.002 m (2 mm) | How far the innermost hair stays off the scalp. |

- **The hair must stand upright and face the front:** Line Up doesn't turn it. (Hair from an [unrigged export](Unrigged-Pieces) is turned for you.)
- **Try another Distance:** for a larger one, change it and click **Line Up** again. For a smaller one, undo first.
- **It clips into the shoulders or back:** fix it with [Body Fit](Body-Fit).
- **"Found no place for a head in the hair"** → select all of the hair: a fringe or ponytail alone isn't enough.
- **"Can't find the inside of the head"** → set the **Head** to the face's 0.0 mesh, the skin of the whole head.

# Line Up

Scales, turns and poses a model from another game, VRChat or The Sims so it matches the FFXIV body, or places hair on an FFXIV head.

## Outfit

![The Line Up tab with Outfit picked](images/line-up/panel.png)

1. Keep **Outfit** picked and set the **Body**.
2. In Object Mode, select one model (a mesh or its armature).
3. Click **Line Up**.

Then refit with [Auto Resize](Auto-Resize), [Body Fit](Body-Fit) and [Weight Transfer](Weight-Transfer).

| Setting | What it does |
| --- | --- |
| Stretch Limbs | Stretches limbs so every joint lands on the body's. |
| Fit Shape | Reshapes the model bone by bone to sit around the body. |

- **"is posed: clear its pose first":** in Pose Mode, **Pose → Clear Transform → All**.
- **"Found too few joints" / "Found no hips":** the model needs an armature or bone-named weight groups.
- **Small gaps or clipping left:** fix them with [Body Fit](Body-Fit).

## Hair

![The Line Up tab with Hair picked](images/line-up/hair.png)

1. Import the face model of the race the hair is for.
2. Click **Hair** and set the **Head** to the face's **0.0** mesh.
3. In Object Mode, select all the hair's meshes and click **Line Up**.

Then add weights with [Hair Weights](Hair-Weights).

| Setting | What it does |
| --- | --- |
| Push Out | Pushes hair out where it's inside the head. |
| Distance | How far the hair stays off the scalp. |

- **Hair must stand upright and face the front;** Line Up doesn't turn it.
- **Clips into shoulders or back:** fix it with [Body Fit](Body-Fit).

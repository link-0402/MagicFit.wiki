# Line Up

Scales, turns and poses a model from another game, VRChat or The Sims so it matches the FFXIV body, or places hair on an FFXIV head.

## Outfit

![The Line Up tab with Outfit picked](images/line-up/panel.png)

1. Keep **Outfit** picked and set the **Body**.
2. In Object Mode, select one model (a mesh or its armature).
3. Click **Line Up**.

Line Up then eases rows of the mesh that came out stretched or squashed back toward the shape they had. It moves vertices by a few millimeters. It never adds or removes vertices, and it leaves faces, UVs and weights as they are.

Then refit with [Auto Resize](Auto-Resize), [Body Fit](Body-Fit) and [Weight Transfer](Weight-Transfer).

| Setting | What it does |
| --- | --- |
| Stretch Limbs | Stretches limbs so every joint lands on the body's. |
| Fit Shape | Reshapes the model bone by bone to sit around the body. |

- **"is posed: clear its pose first":** in Pose Mode, **Pose → Clear Transform → All**.
- **"Found too few joints" / "Found no hips":** the model needs an armature or bone-named weight groups.
- **Small gaps or clipping left:** fix them with [Body Fit](Body-Fit).
- **"Not eased, left as lined up":** the easing step needs SciPy, which comes with the add-on for Blender 5.2 on Windows (the same as [Weight Transfer](Weight-Transfer)). The model is lined up as before.
- **"Left as lined up, easing would not have improved it":** on those meshes the easing step made nothing better, so they stay as lined up. Nothing to do.
- **"Uneven patches left on ...":** those meshes still have small areas that lost their shape. Look at them before going on.

## Source bodies

Clothes for VRChat are made on an avatar base. When that base's body is listed, **Fit Shape** fits the clothes around it instead of around their own surface, so they keep the room they had on the body they were made for.

1. Save or get the base as a .blend.
2. In **Edit → Preferences → Add-ons → Magic Fit**, under "Line Up fits clothes from other games around the body they were made for:", click **+** and pick the file. The row shows the body Line Up found in it. Set **Mesh** only if it found the wrong one.
3. Line up as usual, with **Fit Shape** and **Use Source Body** on.

The line under **Use Source Body** names the body and file Line Up will use for the selected model. It finds the body by the model's rig: the joints have to sit where the base's sit. The report then says "shape fitted around '...'".

- Shoes and gloves are not fitted by it, and a top or a bottom on its own may go without it.
- A run takes several times as long.
- With **Stretch Limbs** on, more rows of the mesh stay stretched than with it off.
- **"No source body for this model":** no listed body has the model's rig. A heeled outfit needs the heeled base, and a model that was rescaled or lifted does not match.
- **"None listed in Magic Fit's preferences":** do step 2.
- **"Needs Fit Shape":** turn on **Fit Shape**.
- **"Read when Line Up runs":** a listed file changed or was not read yet. Nothing to do.
- **"Source body '...' not used: ...":** Line Up went on without it. The reason follows.
- **"Fitted but not eased, easing would not have improved it":** those meshes keep the fit around the source body. Nothing to do.
- **Small patches of the body show at the bust:** fix them with [Body Fit](Body-Fit).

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

- **Hair must stand upright and face the front;** Line Up doesn't turn it. Only Second Life hair, as imported, is turned to face the front ("turned -90° to face the front (a Second Life export)").
- **Clips into shoulders or back:** fix it with [Body Fit](Body-Fit).

# Common Workflows

Which tools to use, and in what order, for a whole job. Skip the steps your model doesn't need.

- [Move a mod to another body](#move-a-mod-to-another-body)
- [Make a mod in several sizes](#make-a-mod-in-several-sizes)
- [Port clothing from another game](#port-clothing-from-another-game)
- [Make or port hair](#make-or-port-hair)
- [Port or edit a face](#port-or-edit-a-face)
- [Before you export](#before-you-export)

## Move a mod to another body

For an FFXIV outfit made for another body mod.

1. Have the outfit, the body it was made for and your own body in one file. If one of the bodies is a Yet Another Devkit body, open the devkit and bring the rest into it.
2. **[Restore Structure](Restore-Structure):** click **Take Snapshot** on the clothing, so you can repair it if editing makes a mess of it.
3. **[Auto Resize](Auto-Resize):** resize from the outfit's body to yours.
4. **[Fit Garment](Body-Fit#fit-garment):** push out what still clips, then brush the rest with **[Fit to Body](Body-Fit)**.
5. **[Weight Transfer](Weight-Transfer):** give the clothing your body's weights if the two bodies are weighted differently. Skirts and heels need [their own weights](Skirt-and-Heel-Weights) after it.
6. [Check it](#before-you-export) and export.

## Make a mod in several sizes

For a body with a [devkit](Glossary#devkit) that has size settings.

1. Finish the outfit in one size first, weights included.
2. **[Resize to Sizes](Resize-to-Sizes):** pick the other sizes and click **Resize**. Each size becomes a [shape key](Glossary#shape-keys).
3. Show one size at a time and fix what clips with **[Body Fit](Body-Fit)**. It changes the shape key you have active.
4. [Check it](#before-you-export) and export. Instant Edit can export a model at several sizes in one go.

## Port clothing from another game

For VRChat, The Sims and models from other games.

1. Import the model with its armature. No armature? See [Unrigged Pieces](Unrigged-Pieces).
2. For VRChat clothing, list the avatar base it was made for under [Source Bodies](Source-Bodies).
3. **[Rebuild Mesh](Rebuild-Mesh):** if the model has far too many triangles, or messy ones.
4. **[Line Up](Line-Up):** put it on your body.
5. **[Body Fit](Body-Fit):** fit it to your body: **Fit Garment** first, then the brush. If you have the body the model was made for, line it up together with the clothing and use [Auto Resize](Auto-Resize#clothing-from-another-game) instead.
6. **[Weight Transfer](Weight-Transfer)** onto all the clothing, with **Rigid** on for metal parts.
7. **[Connect Parts](Connect-Parts)** for belts, straps and trims.
8. **[Skirt and Heel Weights](Skirt-and-Heel-Weights)** for skirts, high heels and boots.
9. **[Normals and Normal Maps](Normals-and-Normal-Maps):** if you see dark spots or hard lines.
10. **[Index Map Generator](Index-Map-Generator):** if the material uses a Dawntrail colorset.
11. [Check it](#before-you-export) and export.

## Make or port hair

1. Import the face model of the race the hair is for.
2. **[Line Up → Hair](Line-Up#hair):** put the hair on the head.
3. **[Hair Weights](Hair-Weights):** try **Best Match** first. Use [Own Hair Skeleton](Own-Hair-Skeleton) if no game skeleton moves the hair well.
4. Export. With **Best Match** or **Pick**, set the [EST entry](Glossary#est-entry) in Penumbra if your exporter doesn't do it.
5. Repeat steps 1 to 4 for every race the hair is for.

## Port or edit a face

1. Import the face with all its meshes, and leave it where it was imported.
2. **[Face Weights](Face-Weights):** weight it like the game face it replaces.
3. Look at the **Test Poses**, above all **Shut Eyes** and **Talk**.
4. Fix single areas with **Face Repairs** or the Face Brush, click **Rest**, and export.

## Before you export

1. **[Clipping](Clipping):** turn it on and look at the outfit in a few poses: legs apart, sitting, arms up.
2. **[Customize+](Customize-Plus):** paste your template and look again. Bigger butts and thighs show most weight problems.
3. Fix single spots with the **[Weight Brushes](Weight-Brushes)**.
4. Turn the Customize+ preview **off** and clear the pose.
5. After exporting, check it in game: skirt and hair physics only show there.

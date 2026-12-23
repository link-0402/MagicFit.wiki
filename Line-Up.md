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
| Stretch Limbs | Stretches limbs so every joint lands on the body's, and lays the model's feet on the body's feet. |
| Fit Shape | Reshapes the model bone by bone to sit around the body. |

- **"is posed: clear its pose first":** in Pose Mode, **Pose → Clear Transform → All**.
- **"Found too few joints" / "Found no hips":** the model needs an armature or bone-named weight groups.
- **Shoes or socks end up under or over the body's feet:** turn on **Stretch Limbs**, and give the body's feet the heel height the shoes or socks were made for before lining up. The report then says "feet laid on the body's". Shoes and boots with no foot, sock or stocking in them are placed by where the body's feet stand in them, which can be up to 1.5 cm off front to back: check them. High heels on flat feet mostly stay where their ankle joints put them: raise the body's heels first (a quarter of the way is enough). Socks, stockings and fishnets worn without shoes are placed when the body's heels are no more than half the heel pose off theirs; made for high heels, they stay on flat feet.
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
- **"'...' uses Blender's window manager (through its drivers or properties): appending it crashes Blender. List a copy of the file without those drivers":** the body has drivers that read Blender's own settings (every Yet Another Devkit body does). Line Up checks each file in a separate Blender before loading any of it, so it skips this file instead of crashing. Save a copy with those drivers removed and list the copy.
- **"Source body '...' not used: ...":** Line Up went on without it. The reason follows.
- **"Fitted but not eased, easing would not have improved it":** those meshes keep the fit around the source body. Nothing to do.
- **Small patches of the body show at the bust:** fix them with [Body Fit](Body-Fit).

## Unrigged pieces

Some .dae exports have no rigging: every piece sits at one point, scaled from a unit cube. Line Up first puts each piece on the body the clothes were made for, then lines that body up with yours.

1. Add the body's devkit .blend to the source bodies (step 2 of [Source bodies](#source-bodies)). Line Up uses the first listed body whose rig has an mPelvis bone.
2. Import the .dae, keep **Outfit** picked and set the **Body**.
3. In Object Mode, select all the imported pieces and click **Place Pieces**. It puts them on the source body and shows that body in a collection "Source Body".
4. Click **Check Pieces**. It lists what looks wrong and changes nothing. Click a row to select its pieces and see the spot.
5. Move, turn or scale the pieces that are off. Hide your own body if it is in the way.
6. Click **Select All Pieces**, then **Line Up**. It fits them from where they are and removes the source body.

You can skip steps 3 to 6 and click **Line Up** right away: it then places the pieces itself.

| Check Pieces says | What to do |
| --- | --- |
| "... gap, ... wide, nothing over it" | Two edges face each other and no cloth covers the gap. Look for the zip or strip that belongs there, or move the pieces together. |
| "... strip of skin between them" | Bare skin between two pieces. Often it is meant, like a cut-out. |
| "runs ... inside the sole of the foot" | Set the body's heels to the shoe's heel height first. If it stays, the sole is turned or too high. |
| "... pieces on the same spot" | The export holds the same piece more than once. Delete the ones you don't need. |
| "left out, a smaller copy of ..." | Place Pieces left it alone. Select it on its own to use it. |
| Anything else | Place Pieces was unsure of the piece. See "Check these pieces" below. |

A row turns gray once one of its pieces has moved: click **Check Pieces** again. It looks at all the pieces again, even with only a few of them selected. It works after Line Up too, on your own body. It can't tell an opening that is meant from a fault, doesn't look for gaps in hair, and an empty list doesn't mean every piece is in the right place.

Turn on **Stretch Limbs** when the source body has longer arms and legs than yours. The report lists the pieces to look at and why ("Check these pieces: ..."); "not placed, put at the torso" means no spot fit. It leaves the export's tiny root prim and meshes without vertices as they are ("Skipped").

- Pieces placed already stay where they are when you click **Place Pieces** again. With another source body listed first, they are placed anew from the import, without your corrections.
- Shoes get the foot they were made for when the file has feet in several heel heights as separate meshes. For heels, raise your body's heels before you line up.
- Hair goes on the source body's head. Line it up with a character's head in [Hair](#hair) afterwards.
- Eyelets, buttons and other trim made of several parts go to the holes or the cloth they match on a larger piece.

An export doesn't record how its pieces were turned on the avatar. Most face +X, so Line Up turns the pieces from +X to the way the source body faces. It also tries the other quarter turns, and keeps one of those only where the pieces fit the body clearly better. The report then says so ("turned 90° to fit the source body").

Pieces whose edges meet exactly in the export (a strap and its top, the front and back of leggings) are put together first and placed as one; their seams are closed again after the fit. The report names them ("Put together where their edges meet: ..."). If such a group doesn't fit the body, its pieces are placed one by one instead.

Other pieces are placed on their own, so pieces that only overlap (skirt layers, a zipper over a gap) can slide apart. To keep them together, put them in place on each other by hand and join them (Ctrl+J): Line Up moves a joined object as one piece. Joining pieces you haven't moved stacks them at the export's point, and that can't fit the body.

- **"Add the body the pieces were made for to Source Bodies in Magic Fit's preferences":** do step 1.
- **"... appending it crashes Blender. List a copy of the file without those drivers":** the listed body file can't be used as it is. See the same message under [Source bodies](#source-bodies).
- **"Line up the unrigged pieces on their own, without other meshes":** select only the imported pieces.
- **"Only root prims are selected: select the export's other pieces":** a single small piece on its own can't be told from an export's root prim. Select the export's other pieces with it.
- **"No unrigged pieces to line up: the selected meshes are root prims or meshes without vertices":** select the export's other pieces.
- **The whole outfit ends up a quarter turn off:** pieces that fit the body about as well at any turn (boots, loose accessories) keep the usual facing. Undo, turn all the pieces together about Z so their front faces +X, and line up again.
- **"No body for unrigged pieces in ...":** the file needs a mesh bent by an armature with an mPelvis bone.
- **"These pieces were placed on different source bodies":** click **Place Pieces** with all of them selected, or line them up separately.
- **"Check these pieces: ...":** look at each one. "The body cuts through it", "off the middle", "away from the garment", "inside the body" and "no place found on the body" say what looked wrong. Some of them are fine.
- **A piece lands in the wrong spot:** an export doesn't say where a single bow, charm or buckle belongs, and demo text lies on the skin like cloth. Undo, click **Place Pieces**, and move them there before you line up.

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

- **Hair must stand upright and face the front;** Line Up doesn't turn it. Only hair from an export of unrigged pieces, as imported, is turned to face the front ("turned -90° to face the front (an export of pieces facing +X)").
- **Clips into shoulders or back:** fix it with [Body Fit](Body-Fit).

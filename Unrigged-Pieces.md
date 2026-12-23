# Unrigged Pieces

Some .dae exports have no armature: every piece sits at one point. [Line Up](Line-Up) puts the pieces on the body they were made for, then lines them up with yours. It needs [Blender 5.2 on 64-bit Windows](Installation-and-Setup#without-windows).

![The Line Up tab with placed pieces and a finding](images/line-up/check-pieces.png)

1. List the .blend of the body the clothes were made for under [Source Bodies](Source-Bodies#list-a-body). It needs an armature with an `mPelvis` bone. With several listed, Line Up uses the first that has one.
2. Import the .dae. On the **Line Up** tab, keep **Outfit** picked and set the **Body**.
3. In Object Mode, select all the imported pieces and click **Place Pieces**. They go on the source body, which shows up in a collection "Source Body".
4. Click **Check Pieces**. It lists what looks wrong and changes nothing. Click a row to see the spot.
5. Move, turn or scale the pieces that are off. Hide your own body if it's in the way.
6. Show any pieces you hid, click **Select All Pieces**, then **Line Up**. The source body disappears again.

In a hurry? Select all the pieces and click **Line Up** right away: it places them itself.

- **Placed pieces stay where they are** when you click **Place Pieces** again, so your corrections are safe. Only if another source body is now first in the list are they placed anew.
- **Heels:** raise your body's heels before you line up.
- **Source body with longer or shorter arms and legs than yours:** turn on **Stretch Limbs**.
- **Hair** goes on the source body's head. Line it up with a character's head in [Hair](Line-Up#hair) afterward.
- **Pieces that only overlap** (skirt layers, a zipper over a gap) can slide apart. Put them in place by hand and join them (**Ctrl J**): a joined object moves as one. Don't join pieces that are still at the export's point.

## What Check Pieces says

| It says | What to do |
| --- | --- |
| "... gap, ... wide, nothing over it" | Look for the zip or strip that belongs there, or move the pieces together. |
| "... strip of skin between them" | Bare skin between two pieces. Often it's meant, like a cut-out. |
| "runs ... inside the sole of the foot" | Turn or move the shoe. After Line Up, on your own body: raise its heels to the shoe's height first. |
| "... pieces on the same spot" | The export holds the piece more than once. Delete the ones you don't need. |
| "left out, a smaller copy of ..." | Delete it, or select it on its own to use it. |
| "not placed, put at the torso" or "at the head" | No spot fit. Move it to where it belongs. |
| "the body cuts through it", "inside the body", "off the middle", "away from the garment", "placed by a guess", "hair, no sure place on the head" | Magic Fit was unsure of the piece. Look at it; some are fine. |

- **A gray row** means one of its pieces has moved: click **Check Pieces** again. It looks at all pieces, except hidden ones.
- It works after Line Up too, on your own body.
- It can't tell an opening that's meant from a fault, and an empty list doesn't mean everything is right.
- The report of **Line Up** lists the same doubts as "Check these pieces: ...".

## If it doesn't work

- **"Add the body the pieces were made for to Source Bodies in Magic Fit's preferences"** → do step 1.
- **"No body for unrigged pieces in ..."** → the file needs a body mesh, 1 to 2.5 m tall, with an armature that has an `mPelvis` bone.
- **"Line up the unrigged pieces on their own, without other meshes"** → select only the imported pieces.
- **"Only root prims are selected"** or **"No unrigged pieces to line up"** → select the export's other pieces too.
- **"These pieces were placed on different source bodies"** → select all of them and click **Place Pieces**, or line them up separately.
- **"The source body is gone"** → select the pieces and click **Place Pieces**. They stay where they are.
- **A piece lands in the wrong spot** → an export doesn't say where a single bow, charm or buckle belongs. Undo, click **Place Pieces** and move it before you line up.
- **The whole outfit is a quarter turn off** → undo, turn all the pieces together about Z so their front faces +X, and line up again.

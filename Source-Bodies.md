# Source Bodies

Clothes for VRChat are made on an avatar base. List that base's body once, and [Line Up](Line-Up) fits the clothes around it instead of around their own surface: they keep the room they had on the body they were made for. It needs [Blender 5.2 on 64-bit Windows](Installation-and-Setup#without-windows).

## List a body

1. Get the base as a .blend, with its body mesh **and** its armature.
2. Open **Edit → Preferences → Add-ons → Magic Fit** and find "Line Up fits clothes from other games around the body they were made for:".
3. Click **+** and pick the file in the new row. The row shows the body Line Up found.
4. Wrong body? Type the right mesh's name under **Mesh**.

## Use it

Line up [as usual](Line-Up#outfit), with **Fit Shape** and **Use Source Body** on. The line under **Use Source Body** names the body it will use, and the report says "shape fitted around '...'".

Line Up finds the body by the model's armature: its joints have to sit where the base's do.

- **It takes longer** than lining up without a source body.
- **Shoes and gloves** aren't fitted by it. A top or a bottom on its own may go without it.
- **Small patches of the body show at the bust:** fix them with [Body Fit](Body-Fit).
- "Read when Line Up runs" and "Fitted but not eased, easing would not have improved it" need nothing from you.

## If it doesn't work

- **"No source body for this model"** → no listed body has the model's armature. An outfit for heels needs the base with heels, and a model that was rescaled or lifted doesn't match.
- **"None listed in Magic Fit's preferences"** → [list a body](#list-a-body).
- **"Needs Fit Shape"** → turn on **Fit Shape**.
- **"Source body '...' not used: ..."** → Line Up went on without it. The reason follows.
- **"... appending it crashes Blender. List a copy of the file without those drivers"** → the body has drivers that would crash Blender, so Line Up won't load it. Every Yet Another Devkit body has them. Save a copy of the file, delete the body's drivers in the copy, and list that.

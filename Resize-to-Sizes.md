# Resize to Sizes

**Sizes**, on the [Auto Resize](Auto-Resize) tab, resizes clothing to other sizes of the same body (chest, legs, styles) without switching the body. It shows for bodies that have sizes, such as a [devkit](Glossary#devkit)'s.

![Sizes, with two chest sizes picked](images/auto-resize/sizes.png)

1. Pick the body as **From Body** and leave **To Body** empty.
2. Make sure the body shows the size the clothing was made on. Not sure? Use [Detect From Size](#detect-from-size).
3. Turn on **Sizes** and click the size to resize to. **Shift-click** picks several.
4. Select the clothing and click **Resize** (with several sizes, **Resize to N Sizes**).
5. To look at a size, raise its key's value in **Properties → Data → Shape Keys**. With several sizes, none is turned on for you.

- **"From: ..."** in the panel is the size the body shows now, **"To 2 sizes: ..."** lists the keys you'll get.
- **Every combination is a size:** 3 chest and 2 leg sizes make 6. At most 64 at once.
- **Key Name** goes in front of each size's name. With one size, it's the whole name.
- **With a separate To Body**, the sizes are that body's. The one it shows now is picked too, unless you click another.
- **The refresh button** next to **Sizes** reads the body's sizes again, for example after you changed the devkit. Your picks go back to the size it shows now.

## The groups

Sizes are listed by the part of the body they reshape: **Body** (several parts), **Top**, **Bottoms**, **Hands** and **Feet**. For a top, pick in Top; for trousers, in Bottoms. If Magic Fit can't tell the body's parts, you get one list, with minor settings under **More**.

With Yet Another Devkit, some rows are marked **Every size takes these**:

- **Squeeze, Squish, Push-Up** (Top) are the body's own chest sliders, one column per chest size you picked. Changing them here changes the body.
- **Genitalia, Squish** (Bottoms) apply to every size. Pick several values to make them sizes of their own.

## Detect From Size

Reads which size the clothing was made on, from the skin the mod carries.

1. Pick the **From Body**.
2. Select the clothing **and its skin**, and click the magnifier next to **From Body**.

The body switches to the size that fits. **Ctrl Z** puts it back.

- Without skin, or when no size fits clearly, it says so and changes nothing. Set the size yourself.
- **Resize** checks this too, and asks first when another size fits the skin clearly better: **Switch to** that size, or **Resize from** the one it shows.

## Match Sliders

Sets the body's sliders (Squeeze, Squish, Push-Up) to match a body imported from a mod.

1. Import the mod's body so it lies on the **From Body**, and set the From Body to the mod's size.
2. Open **Match Sliders**, pick the imported body as **Mod Body** and click **Match Sliders**.

The nipple sliders are left alone. If the report says the bodies are still far apart, the sizes differ or they aren't lined up.

## Exporting sizes with Instant Edit

When [Instant Edit](https://github.com/link-0402/XIV-Instant-Edit) exports a model at several sizes, it swaps the skin and piercings for the devkit's own parts, so they get the right shape and weights for each size.

- That needs the same mesh number (such as `0.1`), material and attributes as in the devkit, and the part must lie on it at the From size. The export's notes say which were swapped. The rest is resized like clothing.
- The body's sliders must match the body in the model: use [Match Sliders](#match-sliders) first.

## If it doesn't work

- **No Sizes section** → pick the **From Body** first. If it still doesn't show, the body has no sizes or shape keys: [resize to a second body](Auto-Resize).
- **"The body shows these sizes now: pick others"** → only the current size is picked. Click the one you want.
- **"The sizes picked make more than 64 sizes"** → pick fewer, or resize in several rounds.
- **"No skin among the selected meshes to tell the size by"** → select the mod's skin too, or set the size yourself.
- **"The skin lies on no size of '...'"** → pick the body mod the clothing was made for, and check that it lies on it.
- **"Couldn't switch '...' to ..."** → open the devkit with its script allowed to run (**Allow Execution**).
- **"Left out '...': its shape keys follow the sizes"** → fine: that is a part of the devkit, and it changes size by itself.
- **"The sizes were matched to '...' in different ways"** → set **Match By** to **UV Map** or **Shape** and resize again.
- **One of several sizes is refused** → no size gets a key. Take out the one it names and resize again.

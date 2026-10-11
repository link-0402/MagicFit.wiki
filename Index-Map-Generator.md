# Index Map Generator

The Index Map Generator paints the `_id` index texture that FFXIV Dawntrail colorsets use. That texture tells the game which row of the material each part of the texture uses. This tool builds it for you from your UV map instead of by hand.

It is on the **UV** sub-tab of the **Mesh Repair** tab, in the **Index Map Generator** panel.

![The Index Map Generator panel in Automatic mode with the Detect choices and the Generate Index Map button](images/index-map-generator/panel.png)

## Before you start

- Select the meshes (or enter Edit Mode on them). The tool uses the active UV map of those meshes (see [UVs and Textures](UVs-and-Textures)).
- For **Detect: Texture**, have the base color texture (`_base` or `_d`) ready as a PNG.
- For **Manual** mode, you need Edit Mode.

## Step by step

1. Open the **UV** sub-tab and the **Index Map Generator** panel.
2. Choose **Automatic** or **Manual**.
3. For **Automatic**, choose **Detect** (UV Islands or Texture) and set **Max Rows** if you want a cap.
4. For **Manual**, select faces in Edit Mode, pick a row and click **Assign**.
5. Set **Size**, **Padding** and **Save To** under the options (see Settings).
6. Click **Generate Index Map** at the bottom of the panel.

Running it again updates the same image, so a material that shows it updates too.

## What you get

- An index image. Red selects the row pair (`00`, `11`, … `FF` for pairs 1 to 16). Green selects row A (`FF`) or row B (`00`).
- Texture that no face covers is black, which reads as row 1B.
- A result box listing every row with the average color of its area and its share of the texture (for example `1A #9F7269 32%`). Use it to tell which row is which when you set up the colorset.

## Rows

### Automatic

The rows are found for you and handed out by area, largest first (1A, 2A, 2B, 3A, … 16B). **Detect** chooses what they are based on.

**Max Rows** caps the count. When more rows are found, the most alike share a row (the closest colors, or the islands most similar in shape and size).

#### Detect: UV Islands

This needs nothing but the mesh. Every UV island gets its own row.

- Islands are found on the welded surface, so a game mesh split along hard edges is not cut into extra islands.
- Islands stacked on the same texture area (mirrored halves, duplicated layers) always share a row, because the texture can't tell them apart.
- **Match Similar Shapes** also gives islands of the same shape and size one row (within **Shape Tolerance**). An example is left and right pieces laid out side by side.

#### Detect: Texture

This reads the base color texture (`_base` or `_d`, as PNG) painted for the active UV map. Every region of one color gets its own row, also inside an island. A panel with painted trim, straps or a logo is split along the painted edges. The same color on different islands shares a row. Only texels (texture pixels) the UV layout uses count.

- **Color Tolerance**: colors closer than this share a row. About 2 is barely visible and 10 is clearly different. Lower it to split close shades, raise it to join them.
- **Detail Size** (percent of the texture): print, stitching, grime and lines smaller or thinner than this join the area around them.
- **Whole Islands**: every island takes the row of its main color instead of being split. Islands of the same color still share a row.

Baked shading is recognized. Where one color fades into another gradually, both sides stay one row. See-through texels (alpha below 50%, such as holes in lace) take the row around them.

### Manual

In Edit Mode, select faces, pick a row and click **Assign** (or **Remove**).

- The list shows the rows in use with their colors and face counts. Its buttons select or clear a row.
- **Fill Unassigned** gives every face without a row the row Automatic would give it. Use it as a starting point.
- Faces without a row are painted as 1B.

## Settings

| Setting | What it does |
| --- | --- |
| **Automatic / Manual** | How rows are chosen (see above). |
| **Detect** | **UV Islands** or **Texture**. Automatic mode only. |
| **Max Rows** | Caps the number of rows. The most alike share a row. |
| **Match Similar Shapes**, **Shape Tolerance** | UV Islands only. Islands of the same shape and size share a row. |
| **Color Tolerance**, **Detail Size**, **Whole Islands** | Texture only. See above. |
| **Size** | Width and height of the index map in pixels. |
| **Padding** | Pixels added around each island so filtering and mip maps (smaller copies of the texture) don't pull in the background. |
| **Save To** | A PNG file or folder. Leave it empty to keep the image packed in the .blend. |

## If it doesn't work

- **Manual mode does nothing when you click Assign** → you are not in Edit Mode or no faces are selected → enter Edit Mode and select faces first.
- **Too many or too few rows in Texture mode** → color tolerance is off → lower **Color Tolerance** to split close shades, or raise it to join them.
- **Small print or stitching gets its own row** → raise **Detail Size** so it joins the area around it.
- **Texture mode is slow** → it takes a few seconds per 2048 px texture.

## Where rows are stored

Manual rows are stored per face in an integer attribute named `colorset_row`. It survives [Rebuild Mesh](Rebuild-Mesh), joining and separating. The MDL exporter ignores it.

The older *XIV Index Map Generator* script stored rows in `UV_Group…` weight groups, which Instant Edit exports as bones. When such groups are present, the panel offers **Convert Old Row Groups**. It turns them into face rows and deletes the groups.

<details>
<summary>Behind the scenes (optional reading)</summary>

The texture is analyzed at up to 1024 px. A larger index map is scaled from that, with exact island borders.

</details>

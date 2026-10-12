# Index Map Generator

Paints the `_id` index texture that Dawntrail colorsets use, from your UV map. On **Mesh Repair** > **UV** > **Index Map Generator**.

![The Index Map Generator panel](images/index-map-generator/panel.png)

1. Select the meshes.
2. Choose **Automatic** (rows found for you) or **Manual** (in Edit Mode: select faces, pick a row, **Assign**).
3. For Automatic, pick **Detect**: **UV Islands** (one row per island) or **Texture** (one row per color of the base texture PNG).
4. Set **Size** and **Save To**, then click **Generate Index Map**.

The result box lists each row with its average color and share, so you can match rows in the colorset.

| Setting | What it does |
| --- | --- |
| **Max Rows** | Caps rows; the most alike share one. |
| **Match Similar Shapes** | UV Islands: same-shaped islands share a row. |
| **Color Tolerance** | Texture: higher joins close shades. |
| **Detail Size** | Texture: smaller print and stitching joins its surroundings. |
| **Whole Islands** | Texture: one row per island. |
| **Save To** | PNG file or folder; empty keeps it in the .blend. |

Old *XIV Index Map Generator* row groups can be turned into rows with **Convert Old Row Groups**.

- **Assign does nothing** → enter Edit Mode and select faces.
- **Too many or too few rows** → change **Color Tolerance**.
- **Stitching gets its own row** → raise **Detail Size**.

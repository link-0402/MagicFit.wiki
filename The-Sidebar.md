# The Sidebar

All of Magic Fit lives in one place: the **Magic Fit** tab of Blender's sidebar. This page shows what is on it, how the
brushes work, and which keys they use.

## Open it

In the 3D Viewport, move the mouse over the viewport and press **N**. Open the **Magic Fit** tab. It's there in every
mode (Object Mode, Edit Mode, Weight Paint Mode...).

![The Magic Fit tab of the sidebar, one picture per tab: Weights, Body Fit, Auto Resize, Line Up, Mesh Repair and Customize+](images/sidebar.png)

## The tabs

| Tab | What's on it |
| --- | --- |
| **Weights** | [Weight Transfer](Weight-Transfer), [Connect Parts](Connect-Parts) and the [Weight Brushes](Weight-Brushes), sorted into sub-tabs: **General** (Copy, Straighten, Smooth), **Skirt**, **Heels**, **Hair** and **Face**. Each sub-tab has a button for whole meshes first, then its brush. |
| **Body Fit** | Sub-tabs: **Fit** has the [Body Fit](Body-Fit) brush, **Move** the [Fit Move](Body-Fit#fit-move) tool and **Clipping** the [clipping marks](Body-Fit#clipping-marks). |
| **Auto Resize** | [Auto Resize](Auto-Resize), for other body mods and other sizes of a body. |
| **Line Up** | [Line Up](Line-Up), for models from other games, and for [hair](Line-Up#lining-up-hair) on a head. |
| **Mesh Repair** | Sub-tabs: **Texture Relax** ([Texture Relax](Texture-Relax-and-Close-Rips#texture-relax)), **Close Rips** ([Close Rips](Texture-Relax-and-Close-Rips#close-rips)), **Mesh Rebuild** ([Rebuild Mesh](Rebuild-Mesh)), **Normals** ([Smooth Normals and Normal Map Seams](Normals-and-Normal-Maps)) and **UV** ([Rebuild UVs, Transfer Texture, Resize Canvas](UVs-and-Textures) and the [Index Map Generator](Index-Map-Generator)). |
| **Customize+** | Shows a [Customize+ template](Customize-Plus) and the game's [Bust Size](Customize-Plus#bust-size) on your armatures. |

## The Body

Right below the tabs is the **Body** field. It's one setting shared by every tool that works against a body (see
[the Body](Glossary#the-body)). It is used by:

- **Weights:** the General and Skirt sub-tabs.
- **Body Fit:** the Fit and Clipping sub-tabs.
- **Line Up.** On this tab, **Outfit** and **Hair** come first. With Hair, the **Head** takes the Body's place.

**Auto Resize** has its own **From Body** and **To Body**. **Mesh Repair** needs no body.

## Brush buttons

Every brush panel has a button that switches the mesh to the right mode, picks the brush and shows its tab and
sub-tab. The buttons are:

**Paint Weights**, **Paint Skirt Weights**, **Paint Heel Weights**, **Paint Hair Weights**, **Paint Face Weights**,
**Fit to Body**, **Fit Move** and **Relax Texture**.

You can also pick the brushes from Blender's toolbar (the strip of tools on the left of the viewport):

- **Weight Brushes** is in the Weight Paint toolbar, right after Gradient.
- **Body Fit**, **Texture Relax** and **Fit Move** are the last three buttons of the Edit Mode toolbar. Scroll the
  toolbar on a short screen.

While a brush is active, its settings also show in the tool header (the bar at the top of the viewport) and under
**Properties → Tool**.

## Brush keys

These keys work for all brushes:

| Key | Action |
| --- | --- |
| LMB drag | Paint or sculpt |
| F / Shift F | Radius (brush size) / Strength (how much each stroke does) |
| `[` / `]` | Smaller / larger brush |
| Esc or RMB (while dragging) | Cancel the stroke |
| Ctrl Z | Undo a stroke |

LMB means the left mouse button, RMB the right one.

## Weights sub-tabs are the brush's modes

The Weight Brushes are one tool with several **modes**: Copy, Straighten, Smooth, Skirt, Heels, Hair and Face. Picking a
sub-tab on the **Weights** tab sets the mode. Changing the mode in the tool header switches the sub-tab. The sub-tabs of
**Body Fit** and **Mesh Repair** are remembered per workspace, like the tabs, and switching them adds no undo steps.

## Handy things to know

- **A dashed brush circle** means the brush can't work yet. The text under it says why, for example that no Body is picked
  or a weight group is missing.
- **Ctrl Z undoes** every button and every stroke.
- **Rarely used settings** are in closed sections, such as **Options** in Skirt Weights and Hair Weights. Click a
  section's header to open it.
- **Mesh Repair tools show their last result** in a box in their panel. Click the **×** to hide it. The gear buttons next to
  the *Afterwards* switches of Rebuild Mesh take you to the sub-tab with their settings.
- **The tabs take three rows** in the default sidebar. Drag the sidebar wider and they fit in fewer rows. At about twice
  the width they fit in one. Folding the first panel hides the tabs.
- **The globe icon** in the header of the first panel has links to Luci_xiv's mods, GitHub, Bluesky and Ko-fi.

## Preferences

**Edit → Preferences → Add-ons → Magic Fit** holds two things:

- **Game Folder:** where FFXIV is installed, if Face Weights can't find it by itself. See [Face Weights](Face-Weights).
- **Hotkeys:** the key that turns Customize+ off and on (**Alt Shift C** by default). See [Customize+](Customize-Plus).

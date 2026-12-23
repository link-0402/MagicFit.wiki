# Installation and Setup

You need **Blender 5.2** on **64-bit Windows** to get every tool. On other systems [some tools are missing](#without-windows).

## Install

1. In Blender, open **Edit → Preferences → Get Extensions**.
2. Click **Repositories**, then **+**, then **Add Remote Repository**, and paste:

   ```
   https://raw.githubusercontent.com/link-0402/MagicFit/main/blender_repo/index.json
   ```
3. Tick **Check for Updates on Startup**.
4. Find **Magic Fit** in the list and click **Install** (about 32 MB).
5. Hover over the 3D Viewport, press **N** and open the **Magic Fit** tab.

To update, click **Update** next to Magic Fit in **Get Extensions**.

Tab missing? See [Troubleshooting and FAQ](Troubleshooting-and-FAQ). Next: [Common Workflows](Common-Workflows) or [The Sidebar](The-Sidebar).

## What else you need

- **A body mesh with its armature**, such as the one from your body mod's [devkit](Glossary#devkit), for every tool that weights, fits or resizes clothing. Join a body made of several pieces into one object (**Ctrl J**).
- **FFXIV on the same computer**, only for [Face Weights](Face-Weights).

## Preferences

Magic Fit has settings of its own in **Edit → Preferences → Add-ons → Magic Fit**. You can leave them all as they are to begin with.

| Setting | What it's for |
| --- | --- |
| **Game Folder** | Where FFXIV is installed (the folder with `game` and `boot` in it), for [Face Weights](Face-Weights). Leave it empty to let Magic Fit find it. |
| **Read the Game's Faces Again** | Reads the game's faces once more. This happens by itself on first use and after a game update. |
| "Line Up fits clothes from other games around the body they were made for" | The list of [Source Bodies](Source-Bodies) for Line Up. |
| "Auto Resize can resize to a body in one of these files" | The list of bodies in [other files](Auto-Resize#to-a-body-in-another-file) for Auto Resize. |
| **Hotkeys** | **Toggle Customize+** (**Alt Shift C**) turns the [Customize+](Customize-Plus) preview on and off. **Delete Hair Chain** (**Delete**) deletes the picked [hair chain](Own-Hair-Skeleton) while the mouse is over the **Hair** sub-tab; anywhere else Delete works as usual. Click a key to change it. |

## Without Windows

Magic Fit brings along parts that are built for Blender 5.2 on 64-bit Windows (Intel or AMD). On Linux, macOS, Windows on ARM or a Blender with another Python version:

- **Don't work:** [Weight Transfer](Weight-Transfer), [Fit Garment](Body-Fit#fit-garment), [Restore Structure](Restore-Structure)'s **Shape**, Line Up's **Use Source Body**, **Place Pieces** and **Check Pieces**. [Rebuild Mesh](Rebuild-Mesh) works on 64-bit Windows only.
- **Work, but less well:** [Fit Slide](Move-and-Slide#fit-slide) keeps less of the mesh's shape, [Squish](Squish) doesn't bulge the skin around, and [Line Up](Line-Up) doesn't smooth out stretched rows.

Everything else works anywhere.

# Troubleshooting and FAQ

When a tool can't work, its panel shows a red message or a dashed brush circle that says why.

- **No Magic Fit tab:** check it's installed (Blender 5.2+), press **N** over the viewport, widen the sidebar. See [Installation and Setup](Installation-and-Setup).
- **Clicked and nothing changed:** locked groups and hidden vertices are never changed. See [Weight Brushes](Weight-Brushes).
- **"Body 'X' isn't in this scene":** the picked mesh was deleted or is in another scene. Pick another. A body you only see through a linked collection doesn't count either: append it, or use **Object → Apply → Make Instances Real**.
- **"'X' is linked from another file":** changes to linked meshes aren't saved. Use **Object → Relations → Make Local → Selected Objects and Data** first.
- **Weight Transfer says something is missing:** it needs 64-bit Windows. See [Weight Transfer](Weight-Transfer).
- **Belts or buckles drift away:** run [Connect Parts](Connect-Parts) after Weight Transfer.
- **New hair doesn't swing in game:** set the EST entry in Penumbra. See [Hair Weights](Hair-Weights).
- **Face Weights can't find the game:** set **Game Folder** in the add-on preferences. See [Face Weights](Face-Weights).
- **Clothing still clips after Resize or Line Up:** fix the rest with [Body Fit](Body-Fit).
- **Export has the Customize+ template baked in:** press **Alt Shift C** before exporting. See [Customize+](Customize-Plus).

**Ctrl Z** undoes every button and stroke. Bugs: [open an issue](https://github.com/link-0402/MagicFit/issues).

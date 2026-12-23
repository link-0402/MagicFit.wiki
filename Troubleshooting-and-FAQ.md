# Troubleshooting and FAQ

When a tool can't work, it says why: next to a warning sign in its panel, at the dashed brush circle, or in the tooltip of its gray button. Every tool's page has a list of its own messages.

## Magic Fit itself

- **No Magic Fit tab** → check that it's installed (Blender 5.2 or newer), press **N** over the 3D Viewport and widen the sidebar. See [Installation and Setup](Installation-and-Setup).
- **"Missing Python packages ... Reinstall the add-on"** or **"SciPy and robust-laplacian missing: reinstall the add-on"** → uninstall Magic Fit, install it again and restart Blender.
- **"Missing Python packages ... on Windows only"**, **"Needs SciPy and robust-laplacian, included for Blender 5.2 on Windows"** or **"Rebuild Mesh only works on Windows"** → this tool doesn't work on your system. See [Without Windows](Installation-and-Setup#without-windows).
- **Can I undo it?** **Ctrl Z** undoes brush strokes and every button that changes a mesh. It doesn't take back **Transfer Texture** or delete image files a tool saved.

## Buttons that don't do what you expect

- **A button is gray** → hover over it: the tooltip usually says what's missing. If not, go to Object Mode and select the mesh.
- **Clicked and nothing changed** → [locked groups](Glossary#locked-groups) are never changed, and brushes and Edit Mode tools leave hidden vertices alone (**Alt H** shows them).
- **It worked on one mesh only** → turn on the arrow left of the button. See [The Sidebar](The-Sidebar#good-to-know).
- **"Body '...' isn't in this scene"** → the mesh was deleted or is in another scene: pick another. A body in a linked collection doesn't count either: append it, or use **Object → Apply → Make Instances Real**.
- **"'...' is linked from another file"** → **Object → Relations → Make Local → Selected Objects and Data**.

## The result looks wrong

- **Clothing clips when it moves** → [Weight Transfer](Weight-Transfer), then the [Weight Brushes](Weight-Brushes).
- **Clothing clips when it stands still**, also after Resize or Line Up → [Body Fit](Body-Fit).
- **Clothing came out too big after Resize, or sinks in** → the body showed another size than the clothing was made on. See [Detect From Size](Resize-to-Sizes#detect-from-size).
- **Belts or buckles drift away** → [Connect Parts](Connect-Parts) after Weight Transfer.
- **Dark spots or hard lines** → [Normals and Normal Maps](Normals-and-Normal-Maps).

## In game

- **The export has the Customize+ template baked in** → turn the preview off with **Alt Shift C** before exporting. See [Customize+](Customize-Plus).
- **New hair doesn't swing** → set the EST entry in Penumbra. See [Hair Weights](Hair-Weights).
- **A skirt doesn't swing** → run [Skirt Weights](Skirt-and-Heel-Weights) after Weight Transfer.
- **Toes poke through heels** → give the foot's skin [Heel Weights](Skirt-and-Heel-Weights#heel-weights) too.
- **Earrings don't swing** → turn on the Earring Bones mod. See [Earring Weights](Earring-Weights).

Nothing here helps? [Open an issue](https://github.com/link-0402/MagicFit/issues) with the message you got.

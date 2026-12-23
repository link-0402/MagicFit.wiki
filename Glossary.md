# Glossary

## Mesh

A 3D object made of points (vertices), edges and faces. Clothing, hair and bodies are meshes.

## Armature and bones

A skeleton of bones that moves the meshes attached to it by an Armature modifier. FFXIV bones have names like `j_kosi` (hips).

## Weights

How strongly each bone pulls on each point of a mesh, stored as vertex groups. FFXIV allows at most 8 bones per point.

## Locked groups

Weight groups with the lock icon on, in **Properties → Data → Vertex Groups**. Magic Fit's weight tools never change them.

## The Body

The body mesh, with its armature, that the tools copy weights from and measure against. Pick it in the **Body** field under the tabs.

## Devkit

A .blend file with a body mod's body, its armature and its size settings, made for modders. Yet Another Devkit is one; its body mesh is called Mannequin.

## Rest pose and pose

The rest pose is the skeleton's neutral position. A pose is any other position, such as a Customize+ template.

## Shape keys

A stored alternative shape of a mesh, mixed in with a slider. You find them in **Properties → Data → Shape Keys**. [Auto Resize](Auto-Resize) saves its results as shape keys.

## Modes

Blender's ways of working on a mesh: Object, Edit, Weight Paint and Pose Mode. **Tab** switches between Object and Edit Mode. Many buttons switch mode for you.

## Modifiers

Effects such as Mirror or Armature that change an object without editing it. You find them in the wrench tab.

## Loose parts and layers

A loose part is a piece of a mesh not connected to the rest. Layers are parts lying on top of each other.

## Clipping

The body showing through clothing, or clothing sinking into the body. See [Clipping](Clipping) and [Body Fit](Body-Fit).

## UV map

How a flat texture wraps around a mesh. A bad one makes the texture look stretched. A connected area of it is an island, and the edges where islands were cut apart are seams.

## Normals

The direction each point faces, which decides shading. Normal maps are textures that add shading detail.

## Colorset and index map

A colorset is a material's table of colors, in rows 1A to 16B. The index map (`_id` texture) says which row each spot of the texture uses. See [Index Map Generator](Index-Map-Generator).

## Customize+ template

A set of bone proportion changes from the Customize+ plugin. See [Customize+](Customize-Plus).

## EST entry

A number set in Penumbra that picks the hair skeleton a hairstyle uses. See [Hair Weights](Hair-Weights).

## Game tools

- **Penumbra:** the mod manager for FFXIV.
- **TexTools:** a tool for models and textures.
- **[Instant Edit](https://github.com/link-0402/XIV-Instant-Edit):** sends models from the game to Blender and back.
- **Yet Another Addon:** a Blender importer and exporter for FFXIV models.
- **Dalamud:** the plugin system Penumbra and Customize+ run on.

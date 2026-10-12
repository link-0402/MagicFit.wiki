# Glossary

## Mesh

A 3D object made of points (vertices), edges and faces. Clothing, hair and bodies are meshes.

## Armature and bones

A skeleton of bones that moves the meshes attached to it. FFXIV bones have names like `j_kosi` (hips).

## Weights

How strongly each bone pulls on each point of a mesh, stored as vertex groups. FFXIV allows at most 8 bones per point.

## Locked groups

Weight groups with the lock icon on. Magic Fit never changes them.

## The Body

The body mesh, with its armature, that the tools measure against. Pick it in the **Body** field under the tabs.

## Rest pose and pose

The rest pose is the skeleton's neutral position. A pose is any other position, such as a Customize+ template.

## Shape keys

A stored alternative shape of a mesh, mixed in with a slider. Auto Resize saves its result as one.

## Modes

Blender's ways of working on a mesh: Object, Edit, Weight Paint and Pose Mode. Many buttons switch mode for you.

## Modifiers

Effects such as Mirror or Armature that change an object without editing it. You find them in the wrench tab.

## Loose parts and layers

A loose part is a piece of a mesh not connected to the rest. Layers are parts lying on top of each other.

## Clipping

Clothing poking into the body. See [Body Fit](Body-Fit).

## UV map

How a flat texture wraps around a mesh. A bad one makes the texture look stretched.

## Normals

The direction each point faces, which decides shading. Normal maps are textures that add shading detail.

## Customize+ template

A set of bone proportion changes from the Customize+ plugin. See [Customize+](Customize-Plus).

## EST entry

A number set in Penumbra that picks the hair skeleton a hairstyle uses. See [Hair Weights](Hair-Weights).

## Game tools

Penumbra (mod manager), TexTools (model and texture tool), [Instant Edit](https://github.com/link-0402/XIV-Instant-Edit)
(game to Blender and back), Yet Another Addon (Blender importer) and Dalamud (the plugin system).
